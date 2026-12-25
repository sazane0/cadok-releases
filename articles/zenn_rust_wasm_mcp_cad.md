---
title: "Rust + wgpu + egui で2D建築CADを作り、Wasmブラウザ版とMCPサーバーを実装した話"
emoji: "📐"
type: "tech"
topics: ["rust", "webassembly", "mcp", "egui", "cad"]
published: false
---

Rust（Edition 2024）+ `wgpu` + `egui` でクロスプラットフォームの 2D 建築・製図 CAD **「CADOK」** を開発し、ブラウザ版（WEB版プレビュー）および Windows デスクトップ版（v0.1.0-beta.5）を公開しています。

- **公式サイト**: https://cad.ofkanazawa.com/
- **WEB版（登録不要・ブラウザ完結）**: https://cad.ofkanazawa.com/app/
- **Windows ベータ版リリース**: https://github.com/sazane0/cadok-releases/releases

本記事では全体のアーキテクチャと、単一 Rust コードベースで Desktop と WebAssembly を両立させた設計について解説します。各テーマの詳細は以下のシリーズ記事にまとめています。

- **Wasm・フォーマット互換編**: [サーバー送信なしでJWW/DXF/DWGを開く設計（公開後にURL差し替え）](#)
- **AI・MCP連携編**: [「普段は推論0%」の2D CADにローカルMCPサーバーを繋ぐ設計（公開後にURL差し替え）](#)

![CADOK エディタ全体画面](/images/hero_main.png)

---

## なぜ新しい 2D CAD を Rust で作ったのか

日本の建築・設備・土木の現場では、長年使われてきた **Jw_cad（`.jww`）** の操作体系が定着しています。

左クリック（L）で任意点や作図を行い、右クリック（R）で端点・交点のスナップ読取（消去コマンド実行時は一発消去）を行う左右分離の操作、右ボタンドラッグで開くクロックメニュー（12方向×内外周などの独自ジェスチャーメニュー）、そして両ボタンドラッグによるズーム・パンは、慣れると非常に高速に図面を引けます。

一方で、実務の現場では環境やデータ連携の課題も増えています。Jw_cad は Windows 専用のため Mac や制限端末でそのまま開けず、無料のオンライン変換サイトは機密図面を外部サーバーへアップロードする懸念があります。また、元請けが `.dxf` / `.dwg`、協力会社が `.jww`、公共土木系が `.sfc`（SXF P21）と形式が分断されがちです。

そこで CADOK では、指に馴染んだ操作体系を「JW操作モード」として継承しつつ、内部のデータ構造と描画エンジンを **1:1 実寸モデル空間 + Rust ベース** で組み直す方針を採りました（AutoCAD 等に近い左ドラッグ窓選択・OSNAP `F3`・直交 `F8` を使う「汎用CADモード」へのワンクリック切替にも対応しています）。

![JW操作モードのクロックメニュー表示](/images/showcase_clock.png)

:::message
CADOK は独立して開発されたソフトウェアであり、Jw_cad の公式製品・後継・提携関係にあるものではありません。また、JWW / DXF / DWG（Non-TrustedDWG）の読み書きは独自互換実装であるため、すべての要素の完全再現を保証するものではなく、実務での利用前には出力結果の確認を推奨しています。
:::

---

## ワークスペース構成と `hecs` / `rstar` の役割分担

CADOK は 1 つの Rust ワークスペース（`edition = "2024"`）から、デスクトップバイナリと WebAssembly（[Trunk](https://trunkrs.dev/) でビルド）の両方を生成しています。

```text
crates/
├── cadok-core       # 1:1モデル空間・エンティティ・レイヤー・ByLayer等の基盤データ構造
├── cadok-ecs        # hecs ベースの ECS 管理
├── cadok-geometry   # 確定的な幾何演算・スナップ・rstar による R-tree 空間インデックス
├── cadok-graphics   # wgpu + egui による 2D 描画パイプライン
├── cadok-commands   # 作図・編集コマンドとステートマシン
├── cadok-ui         # コントロールバー・クロックメニュー・汎用/JWモード切替UI
├── cadok-dxf        # DXF 入出力（dxf クレート等）
├── cadok-dwg        # DWG 入出力（acadrust ベースの互換実装）
├── cadok-jww        # JWW 入出力
├── cadok-sfc        # SXF (SFC / P21) 入出力
├── cadok-pdf        # printpdf による縮尺付き PDF 出力
├── cadok-mcp        # ローカル MCP サーバー (cadok-mcp)
└── cadok-app        # Desktop / WebAssembly エントリポイント
```

数万要素を超える図面でもスナップ判定や画面描画を重くしないため、データ管理には **ECS（`hecs`）**、空間検索には **R-tree（`rstar`）** を併用しています。図形の属性（レイヤー、線色、線種、ジオメトリ本体）を `hecs` で保持し、マウスカーソル付近のヒットテストや端点・交点スナップの候補絞り込みを `rstar` に任せることで、描画ループと幾何スナップの両方を高速に保っています。

---

## Desktop と WebAssembly を単一コードベースで保つ工夫

`cadok-app/Cargo.toml` では、ターゲットアーキテクチャごとに依存関係を明確に分離しています。

```toml
# 共通: std::time::Instant の代わりに web-time を使い Wasm パニックを回避
web-time.workspace = true

[target.'cfg(not(target_arch = "wasm32"))'.dependencies]
pollster.workspace = true
tiny_http.workspace = true

[target.'cfg(target_arch = "wasm32")'.dependencies]
wasm-bindgen.workspace = true
wasm-bindgen-futures.workspace = true
console_error_panic_hook.workspace = true
wgpu = { workspace = true, features = ["webgl"] }
web-sys = { workspace = true, features = ["Blob", "HtmlAnchorElement", "Storage", "Url", "Window"] }
```

ブラウザ上ではスレッドブロッキングができないため、`pollster` やローカル HTTP 待受の `tiny_http` は `not(target_arch = "wasm32")` 側に限定しています。逆に Wasm 側では `wgpu` の `webgl` フィーチャーを有効化し、PDF や図面ファイルの書き出しは `web-sys` の `Blob` と `HtmlAnchorElement` を介してブラウザから直接ダウンロードさせる構成にしました。

WEB 版のローカル完結処理とフォーマット変換の詳細は、以下の記事で掘り下げています。
- 👉 [サーバー送信なしでJWW/DXF/DWGを開く設計（公開後にURL差し替え）](#)

---

## 「普段は推論 0%、必要な時だけ AI（MCP）」という設計

CAD の手動製図では、AI が勝手に「たぶんここだろう」と座標を推測して動かすと図面精度が損なわれます。そのため `cadok-geometry` と `cadok-commands` は確定的な幾何数理のみで動作させ、デスクトップ版でのみローカル専用の MCP サーバー（`cadok-mcp`）を同梱する分離構成にしました。

AI クライアント（Claude Desktop / Cursor / Antigravity 等）から指示したときだけ `cadok-mcp` が `cadok` 本体と通信し、1:1 モデル空間上に図形を描画・検証します。詳しくは以下の記事をご覧ください。
- 👉 [「普段は推論0%」の2D CADにローカルMCPサーバーを繋ぐ設計（公開後にURL差し替え）](#)

:::message alert
**WEB版（ブラウザ版）の制約について**
WEB版では **AI / MCP 連携** および **複数レイアウト一括 PDF 出力** は利用できません（現在表示中の図面の PDF 書き出しには対応しています）。これらはデスクトップ版（Windows 版ベータ公開中／macOS 版準備中）向けの機能です。
:::

---

## やらないことを決める（スコープの割り切り）

Jw_cad には長年かけて追加された機能が多くありますが、CADOK では基本製図と現代的な図面互換（1:1 モデル空間、レイヤー透過、ByLayer、MTEXT、ブロック作成／分解、ポリライン、ハッチング）の品質を優先するため、**2.5D、日影図、天空率、DOS 式表計算、BAT 外部変形** などは対象外としています。

---

## まとめ

- **WEB版（Wasm プレビュー）**: 登録不要・サーバー送信なしで JWW / DXF / DWG / SFC の閲覧・編集・PDF 出力が可能（https://cad.ofkanazawa.com/app/ ）
- **Windows 版（ベータ）**: 大容量図面、複数レイアウト一括 PDF 出力、ローカル MCP 連携に対応（https://github.com/sazane0/cadok-releases/releases ）
- **macOS ネイティブ版**: 現在リリース準備中

※ 本体ソフトウェアはプロプライエタリライセンス（現在無料公開中）です。まずは WEB 版で手元の図面やサンプル図面を開き、操作感や出力結果を試してみてください。
