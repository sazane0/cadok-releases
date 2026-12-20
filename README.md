# CADOK Releases

**CADOK** — JW操作と汎用CAD操作を選べる、日本発の2D建築CAD（Web版・Windows版ベータ公開中／macOS版準備中）。

![CADOK メイン画面](https://cad.ofkanazawa.com/images/hero_main.png)

- **公式サイト**: https://cad.ofkanazawa.com/
- **WEB版（インストール不要・PCブラウザ専用）**: https://cad.ofkanazawa.com/app/
- **最新バイナリ（Releases）**: https://github.com/sazane0/cadok-releases/releases/latest

---

## 主な特徴

- **選べる2つの操作感**:
  - **JW操作モード**: Lクリック＝任意点・作図／Rクリック＝点読取・交点スナップの左右完全分離、AM/PMクロックメニュー、両ボタンドラッグに対応。
  - **汎用操作モード**: AutoCAD等の一般的な2D CADに近い、左ドラッグでの窓／交差選択、グリップ編集、OSNAP（F3）、直交拘束（F8）、短縮コマンドに対応（設定からいつでも切替可能）。
- **1:1モデル空間 ＆ JWW / DXF / DWG 対応**:
  - 1:1実寸モデル空間 ＋ ByLayer ＋ ペーパー空間をベースに、JWW / DXF / DWG の読み書き、ブロック・表（CSV読込）・ハッチング・縮尺付きPDF出力に対応。
- **外部送信なしのローカル処理**:
  - WEB版・デスクトップ版ともに図面データを外部サーバーへ送信せず、手元の環境で完結します。
- **AI（MCP）連携（デスクトップ版）**:
  - 同梱の `cadok-mcp.exe` により、Claude Code や Codex などのAIクライアントからMCP経由で作図・編集を行えます（※外部AIクライアント契約が別途必要／WEB版は非対応）。

---

## ダウンロード・利用環境

| 環境 | ステータス | 入手方法・備考 |
| --- | --- | --- |
| **WEB版（ブラウザ）** | 公開中（プレビュー） | [ブラウザで開く](https://cad.ofkanazawa.com/app/)（登録不要・PCブラウザ専用） |
| **Windows版 (x64)** | ベータ公開中 (`v0.1.0-beta.1`) | [Releases](https://github.com/sazane0/cadok-releases/releases/latest) からインストーラー（`*-setup.exe`）またはポータブルZIPを取得 |
| **macOS版** | 準備中 | 順次公開予定 |

> **Windows版 初回起動時のご注意**:
> 未署名ベータ版のため、Windows SmartScreen が表示された場合は「詳細情報」→「実行」で起動してください。ダウンロード後は各リリースに添付されている `SHA256SUMS.txt` でハッシュ照合を行えます。

---

## 利用条件・法務表記・お問い合わせ

- **利用規約**: https://cad.ofkanazawa.com/terms.html
- **プライバシーポリシー**: https://cad.ofkanazawa.com/privacy.html
- **ライセンス**: [LICENSE](./LICENSE)（試用無料／複製・改変・再配布・転売・リバースエンジニアリング禁止）
- **ご感想・不具合報告**: cad@ofkanazawa.com

<details>
<summary>権利表記・免責事項</summary>

- 「Jw_cad」（通称：JW）は清水治郎氏・田中善文氏によって開発・公開されているソフトウェアです。CADOKは独立して開発されたソフトウェアであり、Jw_cadの公式製品・後継・提携関係にあるものではありません。
- JWW・DXF・DWG形式の読み書きは独自実装による互換対応（Non-TrustedDWG）であり、すべての図形要素・属性・表示の完全な再現を保証するものではありません。実務でのご利用前には出力結果をご確認ください。
- 本ソフトウェアは現状有姿（AS IS）で提供されます。詳細は利用規約をご確認ください。

</details>