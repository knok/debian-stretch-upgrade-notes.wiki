# Debian strechアップグレードに伴う個人的ノート

## Wanderlust + SSL

* gnutlsを標準で使うようになった
  * tls-program変数で制御する
  * 証明書のチェックを無視する場合は以下
```
(setq tls-program
 '("gnutls-cli --insecure --x509cafile %t -p %p %h"))
```

### smtp + starttls

* 送信にはstarttls.elを使うため上記設定は反映されない
  * starttls-extra-argumentsにオプションを追加する
```
(setq starttls-extra-arguments '("--insecure"))
```

## iproute2

* メジャーバージョンが3から4に変わった
  * 受け付ける書式が微妙に変わった
  * 検証中 - 目星はついた

## apache2

* default-ssl.confを直接いじって証明書ファイルを設定していた
  * conffileのoverwriteではまる
  * 本来どう設定すべきか?
    * README.Debian, wikiにも特に言及がない
    * conffileの競合解決時に手動で調整するしかなさそう

## firefox-esr/selenium (python)

* 最新のseleniumはstretchのfirefox 52より新しい物を要求する
  * selenium==2.53.2を使うことで解決

## mysql/mariadb

* 事前にバックアップすべき
  * 事後だったのでjessie lxcコンテナを作って対処
    * /var/lib/mysqlをコピー
    * /var/lib/mysql/debian-*.flagを削除
    * mysql-serverをインストール
    * mysqldump -u debian-sys-maint -p --single-transaction --all-databases > mysql-backup.sql
      * 認証情報は/etc/mysql/debian.cnfを参照
 * postinstに失敗する
   * postinstのmigrationを使わないようにする
     * /var/lib/mysqlをリネーム
     * /etc/mysql/debian.cnfをリネーム
     * ref: https://askubuntu.com/questions/760724/16-04-upgrade-broke-mysql-server
   * mariadb-server-10.1をインストール
 * データベースのリストア
   * mysql -u root < mysql-backup.sql
   * 一部ユーザはhostが%だったのでuser@localhostを作成、同じパスワードの設定
 * ref: https://mariadb.com/kb/en/mariadb/moving-from-mysql-to-mariadb-in-debian-9/
 * /etc/mysql/debian.cnfのユーザー、パスワードを再登録
   * daily logrotateに失敗していた

## git/lessの挙動

 * 環境変数LESSが設定してある時に、カラー出力を解釈するオプションをgitがつけなくなった
   * 普段はLESS=-iしている(検索をcase insensitiveにする)
 * git config --global core.pager "less -q -R -i" として.gitconfigに設定することで解決

## tinyproxy

 * /etc/tinyproxy/tinyproxy.confの修正をしないと起動できない
   * User, Groupをtinyproxyにする
```
User tinyproxy
Group tinyproxy
```
   * 以前はnobodyだったためpidファイルやログが書き込めなくなる

## GnuPG (2.0 -> 2.1) on tty

* 以下のエラーが出る - 半解決 / 出たり出なかったりする。わからない
```
gpg: signing failed: Inappropriate ioctl for device
gpg: [stdin]: sign+encrypt failed: Inappropriate ioctl for device

```
   * debsign等のコマンド経由だと問題なく
   * export GPG_TTY=$(tty) することでその仮想端末では動く
     * screen経由で特定のウィンドウにpinenty-ttyを固定する方法が不明
* gpg-agentでssh-addしたRSA鍵を使ってくれない
   * ssh-agentの利用で一時対処

## php (5.x -> 7.0)

* まずa2enmod php7.0を実行して有効化
* 必要なモジュールがあればphpenmod mysqli等として有効化
* 既存のコードを7.0向けに修正する必要があるかもしれない
* composerを使ってるならアップデート実施
* dboのmysqlはなくなったのでmysqliを代わりに使う

# bind9

* なぜかrootで動くようになった
* /etc/default/bind9のOPTIONS="-u bind"を書いて解決