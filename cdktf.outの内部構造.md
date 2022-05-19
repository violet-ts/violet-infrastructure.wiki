## cdktf.outの内部構造

```
 |- cdktf.out/
  |- stacks/
   |- violet-infra/
    |- .terraform/
     |+ modules/
     |+ providers/
     |  terraform.tfstate
    |  .terraform.lock.hcl
    |  cdk.tf.json
    |  errored.tfstate
    |  plan
  |  manifest.json
```

重要なのは `cdk.tf.json` で、これは `main.tf` などに相当します。TypeScriptで、cdktfを通じて静的に生成したterraformファイルだと考えてください。

つまり、 `violet-infra/` フォルダまで移動すれば `terraform` コマンドが通常通り使えることになります。たとえば、`plan` ファイルは実際に、デバッグのために `terraform plan` を利用して作成しました。他にも、 `apply` なども利用できます。

`cdktf` コマンドを通して本来は `apply` などをすると想定されていますが、cdktfはこの時は開発段階ということもあり、またcdktfのステータス表示は画面内の分しか表示されないなど不都合も多かったため、必要であれば、直接操作するということは覚えておきたいポイントです。

