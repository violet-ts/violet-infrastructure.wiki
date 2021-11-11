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

## 他の人が管理していた環境を引き継ぐ

環境変数ファイルを持ってきます。引き継ぎ先がすでに deploy したことがあるなどの場合、引っ越し判定になってしまうので、`git clean -xd ./pkg` を利用して、 Terraform 関連の不必要なファイルを確認・削除してください。Terraform Cloud で管理しているので、各操作のあとに毎回削除したとしても問題ないです。気軽に消してください。むしろ、引っ越しが不用意に起こらないように気をつけてください。