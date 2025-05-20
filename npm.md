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
# 生成したファイルを直接npm installすることもできる
```
```sh
npm publish --access public # 無料アカウントではpublic必須
```
```sh
npm link --local # 現在のディレクトリ下でビルドしたpackageを利用可能にする
npm link # グローバルにビルド済みpackageを利用可能にする
# パスを参照するので再ビルドすると即座に反映される
```

## トラブルシューティング
* peerDependenciesのWARNが出てきたらちゃんと解消しよう。あとでエラーになるよ
* ルートより親の階層のファイルはpublishできない