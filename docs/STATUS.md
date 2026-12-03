# 現在の状況（作業のたびに更新する）

最終更新：2026-11-22（リジェを3プランに。紹介リンクの受け取りを追加）

## 案件ごとの状況

### 株式会社RE.sense — 本番公開済み
- 本番URL：https://resense-inc.com （www付きも可）
- ファイル：`sites/re-sense/`（トップ＋サービス紹介2ページ＋規約4ページ、問い合わせはLINEとメール）
  - トップ `index.html`／リジェコミュニティ `reje/`／DFS Collective `dfs/`／cero `cero/`（通信アプリ・代理店募集）／ホームページ制作 `web/`（初期55,000円・月額5,500円）／規約 `legal/`（特商法・利用規約・プライバシー・紹介制度規約）
  - 会社情報・決済リンクは `site.js` の `SITE` にまとめている（全ページ共通）
- 公開：Cloudflare Workers の `resense` プロジェクト（ルート `/sites/re-sense`）
- ドメイン：resense-inc.com（Cloudflare Registrar、RE.sense会社名義、自動更新オン）
- Google Search Console：登録済み（DNSのTXTレコードは消さない）、サイトマップ送信済み
- 公式LINE：https://lin.ee/yh5nDKW （`script.js` の `SITE.lineUrl`）
- 残っていること
  - [ ] PC用のLINE友だち追加QR画像（`sites/re-sense/images/line-qr.png`）。LINE公式アカウントの管理画面からダウンロードしたものを受け取ったら置くだけで、PCではQRが出るようになる
  - [ ] サービスの説明文は制作時の仮の文章のまま（先方の確認待ち）
  - [ ] Googleアナリティクスは未設定（`SITE.gaId` に測定IDを入れれば動く）
  - [x] 決済完了のお礼メール（2026-12-03）：Discord bot（IT2097/discord-bot の `welcome_mail.py`）が Stripe の checkout.session.completed を受けて Resend で送信。差出人 info@resense-inc.com、名前はリジェ／DFSで分ける。リジェはDiscord招待URL（Railway `REJE_DISCORD_INVITE_URL`）、DFSは会員専用公式LINE（`DFS_MAIL_URL`、標準 https://lin.ee/YRXZIfp）を案内。Resend は会社のGmailで登録、resense-inc.com を Cloudflare の自動設定で認証済み
  - [x] Stripe 設定済み（2026-11-21）：リジェは Stripe の料金表（`reje/index.html` の `<stripe-pricing-table>`、同意チェックで表示）、DFS は Payment Link（`site.js` の `SITE.stripe.dfs`）。カスタマーポータル（解約・カード変更）のURLは未設定 → `SITE.stripePortal`
  - [x] リジェを3プランに（2026-11-22）：スタンダード 2,200円／アフィリエイト 3,300円（紹介特典あり）／プレミアム 4,400円（すべて）。紹介特典は 500／750／1,000円、受け取れるのはアフィリエイト・プレミアムプランの会員。紹介制度規約は先方の改定版（2026-11-22）に、支払い方法（会費から差し引き、超えた分は月1回振込）を足したもの。特商法・利用規約のプラン名も更新
  - [x] 紹介リンク（`reje/?ref=コード`）：`lp.js` の `applyReferral` がコードを30日間覚え、Stripe の料金表に `client-reference-id` として渡す。記録と特典の付与は Discord bot（IT2097/discord-bot の `referral.py`）
  - [x] Stripe の料金表（`prctbl_1Ue8IHGwyubYBni6eCxgS70q`）に3,300円のプランを追加済み（2026-11-22）
  - [x] cero のリンク：App Store・Google Play・申し込み（`https://cero-llc.com/signup?dealer=A1`）を設定済み。代理店ページのURL（`SITE.cero.agentUrl`）は未設定（空なら公式LINEへ）
  - [x] メール info@resense-inc.com（受信テスト済み。最初は迷惑メールに入ったので、Gmailで「迷惑メールではない」とフィルタを設定）：Cloudflare の Email Routing で会社のGmail（遠藤さん管理）へ転送する設定済み（2026-11-20）。受信のみ。info@ から返信したくなったら Gmail の「他のアドレスからメールを送信」か Google Workspace
  - [ ] 特商法の表記：代表者名・住所・電話は「請求があれば開示」の表記。Stripe の審査で求められたら `SITE.representative`／`address`／`tel` に入れる
  - [ ] DFS START（無料公式LINE）のURL待ち → `SITE.dfsLineUrl`。空の間はボタンを出さない
  - [ ] 画像は先方の画像から切り出したもの（少し粗い）。元のキャラクター画像・ロゴ・写真のデータがもらえたら差し替える

### SHISHA cafe CAT — テスト用の案件（5パターンのデモ作成済み）
- 比較ページ（今の確認用URL）：https://t4bxdoge.github.io/hp-hearing-form/sites/shisha-cafe-cat/patterns/
- ファイル：`sites/shisha-cafe-cat/patterns/1〜5/`（各4ページ：トップ・メニュー・料金表・採用情報）
- 生成プログラム：`tools/shisha-cafe-cat/`（文章や構成をまとめて直すときはこれを直して作り直す）
- 残っていること
  - [ ] **デモ共有用URLの設定（作業途中）**：Cloudflare（会社アカウント）で workers.dev のサブドメインを中立的な名前に変更 → `demo` プロジェクト（ルート `/sites`）を登録。ユーザーからURL（`https://demo.〇〇〇.workers.dev`）をもらったら、`tools/shisha-cafe-cat/content.py` の `BASE` と CLAUDE.md のデモURLを書き換えて作り直す
  - [ ] 猫カフェは動物取扱業の登録と、サイトへの登録番号などの表示が必要な可能性がある。先方・保健所への確認待ち（フッターに仮の表示欄あり）

## ヒアリングフォーム
- 稼働中（GASのウェブアプリ。画面はGitHubの `index.html` を毎回読み込む）
- 回答はスプレッドシート「回答」シートに1社1行。A列に Claude に貼る用の文章、写真・ロゴは Googleドライブ「HPヒアリング添付」
- `gas/Code.gs` の最新版は「行の高さを固定」版。ユーザーがApps Scriptに貼り直したかは未確認（スプシのメニュー「ヒアリング」に「行の高さをそろえる」があれば貼り直し済み）

## 保留中のアイデア（ユーザーが「今はいい」と判断したもの）
- お客さんが自分で更新したい場合の「HTML＋スプレッドシートで更新」の仕組み（ヒアリングで「自分で更新したい内容」を聞くところまでは実装済み）
- 公開版サイトのお問い合わせフォームをGASでお店ごとのスプシに送る仕組み（`SITE.formEndpoint` を入れれば送信する作りまでは実装済み）
- `gas/Code.gs` の反映とデプロイの自動化（GitHub Actions＋clasp）：設定が重いので保留。今は手動で貼り直し
