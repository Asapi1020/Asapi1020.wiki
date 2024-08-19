## publish時の設定
* 公開するファイルの指定
  * package.jsonで"files": []を設定
  * .npmignoreで除外ファイルを設定
* Versionの更新
  ```sh
  npm version patch  # または minor, major
  ```

## コマンド
```sh
npm login # npmアカウントでログイン
```
```sh
npm config get userconfig # .npmrcの保存場所を確認
```
```sh
npm init --scope=@your-username # スコープ付きパッケージの初期化
```
```sh
npm pack # publishせずにローカルでpackageを確認できる
```
```sh
npm publish --access public # 無料アカウントではpublic必須
```

## トラブルシューティング
* peerDependenciesのWARNが出てきたらちゃんと解消しよう。あとでエラーになるよ
* ルートより親の階層のファイルはpublishできない