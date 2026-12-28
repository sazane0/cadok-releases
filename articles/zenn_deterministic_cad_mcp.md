---
title: "Rust製2D CADにローカルMCPサーバーを自作してAI作図させる設計（自動起動・安全策）"
emoji: "🤖"
type: "tech"
topics: ["mcp", "rust", "ai", "cad", "claudecode"]
published: true
---

CAD に AI を組み込もうとすると、「普段の手動製図まで AI が勝手に『たぶんここだろう』と推測・補正し始めると、図面精度が壊れて実務で使えない」というジレンマに直面します。

Rust + `wgpu` + `egui` 製の 2D 建築 CAD **「CADOK」**（Windows デスクトップ版公開中／macOS 版準備中）では、この課題を避けるため **「普段は推論 0%、必要なときだけ MCP（Model Context Protocol）経由で AI に任せる」** という分離アーキテクチャを採用しています。

![MCP経由でAIが平面図を作図するデモ](https://cad.ofkanazawa.com/images/showcase_ai.gif)

▼ AI（Claude / Cursor）が MCP 経由で 2D 平面図を自動作図＆手動修正する実演動画

@[youtube](5pKVh-DQ6e8)

- **公式サイト**: https://cad.ofkanazawa.com/
- **CAD × AI（MCP）連携ガイド**: https://cad.ofkanazawa.com/guides/cad-mcp-ai.html
- **Windows ベータ版リリース**: https://github.com/sazane0/cadok-releases/releases
- **公式 X（最新情報・動画デモ）**: https://x.com/cadofkanazawa
- **公式 YouTube**: https://www.youtube.com/@cadok%E5%85%AC%E5%BC%8F

本記事では、**外部 MCP SDK に頼らず Rust で実装した `cadok-mcp` の通信・自動起動の仕組み** と、**LLM に誤作図・不正ファイルアクセスをさせないガードレール設計** を解説します。

---

## 1. 手動製図コアと AI エージェントの責任分離

CADOK の製図エンジン（`cadok-geometry` / `cadok-commands`）はすべて確定的な幾何数理のみで動作し、プレビュー描画とクリック確定が単一の幾何生成関数（SSOT）を共有しています。手動操作中に LLM が座標やスナップを書き換えることは一切ありません。

そのうえで、建築・設備実務に合わせた mm 単位の **1:1 実寸モデル空間（`cadok-core`）** を MCP 経由で外部 AI クライアント（Claude Desktop / Cursor / Antigravity / Gemini CLI / Codex 等）へ公開しています。実寸座標と名前付きレイヤー・ByLayer で統一されているため、「幅 6000mm × 奥行 4000mm の部屋の枠（壁芯）を描く」といった指示でも縮尺ズレが起きにくくなっています。

---

## 2. `cadok` ＋ `cadok-mcp` のローカル連携アーキテクチャ

デスクトップ版 CADOK では、本体バイナリ（`cadok`、Windows では `cadok.exe`）と MCP サーバーバイナリ（`cadok-mcp`）が協調して動作します。

```text
[AIクライアント (Claude / Cursor / Antigravity)]
        │  JSON-RPC 2.0 (stdin / stdout)
        ▼
  [cadok-mcp]
        │  Local HTTP (reqwest -> tiny_http) + Bearer Token
        ▼
    [cadok]  ──▶ 1:1 モデル空間へ作図・編集を即時反映
```

`crates/cadok-mcp` では、外部の重い MCP フレームワークに依存せず、以下の仕組みを Rust で直接実装しています。

- **行単位 JSON-RPC 2.0 ループと Protocol Negotiation**: `stdin` / `stdout` 上で `initialize`（`2024-11-05` / `2025-03-01` / `2025-06-18`）をネゴシエーションし、ID を持たない Notification（`notifications/initialized` 等）はレスポンスを返さず処理します。
- **Tools だけでなく Resources / Prompts も提供**: 線・矩形・文字・寸法・レイヤー操作などのツール群に加え、`cadok://drawing/summary` などの Resources や平面図作図用の Prompts も実装しています。
- **動的ポート＆自動起動（`runtime.json` + TCP ポーリング）**: `cadok` 起動時にローカル専用の HTTP 待受（`tiny_http`）をランダムトークン認証付きで有効化し、ランタイム情報ファイルへポートとトークンを書き出します。`cadok-mcp` はまず現在ポートへ 250ms タイムアウトの TCP 疎通確認を行い、**CADOK 本体が閉じていれば自動で `cadok` を起動して待機** したうえでコマンドを中継します。

---

## 3. AI の誤呼び出しとパス操作を防ぐガードレール

LLM に CAD を操作させる場合、引数の型崩れや不正なファイルパス指定への防御が欠かせません。`crates/cadok-mcp/src/utils.rs` では以下のバリデーションを入れています。

1. **厳格な引数チェック（`required_f64` 等）**: 必須の数値引数が欠落・型違いのときに暗黙で `0.0` にフォールバックさせると原点にゴミ図形が描かれてしまうため、明示的にエラーを返します。
2. **ファイルパス制限（`validate_safe_path`）**: パストラバーサル（`..`）、UNC ネットワークパス（`\\` / `//`）、およびカレントワークスペース・システム一時ディレクトリ・アプリデータ領域外の絶対パスを拒否します。
3. **トランザクションによる Undo 統合**: 複数ステップの作図コマンドを `begin_transaction` / `commit_transaction` で囲むことで、AI が 10 本の壁を描いたあとでも人間が `Ctrl+Z` 1 回でまとめて元に戻せるようにしています。

---

## 4. ワンクリック自動登録とプロンプト実例

MCP ツールの導入でつまずきやすい `claude_desktop_config.json` 等の手動編集を減らすため、環境変数の手動設定を不要にし、アプリ内の **ヘルプ → AI / MCP 連携設定...** から「自動登録」ボタン（または `--print-config` 出力のコピー）だけで登録できるようにしました。

実際に AI クライアントへ以下のようなプロンプトを投げると、CADOK が起動して作図が行われます。

> CADOK を使って、幅 6000mm × 奥行 4000mm のワンルーム平面図を描いてください。壁厚は 120mm、南側に幅 1800mm の窓、北側に幅 800mm のドアを配置し、外寸の寸法線も入れてください。

:::message alert
**WEB版（ブラウザ版）では AI / MCP 連携は利用できません。**
ローカル環境でのプロセス間連携を行う仕組みのため、デスクトップ版（Windows 版ベータ公開中／macOS 版準備中）専用の機能です。また、AI 操作の実行には外部 AI クライアント環境および各サービスの契約が別途必要です（通常の手動製図は AI 契約なしで無料で利用できます）。
:::

---

## あわせて読みたい

- [Rust + wgpu + egui で2D建築CADを自作｜DesktopとWasmを単一コードベースで両立した設計](https://zenn.dev/cadok/articles/zenn_rust_wasm_mcp_cad)
- [サーバー送信なしでJWW/DXF/DWGを開く｜Rust + WebAssembly 製 2D CAD の互換・ブラウザ設計](https://zenn.dev/cadok/articles/zenn_wasm_jww_dxf_dwg_cad)

---

## まとめ

AI が MCP 経由で生成した壁・窓・寸法は、そのまま CADOK のネイティブエンティティとして 1:1 モデル空間に配置されます。下図の枠組みを AI に描かせたあと、細かい納まりや仕上げを人間が JW 操作モードや汎用 CAD モードで手直しする使い方が可能です。

※ 本体ソフトウェアはプロプライエタリライセンス（現在無料公開中）です。まずは [Windows ベータ版](https://github.com/sazane0/cadok-releases/releases) から試してみてください（ブラウザ上で手動製図を試したい場合は [WEB版](https://cad.ofkanazawa.com/app/) をご利用いただけます）。ご感想やご要望は [公式 X (@cadofkanazawa)](https://x.com/cadofkanazawa) までお寄せください。
