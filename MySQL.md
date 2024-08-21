# 環境設定
```sh
# macOS
brew install mysql
mysql --version　# mysql  Ver 8.3.0 for macos14.2 on arm64 (Homebrew) :2024/08 時点
mysql -u root -p # 初期パスワードは空
```
```sql
ALTER USER 'root'@'localhost' IDENTIFIED BY '新しいパスワード'; # パスワードは変更しておこう
```


# トラブルシューティング
* **ローカルでMySQLサーバに接続できないとき**
  * ローカルマシンのアドレスを調べ、IPアドレスでMySQLに接続できるかチェック
    ```sh
    # macOS
    ipconfig getifaddr en0
    mysql -h <IP> -P 3306 -u <USER> -p <DATABASE>
    ```
  * my.cnfを探して編集
    ```ini
    [mysqld]
    bind-address = 0.0.0.0
    ```

* **mySqlクライアントが古くて認証できないとき**
  * アプリのmySqlクライアントが古く、接続先のmySQLサーバが新しいと認証エラーが発生する。
  * 方法1: mySqlクライアントを最新にする（一番簡単だが、アプリがでかいとそうもいかない場合がある）
  * 方法2: ユーザの認証方法を変更する
      1. ルートユーザでmySQLに入る
          ```sh
          mysql -u root -p
          ```
      2. 該当ユーザ、ホストに対して認証方法を変更する
          ```sql
          ALTER USER 'your-username'@'your-host' IDENTIFIED WITH mysql_native_password BY 'your-password';
          ```
      3. ユーザを確認する
          ```sql
          SELECT user, host, plugin FROM mysql.user WHERE user = 'your-username';
          ```

# 参考リンク
* [その mysql_secure_installation 本当に必要ですか？](https://qiita.com/hato_poppo/items/d3c2bb3aa97e09b123c3)