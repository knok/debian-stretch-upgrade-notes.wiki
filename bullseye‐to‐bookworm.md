# メモ

## リンク

* [リリースノート](https://www.debian.org/releases/bookworm/releasenotes)
  * [amd64](https://www.debian.org/releases/bookworm/amd64/release-notes/)
  * [アップグレード手順](https://www.debian.org/releases/bookworm/amd64/release-notes/ch-upgrading.ja.html)

### 基本

* 重要ファイルバックアップ
  * /etc
  * /var/lib/dpkg
  * /var/lib/apt/extended_status
  * dpkg --get-selections &*
* 非公式deb, backportがあれば外しておく
* apt lineの更新
  * 今回で `non-free-firmware` セクションが追加されたことに注意
    * 入れ忘れると最悪動かないハードウェアが出る
* アップグレード作業
  * script コマンドで作業記録をとること推奨
  * `apt update`
    * ディスク容量の余裕があることを確認
  * `apt upgrade --without-new-pkgs`
    * 最小限のアップグレード
  * `apt full-upgrade`
    * 完全なアップグレード

## トラブルメモ

* /bin に/usr/bin と同じ名前のファイルがあると usrmergeでこける
* ca-certitication-java周りで依存関係でこけた
  * 一度removeして入れなおした

### mailman3/mailman3-web

現象としては以下と同じ
https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1041496

警告メールが１分おきにくる
<detials>

```
/usr/lib/python3/dist-packages/django_q/conf.py:139: UserWarning: Retry and timeout are misconfigured. Set retry larger\ than timeout,
        failure to do so will cause the tasks to be retriggered before completion.
        See https://django-q.readthedocs.io/en/latest/configure.html#retry for details.
  warn(
System check identified some issues:

WARNINGS:
django_mailman3.MailDomain: (models.W042) Auto-created primary key used when not defining a primary key type, by defaul\t 'django.db.models.AutoField'.
        HINT: Configure the DEFAULT_AUTO_FIELD setting or the DjangoMailman3Config.default_auto_field attribute to poin\t to a subclass of AutoField, e.g. 'django.db.models.BigAutoField'.
```
</details>

#### 対応

* /etc/mailman3/mailman-web.pyに以下を追加
```
DEFAULT_AUTO_FIELD = 'django.db.models.BigAutoField'
Q_CLUSTER = {
    'timeout': 600,
    'retry': 900,
    'save_limit': 100,
    'orm': 'default',
    'poll': 5,
}
```
* migraion実行
  * `sudo -u www-data /usr/share/mailman3-web/manage.py makemigrations`
  * `sudo -u www-data /usr/share/mailman3-web/manage.py migrate`
* サービス再起動
  * sudo service mailman3 restart
  * sudo service mailman3-web restart

#### mailman3-web

現象は https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1000810 と同じ。

```
apt remove mailman3-web
apt autoremove
apt install mailman3-full
```

で直った(DBや設定は消さない)

### wordpress

何かしらトラブルがあったらまずはプラグインを疑う

### aufs

もうちゃんとビルドできないので aufs-dkms はremoveすべき

### emacs (28.2)

* Wanderlustを使っていていて時々 `error in process ...` 等が出て動作しなくなる (Ctrl-G で止めると全体が死ぬ)
  * [同種の報告がMewでもある](https://groups.google.com/g/mew-ja/c/oN924UHMJd4)
* 対応方法は native compile を wl で無効にする
  * 設定ファイルに `(setq native-comp-deferred-compilation nil)` を追加
  * すでにコンパイル済みの ~/.emacs.d/eln-cache/28.2-*/wl-*.eln を削除