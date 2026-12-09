# 📜 更新履歴

更新履歴はこのファイルに記録します。

## v1.1.1（2026-12-09）

### 変更

- コード整形の基準を新設（`.editorconfig` / `.prettierrc.json`：インデント2スペース、LF、ダブルクォート、printWidth 100）し、全コードファイル（HTML/CSS/JS/JSON）に一貫適用。同梱の minified ライブラリ（`lib/pdf.min.js` / `lib/pdf.worker.min.js`）は `.prettierignore` で対象外とした。
- ディレクトリ構造を見直し、`style.css` → `css/style.css`、`app.js` → `js/app.js` へ移設（姉妹サイト amidaya / chibigame と同じ型）。index.html・sw.js・package.json・テスト・ドキュメントの全参照を追随させ、公開URLは変更なし。
- Service Workerのキャッシュ名を dokukaki-v3 に更新。機能・挙動は v1.1.0 から変更なし。

## v1.1.0（2026-12-09）

### 変更

- HTMLをセマンティック構造（header/nav/main/section/footer、見出し階層、skip link）へ基礎から再設計。
- CSSをデザイントークン→ベース→レイアウト→コンポーネントの層構成で再設計。配色・雰囲気は維持し、グラデーション上の白文字はコントラスト比4.5:1以上になる濃色トークンへ分離。
- フッターをブランド＋説明＋ナビ構成に統一。テーマ切り替えボタンの表示を絵文字から文字ラベルへ変更（機能は同一）。
- Service Workerのキャッシュ名を dokukaki-v2 に更新。

## v1.0.0（2026-11-28）

### 追加

- 単体テスト（`tests/`、24件）を新設。PDF ライターの生成物（ヘッダー・ページ数・MediaBox・xref オフセット・埋め込み画像）と、純粋ロジック（ファイル識別・種別判定・履歴スタック・保存データの整形と復元計画）を固定。
- CI に手動実行（workflow_dispatch）と単体テストのステップを追加。

### 変更

- リポジトリを同名で作り直し、バージョンを 1.0.0 にリセット（従来は日付管理）。機能・画面・保存形式は従来どおり。
- DOM に触れない純粋ロジックを `lib/core.js` に切り出し（挙動は同一）。Service Worker のキャッシュ対象に追加し、キャッシュ名を dokukaki-v1 にリセット。
