## 多くは使わないコマンドめも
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
npm publish --access public # 無料アカウントではpublic必須
```

## トラブルシューティング
* peerDependenciesのWARNが出てきたらちゃんと解消しよう。あとでエラーになるよ