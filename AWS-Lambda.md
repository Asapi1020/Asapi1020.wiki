# 環境設定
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
* [AWS SAMを使ってみる（nodejs TypeScript版）](https://zenn.dev/toccasystems/articles/aws-sam-setup)


# トラブルシューティング
* sam local invoke でDockerが認識されない
  * Rancher Desktopがインストールされていて、起動されていることを確認
  * 再起動を試してみる
  * Preferencesから管理者アクセス権をONにする