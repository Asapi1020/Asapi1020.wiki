## 設定
久々に別環境セットアップすると忘れがち
```sh
git config --global user.name "asapi1020"
git config --global user.email "asapi1020@asapi.com"
```

## 時々使うコマンドたち
### 先にローカルでリポジトリを作った時
```sh
git remote add origin <URL>
git pull --allow-unrelated-histories
git branch --set-upstream-to=origin/main <local-branch>
git push origin <remote-branch>
```

### リセットしたい系
```sh
git reset --hard <commit-hash> # hashなしならばHEAD
git reset --soft <commit-hash> # staged状態でコミットをリセット
```
*Tips*: 操作に不安があるときは、一回操作テスト用ブランチを切って試してみよう

### 修正したい系
```sh
git commit --ammend -m "new msg" # HEADのコミットメッセージを修正
git branch -m <old-name> <new-name> # 特定のブランチを改名
```

### merge
featureをdevにマージする場合
```sh
git switch dev
git merge feature
```

### rebase
mergeとの違いはコミットが残らないこと、履歴を改変すること。整理に良いが慎重に。
featureブランチをdevブランチでリベース。featureのコミットはdevのコミットの後ろにくる。
```sh
git switch feature
git rebase dev
```

### stash
stashを一個に限定しておけばシンプルで管理しやすい
```sh
git stash
git stash pop
```
注意： stashはデフォルトで新規ファイルを保存しない。