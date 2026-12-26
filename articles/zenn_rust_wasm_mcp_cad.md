---
title: "Rust + wgpu + egui で2D建築CADを自作｜DesktopとWasmを単一コードベースで両立した設計"
emoji: "📐"
type: "tech"
topics: ["rust", "webassembly", "wgpu", "egui", "cad"]
published: true
---

Rust（Edition 2024）と `wgpu` + `egui` を使い、Desktop 版（Windows ベータ公開中）と WebAssembly 版（ブラウザ完結）の両方で動く 2D 建築・製図 CAD **「CADOK」** を作りました。

![CADOK エディタ全体画面](/images/hero_main.png)

- **WEB版（登録不要・サーバー送信なし）**: https://cad.ofkanazawa.com/app/
- **公式サイト**: https://cad.ofkanazawa.com/
- **Windows ベータ版リリース**: https://github.com/sazane0/cadok-releases/releases
- **公式 X（最新情報・動画デモ）**: https://x.com/cadofkanazawa
- **公式 YouTube**: https://www.youtube.com/@cadok%E5%85%AC%E5%BC%8F

本記事では、**「単一の Rust コードベースから Desktop バイナリと WebAssembly の両方を破綻なくビルド・描画する設計」** と、数万図形を扱うための **ECS（`hecs`）＋ R-tree（`rstar`）構成** でハマったポイントを中心に解説します。

---

## なぜ Rust + wgpu + egui で 2D CAD を作ったのか

日本の建築・設備・土木の現場では、**Jw_cad（`.jww`）** のマウス操作体系が広く使われています。左クリック（L）で任意点・作図、右クリック（R）で端点・交点スナップ読取（消去コマンド実行時は一発消去）、右ボタンドラッグでクロックメニュー（12方向×内外周などの独自ジェスチャーメニュー）、両ボタンドラッグでズーム・パンを行うリズムは、慣れると非常に高速です。

一方で、Jw_cad は Windows 専用のため Mac や制限端末から開けず、無料のオンライン変換サイトは機密図面を外部サーバーへ送る懸念があります。さらに現場では `.dxf` / `.dwg` / `.sfc`（SXF P21）とのやり取りも欠かせません。

そこで CADOK では、操作の手癖（JW操作モード／AutoCAD風の汎用CADモードをワンクリック切替）はそのまま継承しつつ、エンジンとデータ構造（1:1 実寸モデル空間）を Rust で組み直すことにしました。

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

### 描画ループとスナップ検索を分離する

2D CAD で最も重くなりやすいのが「毎フレームの描画」と「マウス移動ごとの端点・交点・近接スナップ検索」です。

CADOK では、エンティティの属性（レイヤー、線色、線種、ジオメトリ本体）を **`hecs`（ECS）** で管理し、空間検索のインデックスだけを **`rstar`（R-tree）** に持たせています。カーソル付近の矩形範囲で `rstar` から候補エンティティを数個に絞り込んだうえで、`cadok-geometry` で厳密な交点・垂線計算を行うため、図形数が増えてもマウス追従が重くなりません。

---

## Desktop と Wasm の両立でハマったポイント

`cadok-app/Cargo.toml` では、`target_arch = "wasm32"` の有無で依存クレートとバックエンドを明確に切り分けています。

```toml
# 1. std::time::Instant は Wasm でパニックするため web-time へ統一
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

実装時に特に気をつけた点は以下の 3 つです。

1. **`std::time::Instant` の排除**: ダブルクリック判定やアニメーション計測で `std::time::Instant` をそのまま使うとブラウザ上で即パニックします。ワークスペース全体で `web-time` に統一しました。
2. **ブロッキング処理の排除**: Desktop では `pollster` で非同期初期化を待機し、`tiny_http` でローカル HTTP（MCP 連携用）を待ち受けますが、Wasm ではこれらを `cfg(not(target_arch = "wasm32"))` で完全に切り離しています。
3. **Wasm 側の描画とファイル書き出し**: `wgpu` に `webgl` フィーチャーを指定し、PDF や図面の書き出しは `web-sys` の `Blob` ＋ `HtmlAnchorElement` でブラウザ内メモリから直接ダウンロードさせることで、サーバー送信ゼロの構成にしています。

---

## 「普段は推論 0%、必要な時だけ AI（MCP）」という切り分け

CAD の手動製図では、AI が勝手に「たぶんここだろう」と座標を推測して動かすと図面精度が損なわれます。そのため `cadok-geometry` と `cadok-commands` は確定的な幾何数理のみで動作させ、デスクトップ版でのみローカル専用の MCP サーバー（`cadok-mcp`）を同梱する分離構成にしました。

また、2.5D・日影図・天空率・DOS 式表計算・BAT 外部変形などは意図的に対象外とし、2D 基本製図と現代的な図面互換（1:1 モデル空間、透過、ByLayer、MTEXT、ブロック、ポリライン、ハッチング）の品質に集中しています。

:::message alert
**WEB版（ブラウザ版）の制約について**
WEB版では **AI / MCP 連携** および **複数レイアウト一括 PDF 出力** は利用できません（現在表示中の図面の PDF 書き出しには対応しています）。これらはデスクトップ版（Windows 版ベータ公開中／macOS 版準備中）向けの機能です。
:::

---

## まとめ

- **WEB版（Wasm プレビュー）**: 登録不要・サーバー送信なしで JWW / DXF / DWG / SFC の閲覧・編集・PDF 出力が可能（https://cad.ofkanazawa.com/app/ ）
- **Windows 版（ベータ）**: 大容量図面、複数レイアウト一括 PDF 出力、ローカル MCP 連携に対応（https://github.com/sazane0/cadok-releases/releases ）
- **macOS ネイティブ版**: 現在リリース準備中

※ 本体ソフトウェアはプロプライエタリライセンス（現在無料公開中）です。まずは WEB 版で手元の図面やサンプル図面を開き、操作感や出力結果を試してみてください。最新情報やご要望は [公式 X (@cadofkanazawa)](https://x.com/cadofkanazawa) までお寄せください。
