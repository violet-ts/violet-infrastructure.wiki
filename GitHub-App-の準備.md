一部、使うかもしれない、というだけのの権限も入っています

## 設定項目

- GitHub App name: なんでもよい
- Homepage URL: なんでもよい。Bot リポジトリの URL など。
- Webhook URL: デプロイするまではわからないので最初は適当に入れて後で変更
- Webhook secret: 必ず設定してください。ランダムに生成し、 `/pkg/bot/.env.deploy.local` に `WEBHOOKS_SECRET` として書いておきます


## 必要な権限

- Actions: read and write
- Checks: read and write
- Deployments: read and write
- Discussions: read and write
- Issues : read and write
- Pull requests: read and write
- Security events: read
- Dependabot alerts: read


## 購読が必要なWebhookイベント

- Issues
- Issue Comment
- Pull Request
- Workflow Job
- Workflow run


## Private Key の作成

GitHub App を作成後、Private Key を作成できます。 PEM 形式でダウンロードされるので、 `/pkg/bot/private-key.pem.local` として保存します。


## App ID をメモ

App 作成後、 App ID が表示されるので、 `/pkg/bot/.env.deploy.local` に `BOT_APP_ID` として記述します
