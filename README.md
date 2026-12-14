# ADD:ON Official Portal

ADD:ON公式サイト。v10 UIをベースに、ADYGTA2公開リポジトリの配信表示仕様を引き継いだ静的サイトです。

## ページ

- `index.html` — トップ、現在の配信、ZERO紹介、応募案内
- `projects.html` — 企画一覧
- `project-zero.html` — ZEROの紹介・遊び方・職業一覧・PV
- `project-adygta.html` — 過去企画ADYGTAの紹介・ADYGTA2のPV
- `streams.html` — YouTube/Twitch LIVE一覧・プラットフォーム別絞り込み・手動更新
- `adiyon.html` — 運営母体紹介
- `apply.html` — 常設応募の案内と応募フォーム

## 配信表示の仕組み（ADYGTA2との共通仕様）

旧リポジトリ `CAKEsuzuharu/ADYGTA2-Portal-Public` と同じ
`https://api.add-on.stream/streams` をブラウザから取得します。独立した監視バックエンドを**新規作成しません**。
既存の監視・認証・Cronスケジュールは変更せずに利用してください。

- `status: "LIVE"` のYouTube/Twitchのみ表示し、総視聴者数と配信件数を集計
- 表示は視聴者数の多い順。トップには最大8件を掲載し、PCでは5件ずつ、スマホでは2件ずつ見える横スクロールで表示
- 一覧はYouTube/Twitchフィルター、更新ボタン対応
- APIの `updatedAt` を最終更新時刻として表示
- `updatedAt` が30分以上前なら、誤ったLIVE表示を避けて更新停止と表示
- タブ表示中は90秒ごとに情報を再取得（バックエンドの5分更新とは別）
- 取得不能時はエラー表示。旧サイトのデモ配信カードや古い静的JSONは表示しません

**注意:** このリポジトリに配信監視のAPIキーやcronを複製しません。API側の監視対象が旧ADYGTA2のままだと、その配信が表示されます。ADD:ON参加者への監視対象変更は既存バックエンド側で行う必要があります。`api.add-on.stream` のCORS設定では `https://add-on.stream` を許可し、www でも公開する場合は `https://www.add-on.stream` も許可してください。現在のWorkerやCronの稼働状態はこのリポジトリだけでは検証できません。

## Cloudflare Pages への接続

詳しくは `CLOUDFLARE_SETUP.md` を参照してください。**旧ADYGTA2のPagesプロジェクトを先に削除しないこと**。既存の配信APIとルーティングが旧サイトに依存している可能性があります。

GitHubへ登録する際、ZIPの中身をリポジトリのルートに配置してください。Cloudflare Pagesのビルドコマンドは空欄、ビルド出力ディレクトリは `.` です。
