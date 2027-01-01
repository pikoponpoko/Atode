# Atode 引き継ぎ資料

2026-12-17 時点（`main` = PR #37 までマージ済み）の状態です。開発環境を Claude Code（claude.ai のプロジェクト）から Google Antigravity へ移すためにまとめました。作業ルールは [AGENTS.md](AGENTS.md) を参照してください。

## 1. 概要

- PCとスマホから、記事のURL・ワード・メモをすぐ保存して後で見返すためのWebクリッパー（PWA）
- Google Keep 風のカードUI。データは端末内と、ユーザーの Dropbox（App folder）に保存する。自前のサーバーはない
- Dropbox に置く `atode.md` を Claude の Dropbox コネクタから読めるようにしており、AIに保存内容を渡せる
- 利用者は開発者本人（かずき、GitHub: `pikoponpoko`）のみ

## 2. 公開先

| 用途 | URL | 備考 |
|---|---|---|
| 本番 | https://atode.pikoponpoko.workers.dev/ | Cloudflare Workers。`main` へのマージで自動ビルド・数分で反映 |
| 旧版 | https://pikoponpoko.github.io/Atode/ | GitHub Pages（ブランチから直接公開）。残置しているだけで更新対象外 |
| お試し版 | `https://raw.githack.com/pikoponpoko/Atode/<ブランチ名>/index.html` | PRごとにユーザーへ出す。Dropbox 同期は不可（OAuth のリダイレクト先が違うため） |
| Chrome拡張 | https://github.com/pikoponpoko/Atode/releases/tag/extension-v1.1.0 | `atode-extension.zip` |

- Cloudflare Workers へ移した理由: Galaxy の Chrome では github.io 上の PWA をインストールできなかったため
- Cloudflare 側の設定（Git 連携・ビルド設定）はダッシュボードにあり、リポジトリに `wrangler` 設定ファイルはない。静的ファイルをそのまま配信している
- Cloudflare のブランチ（プレビュー）ビルドは以前から失敗している。本番（`main`）ビルドは成功するので放置している。お試しは raw.githack を使う
- Dropbox の OAuth リダイレクト先は `redirectUri()`（`app.js`）で決まる。github.io のときだけ `/Atode/` 固定、それ以外は `origin + pathname`。新しいドメインで動かすときは Dropbox App Console でリダイレクトURIの追加が必要（ユーザー作業）

## 3. ファイル構成

ビルド工程なし。ファイルをそのまま配信する。

| ファイル | 内容 |
|---|---|
| `index.html` | 画面の骨組み、SVGアイコン定義（`<symbol id="i-...">`）、CSP |
| `app.js` | アプリ本体（約1,500行、ES Module）。セクションは `/* ---------- name ---------- */` で区切られている（utils / crypto / model / markdown / render / checklist / link preview / edit dialog / composer / filters / theme / auto lock / Dropbox / settings / Google Keep import / incoming / tag menu / bulk tag picker / keyboard / paste・drop / Dropbox history / boot） |
| `style.css` | スタイル。色はすべて CSS 変数（`--bg` `--surface` `--accent` など） |
| `themes.js` | カラーテーマ定義（`THEME_KEYS` の順にライト `l`・ダーク `d` の値） |
| `sw.js` | Service Worker。キャッシュ名 `V` を変更のたびに上げる（現在 `atode-v30`） |
| `manifest.webmanifest` | PWA 設定、`share_target`（Android の共有メニュー） |
| `vendor/jszip.min.js` | Google Keep の Takeout ZIP 読み込み用 |
| `icon*.png` `icon.svg` `apple-touch-icon.png` | アイコン |
| `cards.png` `edit.png` | README 用スクリーンショット |
| `extension/` | Chrome拡張（Manifest V3）のソース |
| `.github/workflows/extension.yml` | Chrome拡張の zip を作りリリースに添付する唯一のワークフロー |
| `.nojekyll` | GitHub Pages 用 |

## 4. データと保存

### 端末内
`localStorage`。キーは `app.js` の `LS` 定数にまとまっている（`atode.items` `atode.meta` `atode.dbx`（Dropboxトークン）`atode.tagcolors` `atode.sort` `atode.og`（リンクプレビューのキャッシュ）`atode.autolock` `atode.lastsync` `atode.dirty` など）。キー名を変えると既存データが読めなくなるので変えない。

### クリップのデータ
`{ id, createdAt, updatedAt, pinned, archived, color?, trashed?, readAt?, kind, title, url, text, tags }`。`kind` は `link` / `word` / `note`。鍵付きは `{ ...共通, secret: true, enc: { iv, ct } }` で中身を暗号化して持つ。

### Dropbox（App folder: `/アプリ/Atode/`）
- ブラウザから直接 Dropbox API を呼ぶ（OAuth PKCE、`token_access_type=offline` でリフレッシュトークン保持）。App key は `DEFAULT_APP_KEY`（公開前提の値）
- `atode.json`: 全データ。同期はクリップ単位で `updatedAt` が新しい方を採用してマージし、`rev` 付きでアップロード（競合時は最大3回やり直し）
- `atode.md`: Claude 用の一覧（Markdown）。**鍵付きクリップは含めない**。リンクはページ名も載せる
- `atode-patch.json`: Claude などが置く一括変更（`addTags`: `{ id: [タグ] }`、`tagColors`）。同期時に一度だけ取り込んで削除
- `atode-inbox.txt`: iPhone のショートカットが1行1件で追記する受信箱。取り込んだら削除
- 同期タイミング: 変更の1.2秒後、60秒ごと（表示中のみ）、オンライン復帰時、アプリに戻ったとき

### 鍵付きクリップ（パスワード系メモ）
- 合言葉から PBKDF2（SHA-256、60万回）で鍵を作り、AES-GCM で端末内で暗号化してから保存する。合言葉はどこにも保存しない
- パスワードらしい内容（`SENSITIVE` 正規表現）や「パスワード」タグのメモは自動で鍵付きにする
- 鍵付きは `atode.md`・リンクプレビュー（microlink）・Claude用の一覧の対象外
- 自動ロック: 1分 / 5分 / 15分 / 1時間 / しない（アプリを離れていた時間で判定）

### 外部サービス
- Dropbox API（`api.dropboxapi.com` / `content.dropboxapi.com`）
- microlink.io: リンクのタイトル・画像の取得（端末内キャッシュ）
- Google Fonts
- 外部通信先を増やすときは `index.html` の CSP を更新すること

## 5. 追加の方法

- 入力欄（Enter で保存、Shift+Enter で改行。日本語変換確定の Enter は無視）
- 右下のフローティングボタン（新規）
- Android: APK 版（`android/`、TWA）をインストールすると共有メニューに Atode が出る。PWA も `share_target` を持つが、Chrome が WebAPK でなくショートカットとして追加すると表示されない
- PC: Chrome拡張 / ブックマークレット（設定画面に表示）
- iPhone・iPad: PWA は共有先になれない（WebKit 未対応）。ショートカットで `atode-inbox.txt` に追記するか、`https://atode.pikoponpoko.workers.dev/?url=<共有されたURL>` を Safari で開く（Safari 側で一度 Dropbox 接続が必要）
- 画面へのドロップ、入力欄の外での貼り付け（Ctrl+V）
- Google Keep の Takeout ZIP 読み込み（パスワードらしきメモは自動で鍵付き）

## 6. Chrome拡張（`extension/`）

- アイコンクリック / `Alt+Shift+S` / 右クリック（ページ・選択テキスト・リンク・画像のURL）で、本番URLを `?src=ext&url=...&title=...&text=...` 付きの小窓で開いて保存する
- アプリは保存・同期が終わると URL を `#saved` にし、拡張がそれを見て小窓を閉じバッジ ✓ を出す
- 保存できないページ（新しいタブなど）ではアイコンクリックで Atode を普通のタブで開く。アイコンの右クリックに「Atodeを開く」
- 保存先は `background.js` の `APP` 定数と `manifest.json` の `host_permissions`（本番URL）
- リリース: `extension/` を変えて `main` にマージすると、Actions が `atode-extension.zip` を作りリリース `extension-v<version>` に添付する。更新時は `extension/manifest.json` の `version` を上げる（同じなら既存リリースの zip を差し替え）。現在 v1.1.0
- インストール: zip を展開 → `chrome://extensions` → デベロッパーモード →「パッケージ化されていない拡張機能を読み込む」

## 7. 実装済みの機能（git log・PR から確認）

| PR | 内容 |
|---|---|
| #1〜#3 | クリップ用 PWA 初版、Atode に改名、Chrome拡張を追加 |
| #2 #5 | GitHub Actions のデプロイをやめブランチから直接公開、公開パスを `/Atode/` に |
| #4 #6 | 拡張: 保存用小窓を前面に、新しいタブでは Atode を開く、右クリックに「Atodeを開く」 |
| #7 | 一覧をカード並び（Keep風）に、カードにアーカイブ・削除ボタン（元に戻せる） |
| #8 | 広い画面でサイドバー表示、カードの複数選択と一括操作（ピン・既読・タグ・色・コピー・アーカイブ・削除） |
| #9 | 作成日順の並べ替え、チェックボックス操作、リンクプレビュー、右クリックで色変更、空カードの自動削除 |
| #10 | フォント（11種）と文字サイズ（4段階）の選択、Ctrl+A で全選択 |
| #11 | タグ一覧にアーカイブ分も表示、パスワードタグのメモに自動で鍵 |
| #12 | 日本語組版の調整、コピー時に行頭の「・」やチェック記号を外す |
| #13 #18 | タグごとの色分け（どのテーマでも緑・青・紫・赤を保つ） |
| #14 #17 | 尺取名人のカラーテーマ（32種＋デフォルト）とテーマ選択サムネイル、色相を散らしてカードをパレット色で塗る。ライト/ダーク/自動 |
| #15 | F1 で設定を開く |
| #16 #19 | スマホのホーム画面アプリ化と共有先対応、iPhone 用受信箱、manifest 警告の解消 |
| #20 | 拡張の保存先を Cloudflare の新URLに変更 |
| #21 #22 #24 #26 | チェックリストの一覧表示・編集画面の改善、チェック済みを下へ移動（既存リストも）、全件表示、スクロールが先頭に戻る問題の修正 |
| #23 | 選択時のカード崩れ、スマホの選択マーク位置の修正 |
| #25 | Chrome拡張の zip 自動ビルド |
| #27 | メモ本文中の URL をリンク化（編集画面では本文下にリンクを並べる） |
| #28 | ゴミ箱（30日で完全削除）、重複URLの検出（既存カードを先頭へ）、リスト表示、キーボード操作、タグの改名・統合・削除、ドロップ・貼り付けで保存、未読/既読（「開いたリンクをアーカイブ」設定あり）、並び順に更新順、Dropbox の履歴から復元、リンクのページ名を検索・`atode.md` に含める |
| #29 | ピン留めのたたみ表示（#35 で廃止） |
| #30 #33 | 入力欄・編集画面の Enter で保存 |
| #31 | オフライン対応（SW: 本体はネットワーク優先＋3秒でキャッシュ、フォントはキャッシュ優先、サムネイル300件）。オフライン中の変更は端末に残し復帰時に同期。同期アイコンで状態表示 |
| #32 | 右下に新規追加のフローティングボタン |
| #34 | 新規メモは複数行なら1行目をタイトル、1行だけなら本文（URL入りやチェックリストは従来どおり） |
| #35 | ピン留めメモを中身ごと通常カードで先頭に表示し、他のメモを同じグリッドに詰める（見出し廃止） |
| #36 | 選択した複数メモにタグを一括で付け外し・新規作成 |
| #37 | 編集画面: 閉じても（外側クリック・×・Esc・戻る）保存、本文の Enter は改行で Ctrl/Cmd+Enter で保存（タイトル・URL・タグ欄は Enter で保存）、箇条書きボタンと自動継続、チェックリスト項目の上下キー移動・Delete で結合、スクロール飛びの修正 |

### キーボード操作（PC）
`/` 検索、`N` 入力欄、矢印キーまたは `H` `J` `K` `L` でカード移動、`Enter` 編集、`O` リンクを開く、`P` ピン留め、`E` アーカイブ、`U` 既読/未読、`X` 選択、`T` タグ（選択時）、`Delete` 削除、`F1` 設定、`Ctrl+A` 全選択。

### その他
- 表示中のクリップを Markdown でコピー
- タグの右クリック（スマホは長押し）で色・名前変更（既存名にすると統合）・削除
- 設定の「Dropboxの履歴から復元」で `atode.json` の過去版に戻せる（その時点になかったクリップはゴミ箱へ）

## 8. 未完了・既知の課題

- 2026-12-17 時点で未マージの PR、未完了の依頼はない（過去のスレッドはすべて完了済み）
- Cloudflare のブランチビルドが失敗する（本番は成功）。直すならダッシュボードのビルド設定を確認する
- 本番URLへの反映確認は、これまでの開発環境から本番に接続できず未確認のことがあった。Antigravity から確認できるなら反映後に本番を開いて確かめる
- お試し版（raw.githack）では Dropbox 同期を試せない
- リポジトリには `claude/...` の作業ブランチが多数残っている（すべてマージ済み）。削除してよいかはユーザーに確認する
- 自動テストはない。動作確認は Playwright（Chromium）でPC幅・スマホ幅を表示して行ってきた
- デスクトップ版（Windows/Mac）は未着手。作る場合は、新バージョンのインストール時に旧版を自動アンインストールし、ダウンロード版にだけ「アップデートを確認」（最新版へのリンク）を入れる方針

## 9. 運用ルール

- 更新のたびに、ブラウザで試せるお試し版リンクを出す
- ユーザーの「OK」「y」はマージ・本番反映してよいという意味。細かい文言・デザイン調整はプレビュー確認を求めてから反映する
- アプリ名・リポジトリ名は大文字始まりの「Atode」
- ユーザーの許可なくメール・メッセージ・DM・GitHub コメントを送らない
- 回答は日本語

## 10. UIテーマ方針

- Google Keep 風のカード。カードはパレットの色そのままで塗る
- カラーテーマは色相をバランスよく散らした楽しい配色。尺取名人（ユーザーの別アプリ）のテーマを共通で使っている
- パレット外の色、くすんだ薄いベージュ、無断のドロップシャドウ・ぼかしは使わない
- アイコン中心でテキストは最小限、ツールバーは1行、密度高く

UI・文言の細かいルールは AGENTS.md の「UI・デザインのルール」にまとめた。

## 11. 関連リポジトリ

- `pikoponpoko/tehon`: Vite 製のメディアビューア（一時停止・お気に入り・ゴミ箱・前後ボタン、タグ、"No status" 表示のある画面）。Cloudflare Workers で公開。Vite ビルドのため raw.githack のお試し版は使えない。過去にこのプロジェクトでビューアのボタン位置固定を扱ったが、Atode とは別アプリ。Atode には動画ビューアはない
