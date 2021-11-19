## Workload Identity Federation をセットアップ

以下のドキュメントに従いセットアップしていきます。

https://cloud.google.com/iam/docs/configuring-workload-identity-federation#aws

- [APIs へのアクセスの有効化](https://console.cloud.google.com/flows/enableapi?apiid=iam.googleapis.com,cloudresourcemanager.googleapis.com,iamcredentials.googleapis.com,sts.googleapis.com&redirect=https://console.cloud.google.com)


## トラブルシュート

### Firebase: Error (auth/requests-from-referer-http://localhost:3000-are-blocked.).

https://console.cloud.google.com/apis/credentials から、 `localhost:3000/*` を「ウェブサイトの制限」の許可リストに追加してください。

### Firebase: This domain is not authorized for OAuth operations for your Firebase project. Edit the list of authorized domains from the Firebase console. (auth/unauthorized-domain).

https://console.cloud.google.com/customer-identity/settings の「セキュリティ」タブから、「承認済みドメイン」 に現在アクセスしているドメインを追加します。ただし、サブ、それ以下のサブサブドメインは含まれるようなので、 `www.foo.example.com`, `www.example.com` などをすべて許可したい場合は `example.com` の追加のみで十分です。
