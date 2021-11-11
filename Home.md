## 構成

- 管理側の Manager と個々の環境である Env があります。
- Manager は手動で作成します
- Env は Manager の子供にあたり、GitHub App を通して自動で作成できます
- Backend はすべて Terraform Cloud になります

## 最初のデプロイ

[GitHub App の準備](./GitHub-App-の準備)、[環境変数ファイルの準備](./環境変数ファイルの準備)を行い、

- `pnpm i`: もしまだであれば
- `pnpm --dir=./pkg/def-manager cdktf:deploy`

とします。 API Gateway の webhook 用のエンドポイントが表示されるので、一時的に入れていた値を書き換えます。