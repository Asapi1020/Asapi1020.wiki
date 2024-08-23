# 環境設定
## ローカル開発環境
* AWS CLI:　[AWS CLIの最新バージョンのインストールまたは更新](https://docs.aws.amazon.com/ja_jp/cli/latest/userguide/getting-started-install.html)
* SAM CLI と AWS Tool Kit のインストール: [AWS サーバーレスのローカル開発環境を整備する](https://aws.amazon.com/jp/builders-flash/202303/serverless-local-dev-environment/)
  * SAM CLIのインストール
    ```sh
    # macOS
    brew tap aws/tap
    brew install aws-sam-cli
    ```
  * AWS Took KitをVS Codeの拡張機能としてインストール

* AWSアカウントのログイン
  ```sh
  # SSOアカウントの場合
  aws configure sso
  SSO start URL [None]: https://x-xxxxxx.awsapps.com/start/#
  SSO Region [None]: ap-northeast-1
  ```
  * start URLやRegionはたとえば、AWS Access PortalのAccess Keysから参照できる。
  * 都度 `aws sso login` でログインする


## Typescript向けにプロジェクトを初期設定 (optional)
```sh
sam init --runtime nodejs20.x
# 回答例
1 - AWS Quick Start Templates
1 - Hello World Example
2 - Hello World Example TypeScript
# ここで聞かれるオプションはすべてNでよい
```
* 参考：[AWS SAMを使ってみる（nodejs TypeScript版）](https://zenn.dev/toccasystems/articles/aws-sam-setup)

# 開発
## ローカル
* SAMのコマンド
  ```sh
  sam build
  sam local invoke
  sam local start-api
  ```

# トラブルシューティング
* `sam local invoke` でDockerが認識されない
  * Rancher Desktopがインストールされていて、起動されていることを確認
  * 再起動を試してみる
  * Preferencesから管理者アクセス権をONにする
* `sam build`ができない
  * samはlambdaのプロジェクトのルート（template.yamlがある階層）で実行するが、pnpmはアプリのルートで実行する。これを誤って操作すると色々なバグと出会える。

# 参考リンク
* [環境変数の読み込み方](https://qiita.com/KWS_0901/items/99e4462ce4a4fad15eb2)