---
title: "Rust製2D CADに97ツールのMCPサーバーを自作して気づいた設計の勘所と試行錯誤"
emoji: "🤖"
type: "tech"
topics: ["mcp", "rust", "ai", "cad", "claudecode"]
published: true
---

CAD に AI を組み込もうとすると、「普段の手動製図まで AI が勝手に『たぶんここだろう』と推測・補正し始めると、図面精度が壊れて実務で使えない」というジレンマに直面します。

Rust + `wgpu` + `egui` 製の 2D 建築 CAD **「CADOK」**（Windows デスクトップ版公開中／macOS 版準備中）では、**「普段は推論 0%、必要なときだけ MCP（Model Context Protocol）経由で AI に任せる」** という分離アーキテクチャを採用し、外部 MCP SDK に頼らず **97ツール・Resources・Prompts・Tool Annotations** を備えたローカル MCP サーバー（`cadok-mcp`）を Rust で自作しました。

![MCP経由でAIが平面図を作図するデモ](https://cad.ofkanazawa.com/images/showcase_ai.gif)

▼ AI（Claude / Cursor）が MCP 経由で 2D 平面図を自動作図＆手動修正する実演動画

@[youtube](5pKVh-DQ6e8)

- **公式サイト**: https://cad.ofkanazawa.com/
- **CAD × AI（MCP）連携ガイド**: https://cad.ofkanazawa.com/guides/cad-mcp-ai.html
- **Windows ベータ版リリース**: https://github.com/sazane0/cadok-releases/releases
- **公式 X（最新情報・動画デモ）**: https://x.com/cadofkanazawa
- **公式 YouTube**: https://www.youtube.com/@cadok%E5%85%AC%E5%BC%8F

この記事では、単なる連携概要ではなく、**2D CAD 特有の MCP 実装で実際に踏んだ落とし穴と、そこに対して取り入れた技術的な工夫・試行錯誤** をまとめます。

---

## 1. 全体構成：手動コア（推論 0%）と `cadok-mcp` の分離

```text
[AIクライアント (Claude Desktop / Cursor / Antigravity / Gemini CLI / Codex)]
        │  JSON-RPC 2.0 (stdin / stdout)
        ▼
  [cadok-mcp]  (97 Tools / Resources / Prompts / Tool Annotations)
        │  Local HTTP (reqwest -> tiny_http) + Bearer Token
        ▼
  [cadok.exe]  ──▶ 1:1 mm モデル空間へ作図・編集（GUIと同じSSOT幾何関数）
```

最初に徹底したのは、**手動製図コア（`cadok-geometry` / `cadok-commands`）と AI 経路の責任分離** です。手動作図中は LLM が座標に介入することはありません。

一方で、MCP 経由で作図コマンド（例：`draw_dimension_aligned`）を処理するときも、**GUI 側の手動ツールと同一の SSOT（Single Source of Truth）幾何生成関数** を呼ぶように統一しました。初期実装ではリモートコマンド側の座標計算が微妙にズレる問題がありましたが、SSOT へ寄せたことで「AI が描いた寸法線や図形を、人間がそのままの手癖で編集しても破綻しない」状態を作れています。

---

## 2. 工夫①：JSON-RPC の罠と MCP 2025-03-01 Tool Annotations

`crates/cadok-mcp/src/main.rs` では外部の重い MCP SDK を使わず、`tokio` + `serde_json` で行単位の JSON-RPC 2.0 ループを直接実装しています。ここで最初にハマったのが以下の 2 点です。

### Notification に返答を返してしまう罠
`initialize` のあとにクライアントから飛んでくる `notifications/initialized` などの Notification は、JSON-RPC 2.0 仕様上 `id` フィールドを持ちません。ここにうっかり空レスポンスやエラーを返すと、厳格な MCP クライアントは即座にプロトコルエラーで切断します。`id` の有無でリクエストと通知を厳密に分岐させ、通知には一切 `stdout` へ出力しないようにしました。

また、`initialize` ではクライアントの提示バージョンに応じて `"2024-11-05"` / `"2025-03-01"` / `"2025-06-18"` をネゴシエーションしています。

### 97ツールへの `Tool Annotations` 自動付与
ツール数が増えて 97 個に達すると、AI クライアント側で「このツールは確認なしで呼んでよい読み取り系か？」「図面を壊す可能性がある破壊的ツールか？」の判断が重要になります。

`crates/cadok-mcp/src/schemas.rs` では MCP 2025-03-01 準拠の `annotations` を全ツールへ自動付与しています。

```rust
// crates/cadok-mcp/src/schemas.rs より抜粋
let (read_only, destructive, idempotent) = match name {
    "get_status" | "get_entities" | "take_screenshot"
    | "validate_geometry" | "lint_drawing" => (true, false, true),

    "delete_entity" | "clean_singularities" | "restore_checkpoint"
    | "execute_batch_script" => (false, true, false),

    "set_view" | "pan_zoom" | "set_active_layer"
    | "create_checkpoint" => (false, false, true),
    _ => (false, false, false),
};
```

これにより、読み取り・視覚確認（`take_screenshot`）はスムーズに回し、一括削除やバッチ実行には慎重な確認を挟める設計にしています。

---

## 3. 工夫②：ゼロコンフィグの動的ポート発見・自動起動・複数クライアント登録

ローカルアプリと MCP サーバーを繋ぐ際、ユーザーに「アプリの起動順」や「ポート番号・設定 JSON の手書き」を要求すると導入で離脱されます。そこで 3 つの仕組みを入れました。

1. **起動時 `runtime.json` 書き出しと 250ms TCP 疎通**:
   `cadok.exe` 起動時にローカル専用の `tiny_http` 待受（ランダム Bearer トークン認証付き）を立て、ランタイム情報ファイル（`runtime.json`）へポートとトークンを書き出します。
2. **未起動時の自動起動（`cadok-mcp` → `cadok.exe`）**:
   AI クライアントが `cadok-mcp` を立ち上げた際、まず `runtime.json` のポートへ **250ms タイムアウト** で TCP 疎通確認を行います。応答がなければ同ディレクトリの `cadok.exe` を自動起動し、待受完了をポーリングしてからコマンドを中継します。
3. **主要 5 クライアント対応のワンクリック登録 UI（`mcp_dialog.rs`）**:
   Claude Desktop / Cursor / Antigravity / Gemini CLI / Codex はそれぞれ設定ファイルの場所もフォーマット（JSON / TOML）も異なります。アプリ内の「ヘルプ → AI / MCP 連携設定...」で各クライアントの設定パスを自動検出し、ワンクリックで登録（または `--print-config` 出力をコピー）できるようにしました。

---

## 4. 工夫③：LLM のコンテキスト爆死を防ぐ「ページネーション・要約・視覚検証ループ」

CAD ならではの課題として、**「実務図面は数万エンティティに達するため、全件返すと LLM のコンテキストウィンドウが一発で溢れる」** という問題があります。また、座標数値の JSON だけ見ても、AI は「壁と文字が重なっている」「窓が壁からはみ出している」といった空間的ミスに気づきにくいという弱点がありました。

これに対して、検査系ツール（`crates/cadok-mcp/src/handlers/inspection.rs` / `advanced.rs`）を 3 層で構成しました。

- **エンティティ取得のページネーション（`get_entities`）**:
  `limit` をデフォルト 200・最大 1,000 にクランプし、`limit + 1` 件を取得して `has_more` と `next_offset` を返すようにしました。巨大図面によるトークン枯渇・DoS を防ぎます。
- **軽量サマリー（`summarize_drawing`）**:
  全エンティティを走査する前に、レイヤー構成・図形種別カウント・全体バウンディングボックスだけを素早く把握させます。
- **マルチモーダル自己検証（`take_screenshot` + `validate_geometry`）**:
  `take_screenshot` は描画キャンバスの PNG 画像を MCP の `ImageContent`（Base64）として返します。さらに `validate_geometry` / `lint_drawing` でゼロ長線分や異常座標を数値チェックし、**「作図 → スクリーンショットと幾何検査で自己採点 → 修正」** という閉ループを回せるようにしました。

---

## 5. 工夫④：試行錯誤から生まれた「失敗時ロールバック」「UUID返却」「暗黙フォールバック禁止」

実際に AI エージェントへ平面図を描かせながら調整する中で、特に効いた 3 つの改善があります。

### ① `0.0` への暗黙フォールバックを禁止する（`required_f64`）
初期の実装では、AI が引数の型を間違えたりキーを落としたりした際、つい `unwrap_or(0.0)` のようにデフォルト値へフォールバックさせがちでした。しかし CAD でこれをやると、**エラーにならずに原点 `(0, 0)` 付近に謎のゴミ図形が量産される** という最悪の挙動になります。

`crates/cadok-mcp/src/utils.rs` では厳格な型チェックを行い、欠落時は「どのキーがなぜ不正か」を LLM が読んで修正できるエラー文を必ず返すようにしました。

```rust
// crates/cadok-mcp/src/utils.rs
/// 必須引数を 0.0 等へ暗黙変換すると不正なデフォルト座標に図形が描かれてしまうため、明示的にエラーを返す
pub fn required_f64(args: &Value, key: &str) -> anyhow::Result<f64> {
    args[key]
        .as_f64()
        .ok_or_else(|| anyhow::anyhow!("Missing or invalid required parameter '{}': expected a number", key))
}
```

### ② 作図コマンドからの UUID 返却と、トランザクション・自動ロールバック
AI に「壁を描いたあと、その壁を複製して反対側へ移動して」と頼むには、作図したエンティティを後から指差しできる必要があります。そこで作図系ハンドラから生成した **Entity UUID** を返すようにし、後続の編集ツール（移動・削除・レイヤー変更）へ繋げられるようにしました。

さらに、`execute_batch_script` や `begin_transaction` / `commit_transaction` では、バッチの途中で 1 コマンドでも失敗した場合は **トランザクションを自動ロールバック** し、中途半端な残骸が図面に残らないようにしています。成功時も複数ステップの作図が **人間の `Ctrl+Z` 1 回** で元に戻せます。任意タイミングのスナップショット用には `create_checkpoint` / `restore_checkpoint` も用意しました。

### ③ パストラバーサルと UNC パス遮断（`validate_safe_path`）
図面出力系ツール（DXF / PDF / SVG 等）を LLM が呼び出す際、システム領域やネットワーク共有へ誤出力させないよう、`validate_safe_path` で `..` によるパストラバーサル、UNC パス（`\\` / `//`）、ワークスペース・システム一時領域・`%APPDATA%\CADOK` 外の絶対パスをすべて拒否しています。

:::details 実際に AI クライアントへ投げるプロンプト例
```text
CADOK を使って、幅 6000mm × 奥行 4000mm のワンルーム平面図を描いてください。
壁厚は 120mm、南側に幅 1800mm の窓、北側に幅 800mm のドアを配置し、外寸の寸法線も入れてください。
作図後は validate_geometry と take_screenshot で重なりや抜けがないか確認してください。
```
:::

:::message alert
**WEB版（ブラウザ版）では AI / MCP 連携は利用できません。**
ローカルプロセス間通信と自動起動を行う仕組みのため、デスクトップ版（Windows 版ベータ公開中／macOS 版準備中）専用の機能です。また、AI 操作の実行には外部 AI クライアント環境および各サービスの契約が別途必要です（通常の手動製図は AI 契約なしで無料で利用できます）。
:::

---

## あわせて読みたい

- [Rust + wgpu + egui で2D建築CADを自作｜DesktopとWasmを単一コードベースで両立した設計](https://zenn.dev/cadok/articles/zenn_rust_wasm_mcp_cad)
- [サーバー送信なしでJWW/DXF/DWGを開く｜Rust + WebAssembly 製 2D CAD の互換・ブラウザ設計](https://zenn.dev/cadok/articles/zenn_wasm_jww_dxf_dwg_cad)

---

## まとめ

CAD の MCP サーバーは「作図 API を並べるだけ」では実務で使い物にならず、**①コンテキスト溢れを防ぐページネーションと視覚自己検証、②`0.0` フォールバック禁止と失敗時ロールバック、③`runtime.json` によるゼロコンフィグ自動起動** といった地味な安全網・試行錯誤が効いてきます。

※ 本体ソフトウェアはプロプライエタリライセンス（現在無料公開中）です。まずは [Windows ベータ版](https://github.com/sazane0/cadok-releases/releases) から試してみてください（ブラウザ上で手動製図を試したい場合は [WEB版](https://cad.ofkanazawa.com/app/) をご利用いただけます）。ご感想や技術的なフィードバックは [公式 X (@cadofkanazawa)](https://x.com/cadofkanazawa) までぜひお寄せください。
