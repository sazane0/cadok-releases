---
title: "Rust製2D CADで10万図形を0.02msスナップする｜hecs + rstar 空間インデックス設計と実測"
emoji: "⚡"
type: "tech"
topics: ["rust", "egui", "webassembly", "cad", "algorithm"]
published: false
---

2D CAD の操作感で最も致命的なのが、**「図面が大きくなるほどマウス移動時のスナップ（端点・交点・近接点）と描画カリングが重くなる問題」** です。

この課題に向き合ったとき、ふと疑問に思ったのが **「最近のゲームは数万〜何十万ものオブジェクトやポリゴンが動いているのに、なぜ 60fps で驚くほどスピーディーに動くのか？」** という点でした。そこでゲーム開発や地図システムで使われている空間データ構造を調査したことが、**ECS（[`hecs`](https://crates.io/crates/hecs)）** と **R-tree 空間インデックス（[`rstar`](https://crates.io/crates/rstar)）** の採用に繋がっています。

Rust + `wgpu` + `egui` で開発している 2D 建築・製図 CAD **「CADOK」** では、この組み合わせにより **10万エンティティ環境でも線形探索比 約 602.5倍（`350.1µs` → `581ns`、単発スナップ `20.8µs`、ビューポートカリング `263.5µs`）** の高速な空間検索を達成しています。

- **WEB版（登録不要・ブラウザ完結）**: https://cad.ofkanazawa.com/app/
- **公式サイト**: https://cad.ofkanazawa.com/
- **公式 X（開発ログ・動画デモ）**: https://x.com/cadofkanazawa

本記事では、ゲーム・GIS 領域の技術調査から辿り着いた **R-tree の仕組み** と、10万図形ベンチマーク（`spatial_index_100k_perf_tests.rs`）の実装・実測データを公開します。

---

## 1. ゲーム・地図アプリから学んだ「R-tree」とは何か？

ゲームが大量のオブジェクトを高速にさばける背景には、メモリ配置を最適化する **ECS（Entity Component System）** とともに、**「画面に映らないもの・衝突しないものを最初から計算対象から外す（空間インデックス）」** という仕組みがあります。2D CAD のスナップや画面描画も、まさに「広大な図面の中から、カーソル付近や画面内の図形だけを瞬時に見つけ出す」という同じ問題でした。

### R-tree の仕組みと特徴

**R-tree（Rectangle Tree）** は、図形そのものではなく、各図形を囲む最小の長方形（**AABB：軸平行バウンディングボックス**）を階層的にグループ化して木構造にするアルゴリズムです。

```text
[ルート矩形 (図面全体)]
  ├── [中間矩形 A (左エリア)] ──▶ 線分1, 円1, 文字1 ...
  └── [中間矩形 B (右エリア)] ──▶ 線分2, 線分3 ...
```

検索時は「マウスカーソル周辺の小さな矩形と重なる親グループだけ」を上から順に辿るため、図面が 10万件あっても関係のない 99,990件を丸ごとスキップし、$O(\log N)$ で候補へ到達できます。

### どんな分野で採用されているのか？

R-tree（および派生形の R*Tree）は CAD 専用の技術ではなく、大量の空間データを扱う以下の分野で広く使われている定番アルゴリズムです。

- **GIS・地図アプリ / 空間データベース**: Google Maps やカーナビの地図検索、PostgreSQL（PostGIS）や SQLite（R*Tree モジュール）での緯度経度・エリア検索。
- **ゲームエンジンの広域衝突判定（Broad-phase）**: キャラクターや弾幕の当たり判定をいきなり全組み合わせで計算せず、大まかな矩形の重なりで候補を絞る前処理。
- **グラフィックス・レンダリング**: 画面外（ビューポート外）のオブジェクトを描画パイプラインに送らないための高速カリング。

CADOK では、Rust エコシステムで実績のある R*Tree 実装クレート **`rstar`** と、ゲーム開発でよく使われる軽量 ECS **`hecs`** をそのまま建築製図コアへ持ち込みました。

---

## 2. 実測サマリー（100,000 エンティティ環境 ＆ WebAssembly実機）

線分・円・文字が混在する `1000 × 100` グリッド（計 100,000 エンティティ）を生成し、`cargo test --release`（計測環境：`AMD Ryzen 5 3400G` / Windows）で計測した結果は以下の通りです。

| 計測項目 | 処理内容 | 実測時間 |
| :--- | :--- | :--- |
| **10万図形生成** | 100,000 エンティティを `hecs::World` へスポーン | `26.26 ms` |
| **R-tree バルクロード** | 全10万件の AABB を構築して `rstar::RTree` へ一括登録 | `184.59 ms` |
| **ビューポート検索** | 全体面積の約 5% 範囲（ヒット 2,500 件）をカリング抽出 | `263.5 µs`（約 `0.26 ms`） |
| **最近傍端点スナップ（初回）** | 探索半径 `10.0` 以内の最短端点を検索 | `20.8 µs`（約 `0.02 ms`） |
| **線形探索 vs R-tree（100回平均）** | 全件走査（`350.06µs`）と R-tree 検索（`581ns`）の比較 | **約 602.5倍高速** |

また、同じ Rust エンジンを WebAssembly 化した公開中の WEB版（`https://cad.ofkanazawa.com/app/`）についても実機計測を行いました。

| WEB版（Wasm）実測項目 | 計測結果 |
| :--- | :--- |
| **Wasm バイナリサイズ** | `21.5 MiB`（`22,501,041 bytes`） |
| **LCP（初期スプラッシュ表示）** | `293 ms`（TTFB `36 ms` / CLS `0.00`） |
| **コールドロード → キャンバス起動完了** | **約 `5.24 秒`**（キャッシュ無効状態での計測） |

60fps（1フレーム `16.6ms`）の描画ループ内で毎フレーム実行しても、スナップ検索とカリングの合計は `0.3ms` 未満に収まります。

---

## 3. なぜ「ECS + R-tree の2段階分離」にするのか？

CAD のエンティティ（線分・円・円弧・文字・ブロック・ハッチング等）をすべて 1 つの配列で線形探索すると、10万件規模でマウスを動かすたびに $O(N)$ の幾何計算が走り、UI がカクつきます。

CADOK では検索を以下の2段階に分離しています。

1. **第1段階（粗い空間フィルタ：`rstar::RTree`）**
   - `cadok-ecs` 側の `SpatialIndex` が各エンティティのバウンディングボックス（`rstar::AABB`）だけを保持します。
   - 画面描画時はビューポート矩形（`locate_in_envelope_intersecting`）、スナップ時はカーソル周囲の微小矩形で、候補エンティティを数個〜数千個まで $O(\log N)$ で絞り込みます。
2. **第2段階（厳密幾何計算：`cadok-geometry`）**
   - R-tree から返されたごく少数の候補に対してのみ、端点・中点・交点・垂線などの厳密な `f64` 幾何演算を実行します。

```text
[マウス座標 / ビューポート矩形]
        │
        ▼  1. R-tree (rstar::AABB) で候補を数個に絞り込み (~0.6µs〜20µs)
[候補 Entity ID 群]
        │
        ▼  2. hecs::World から実体を取得し、厳密な幾何スナップ計算
[確定スナップ座標 (f64)]
```

### 初期構築は必ず `bulk_load` を使う

図面ファイル（`.jww` / `.dxf` / `.dwg`）を開いた直後に 10万エンティティを 1 件ずつ `insert` すると木構造の再構築コストが膨らみます。CADOK ではファイル読込時の一括構築に `RTree::bulk_load` を使い、開いた直後の構築を約 `185ms` に抑えています。一方、作図や消去といった通常編集時は `insert` / `remove` による増分更新を行います。

---

## 4. テストコードと不変量オラクル検証

`crates/cadok-app/src/spec_tests/spatial_index_100k_perf_tests.rs` では、単なる時間計測だけでなく、検索結果の幾何的正当性（不変量オラクル）も同時に検証しています。

```rust
// ビューポートカリング検索（全体の約 5% の局所領域）
let query_box = AABB::from_corners([5000.0, 5000.0], [10000.0, 10000.0]);
let visible_entities: Vec<_> = spatial
    .tree
    .locate_in_envelope_intersecting(&query_box)
    .collect();

// 端点スナップ検索 (探索半径 10.0)
let snap_pt = Point::new(5200.5, 5000.5);
let snap_result = spatial.find_nearest_endpoint(&snap_pt, 10.0);
let (found_pt, _) = snap_result.unwrap();

// 数学的不変量: 探索半径以内に収まり、既知の格子点と一致すること
let dist = ((found_pt.x - snap_pt.x).powi(2) + (found_pt.y - snap_pt.y).powi(2)).sqrt();
assert!(dist <= 10.0 + EPSILON);
```

また、Wasm 環境では `std::time::Instant::now()` がパニックするため、テストコードを含めワークスペース全体で `web_time::Instant` を使用しています。

:::message
**ブラウザ上でそのまま操作感を試せます（登録不要・無料）**
[CADOK WEB版（https://cad.ofkanazawa.com/app/）](https://cad.ofkanazawa.com/app/) では、図面データを外部サーバーへ一切送信せず、同じ Rust 空間インデックスエンジンがブラウザ（WebAssembly）上で動作します。
:::

---

## あわせて読みたい

- [Rust + wgpu + egui で2D建築CADを自作｜DesktopとWasmを単一コードベースで両立した設計](https://zenn.dev/cadok/articles/zenn_rust_wasm_mcp_cad)
- [サーバー送信なしでJWW/DXF/DWGを開く｜Rust + WebAssembly 製 2D CAD の互換・ブラウザ設計](https://zenn.dev/cadok/articles/zenn_wasm_jww_dxf_dwg_cad)
- [Rust製2D CADに97ツールのMCPサーバーを自作して気づいた設計の勘所と試行錯誤](https://zenn.dev/cadok/articles/zenn_deterministic_cad_mcp)

---

## まとめ

- 10万図形規模でも、`rstar`（R-tree）で候補を絞り、`hecs` + 厳密幾何演算を分離することで **線形探索比 約 602.5倍（`350.1µs` → `581ns`）** のスナップ性能と、ブラウザ（WebAssembly）での **約 5.24秒** のコールド起動を両立できています。
- 巨大な実務図面をオフライン環境でさらに高速に扱いたい場合は、[Windows ベータ版](https://github.com/sazane0/cadok-releases/releases) も公開しています。ご感想や要望は [公式 X (@cadofkanazawa)](https://x.com/cadofkanazawa) までぜひお寄せください。
