---
title: "サーバー送信なしでJWW/DXF/DWGを開く｜Rust + WebAssembly 製 2D CAD の互換・ブラウザ設計"
emoji: "🌐"
type: "tech"
topics: ["rust", "webassembly", "cad", "dxf", "egui"]
published: true
---

Rust + `wgpu` + `egui` で開発した 2D 建築・製図 CAD **「CADOK」** の WEB 版では、`.jww`（Jw_cad）、`.dxf` / `.dwg`（AutoCAD 系）、`.sfc`（SXF P21）を外部サーバーへ一切アップロードせず、ブラウザ内のローカルメモリだけで閲覧・編集・縮尺付き PDF 書き出しまで行えます。

![WEB版で図面を開いた画面](https://cad.ofkanazawa.com/images/showcase_layers.png)

▼ ブラウザだけで JWW / DXF を開いて縮尺 PDF 出力する実演動画（約1分30秒）

@[youtube](24HliLOEIok)

- **WEB版（登録不要・ブラウザ完結）**: https://cad.ofkanazawa.com/app/
- **公式サイト**: https://cad.ofkanazawa.com/
- **JWW ブラウザ・Mac 対応ガイド**: https://cad.ofkanazawa.com/guides/jww-browser.html
- **公式 X（最新情報・動画デモ）**: https://x.com/cadofkanazawa
- **公式 YouTube**: https://www.youtube.com/@cadok%E5%85%AC%E5%BC%8F

本記事では、**「機密図面を外部サーバーに送らずブラウザ内で完結させる技術構成」** と、**「JWW のグループ縮尺を 1:1 モデル空間へ正規化する変換方針」** について解説します。

---

## 1. 「外部サーバーに送らない」を Wasm + `web-sys` で実現する

実務の建築・設備図面には未公開の計画や施主情報が含まれるため、オンラインの無料変換サイトへファイルをアップロードできない現場が多くあります。

CADOK の WEB 版は、`cadok-app` を [Trunk](https://trunkrs.dev/) で `wasm32-unknown-unknown` 向けにビルドした静的アセット群です。初回アクセス時に Wasm バイナリとフォント等の同一オリジンアセットを読み込んだ後は、ファイルを解析してサーバーへ送る通信処理自体が存在しません。

ファイル入出力もブラウザ標準 API のみで完結させています。読み込み時はブラウザのローカルメモリ上へバイト列を展開してパースし、書き出し時（`.dxf` / `.dwg` / `.jww` / `.pdf`）は `web-sys` の `Blob` と `Url::create_object_url_with_blob`、`HtmlAnchorElement` を組み合わせてローカルへ直接ダウンロードさせます。

---

## 2. フォーマット互換と「縮尺・文字コード」の変換方針

各フォーマットは独立したクレートに切り出し、共通の `cadok-core`（1:1 実寸モデル空間・名前付きレイヤー・ByLayer 属性）へ正規化してマッピングしています。

| 対象形式 | クレート | 主な実装方針と使用クレート |
| :--- | :--- | :--- |
| **JWW** | `cadok-jww` | `encoding_rs` で Shift-JIS 文字列をデコードしつつ、グループ縮尺から 1:1 モデル空間へ座標変換 |
| **DXF** | `cadok-dxf` | `dxf` クレート等を用いたテキスト/バイナリ DXF の入出力 |
| **DWG** | `cadok-dwg` | `acadrust` をベースとした独自互換実装（Non-TrustedDWG） |
| **SXF** | `cadok-sfc` | CALS/EC の SFC / P21 形式の読み書き |
| **PDF** | `cadok-pdf` | `printpdf` による用紙サイズ・余白・縮尺（または用紙フィット）・モノクロ指定付き出力 |

実務で最も問題になりやすいのが **「JWW のグループ別縮尺（例：S=1/100）と、DXF/DWG の 1:1 モデル空間の整合」** です。`cadok-jww` では JWW 側の図面縮尺設定とレイヤグループごとの縮尺係数（`Scale`）を読み取り、すべて 1:1 の実寸座標系へスケーリングして内部空間へ展開します。そのため、JWW を開いて DXF/DWG へ書き出す際も実寸空間として扱いやすくなります。

現状の互換対応では、線・矩形・円／円弧・楕円・ポリライン・文字（MTEXT）・寸法・ハッチング・ブロックなどの基本要素を中心に対応しています。一方、ソフト固有の特殊な複合オブジェクトや外部参照・未対応の拡張属性は完全再現できない場合があります。

:::message
CADOK は独立して開発されたソフトウェアであり、Jw_cad の公式製品・後継・提携関係にあるものではありません。また、JWW / DXF / DWG の読み書きは独自実装による互換対応（DWG は Non-TrustedDWG）であり、すべての要素の完全再現を保証するものではありません。実務での提出前には出力結果のご確認を推奨しています。
:::

:::message
**手元の図面で今すぐ試せます（登録不要・外部送信なし）**
[CADOK WEB版（https://cad.ofkanazawa.com/app/）](https://cad.ofkanazawa.com/app/) を開いて、`.jww` / `.dxf` / `.dwg` / `.sfc` ファイルをブラウザへドラッグ＆ドロップするだけで表示・確認できます。
:::

---

## 3. 閲覧した図面をそのまま直せる 2 種類の操作モード

ブラウザ上で図面を開いて確認したあと、少しだけ修正して PDF や DXF で返したい場面に対応するため、操作モードはステータスバーからワンクリックで切り替えられます。

![汎用CADモードでの作図・編集画面](https://cad.ofkanazawa.com/images/showcase_modern_cad.png)

- **JW操作モード**: 左クリック（任意点・作図）と右クリック（端点・交点スナップ読取／消去コマンド時は一発消去）の分離、右ボタンドラッグのクロックメニュー（12方向×内外周等）、両ボタンドラッグによるズーム・移動。
- **汎用CADモード**: 左ドラッグによる窓／交差選択、グリップ編集、OSNAP（`F3`）、直交モード（`F8`）、右クリックコンテキストメニュー。

---

## あわせて読みたい

- [Rust + wgpu + egui で2D建築CADを自作｜DesktopとWasmを単一コードベースで両立した設計](https://zenn.dev/cadok/articles/zenn_rust_wasm_mcp_cad)

---

## 4. WEB 版の制約とデスクトップ版との使い分け

ブラウザのメモリ空間とセキュリティモデルの制約上、**複数レイアウト一括 PDF 出力** や **AI / MCP 連携**（ローカルプロセス間通信が必要なため）、および非常に巨大な図面の長時間作業はデスクトップ版（Windows ベータ公開中／macOS 版準備中）向けの機能としています。

※ 本体ソフトウェアはプロプライエタリライセンス（現在無料公開中）です。手元に図面ファイルがない状態でも、WEB 版（https://cad.ofkanazawa.com/app/ ）上で新規作図やサンプル図面を開いて操作感や PDF 書き出しを確認できます。ご感想や「この図面が開けなかった」といったフィードバックは [公式 X (@cadofkanazawa)](https://x.com/cadofkanazawa) や WEB版内の1問アンケートからお寄せください。
