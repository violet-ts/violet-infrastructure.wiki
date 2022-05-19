## 構成

- 管理側の Manager と個々の環境である Env があります。
- Manager は手動で作成します
- Env は Manager の子供にあたり、GitHub App を通して自動で作成できます
- Backend はすべて Terraform Cloud になります
- アプリケーション(violet)とインフラ(violet-infrastructure)は分離されています。それぞれの中身はモノレポを活用しています。
  - violet-infrastructureはvioletリポジトリに相当する存在をいくらでも自由に増やせます。つまり、任意のvioletリポジトリをコピーしたリポジトリに対して、同様にBotなどを稼働させることができます。これは開発用のデバッグなどで、完全に分離した環境を作成するのに利用すると便利です。

## 最初のデプロイ

[GitHub App の準備](./GitHub-App-の準備)、[環境変数ファイルの準備](./環境変数ファイルの準備)を行い、

- `violet-manager-${MANAGER_NAMESPACE}` という名前のワークスペースをローカル実行モードで Terraform Cloud に作成
  - ローカル実行モードにするには、作成後、Settings->General Settings->Execution Mode を Local に変更します
- `pnpm i`: もしまだであれば
- `git status`: ステージに上げていない変更があると成功しないので確認してください
- `pnpm --dir=./pkg/def-manager cdktf:deploy`: ビルド等必要なものはすべて自動で走るのでこれのみ実行します

とします。 API Gateway の webhook 用のエンドポイントが表示されるので、一時的に入れていた値を書き換えます。

## 他の人が管理していた環境を引き継ぐ

環境変数ファイルを持ってきます。引き継ぎ先がすでに deploy したことがあるなどの場合、引っ越し判定になってしまうので、`git clean -dx ./pkg/def-env/cdktf.out ./pkg/def-manager/cdktf.out` を利用して、 Terraform 関連の不必要なファイルを確認・削除してください。Terraform Cloud で管理しているので、各操作のあとに毎回削除したとしても問題ないです。気軽に消してください。むしろ、引っ越しが不用意に起こらないように気をつけてください。

## リンク集

- https://www.terraform.io/cdktf
- https://github.com/hashicorp/terraform-cdk
