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