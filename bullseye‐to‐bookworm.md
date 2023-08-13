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

減少としては以下と同じ
https://groups.google.com/g/linux.debian.bugs.dist/c/uG0E9zI52ys?pli=1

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
