# メモ

## リンク

* [公式リリースノート](https://www.debian.org/releases/bullseye/releasenotes)
  * [amd64](https://www.debian.org/releases/bullseye/amd64/release-notes/)
    * [アップグレード手順](https://www.debian.org/releases/bullseye/amd64/release-notes/ch-upgrading.ja.html)

## 目についた点

* postgresql-common
  * 古いサーバ、クライアントがインストールされているとその旨の警告がある
* mgag200 (drm)
  * 4.9.0 kernelでは動いていたが5.10.0で画面が表示されない問題に遭遇
  * カーネルパラメータに `nomodeset` を追加しvgaで動作させて回避
* drbd
  * 影響のあるノードすべてが立ち上がった状態でないと service drbd start がされない
  * buster, bullseyeでdrbdのメジャーバージョンは変わっていない
* apache, php
  * `a2enmod php7.4` として新しいモジュールを有効化する必要がある
* perl
  * 変数が定義されているかどうかの判断構文 `defined %var` 等が使えなくなった
    * ref: https://perldoc.jp/docs/perl/5.22.0/perl5220delta.pod#defined40-64array41-32and32defined40-37hash41-32are32now32fatal32errors
    * `if (defined %var)` -> `if (%var)` 等書き換える

## WSL環境

* まず point release 最新にする

* /etc
  * sudo tar cvf etc.tar.gz /etc
* /var/lib/dpkg
  * sudo tar cvf var-lib-dpkg.tar.gz /var/lib/dpkg
* /var/lib/apt/extended_states 
  * copy
  * sudo cp /var/lib/apt/extended_states .
* dpkg --get-selections '*' > dpkg-selections.txt

* apt-forktracer で非 buster なパッケージを調査、削除
* 3rd party apt line の不在を確認
* holdパッケージがないことを確認
* dpkg --audit

* apt line 変更
  * [セキュリティの配置変更](https://www.debian.org/releases/bullseye/amd64/release-notes/ch-information.ja.html#security-archive)に注意
  * `deb https://deb.debian.org/debian-security bullseye-security main contrib`
* scriptセッションを開始
  * `script -t 2>~/upgrade-bullseyestep.time -a ~/upgrade-bullseyestep.script`
* `apt update`
* 空き容量確認 `apt -o APT::Get::Trivial-Only=true full-upgrade`
* `apt autoremove`
* `apt upgrade --without-new-pkgs`
* `apt full-upgrade`
  * 特にエラーなし
* `apt autoremove`

## xps13 (開発機)

* まず point release 最新にする
* apt-forktracerで非公式debを削除
  * chrome, slack, docker, vs-code等
* 古い設定ファイルの削除
  * `sudo find /etc -name '*.dpkg-*' -o -name '*.ucf-*' -o -name '*.merge-error'`
```
/etc/bluetooth/proximity.conf.dpkg-remove
/etc/ca-certificates.conf.dpkg-old
```
* thrid party apt lineの除去
  * sudo vi /etc/apt/sources.list.d/*.list
  * コメントアウトする
* sudo dpkg --audit
* dpkg --get-selections "*" > ~/curr-pkgs.txt
* dpkg --get-selections | grep 'hold$' (空であることを確認)
* sudo vi /etc/apt/sources.list
```
deb http://deb.debian.org/debian/ bullseye main contrib non-free
deb-src http://deb.debian.org/debian/ bullseye main contrib non-free

deb http://security.debian.org/debian-security/ buster/updates main
```
* /etc
  * sudo tar cvf etc.tar.gz /etc
* /var/lib/dpkg
  * sudo tar cvf var-lib-dpkg.tar.gz /var/lib/dpkg
* /var/lib/apt/extended_states 
  * copy
* script開始
  * `script -t 2>~/upgrade-bullseyestep.time -a ~/upgrade-bullseyestep.script`
* 
* apt update
* `apt -o APT::Get::Trivial-Only=true full-upgrade`
  * 2GB程度必要だった
* `sudo apt upgrade --without-new-pkgs``
* 「UEFI secure bootがthrid party driverに影響を及ぼすことがある」という旨の警告が出る
  * `Your system has UEFI Secure Boot enabled`
  * `UEFI Secure Boot is not compatible with the use of third-party drivers.`
  * 一応 secure boot は有効なままにしておいた。問題が起きたら無効にする
* `sudo apt full-upgrade`
  * 上書きする conffile:
    * /etc/ipsec.secrets
* 完了、エラーは特になし

## goma (docker-ceあり)

* point release upgrade
* apt-forktracerを入れる
* 3rd party apt line remove
* apt line to bullseye
* security: deb https://deb.debian.org/debian-security bullseye-security main contrib
* apt upgrade
* apt full-upgrade
* apt autoremove
* 通常の手順でdocker-ceを入れる https://docs.docker.com/engine/install/debian/

## sb2 (docker-ce, nvidia)

### 削除すべきもの

* surfece specific kernel
* nvidia-driver 
* nvidia-kernel-dkms
* code
* google-chrome-stable

### conffile

* /etc/ipsec.secrets
* /etc/systemd/logind.conf0

### 入れ直し

* docker
  * https://docs.docker.com/engine/install/debian/
* nvidia, cuda
  * https://wiki.debian.org/NvidiaGraphicsDrivers
  * non-free経由で入る
*  cudnn
  * https://blog.d-and-j.net/deep-learning/2021/03/24/tensorflow-debian-11.html
  * https://developer.nvidia.com/rdp/cudnn-archive
* vscode
* chrome

# db backup

* postgresl
  * `sudo -u postgres pg_dumpall -f dump.sql -U postgres`
* mysql
  * `mysqldump -u debian-sys-maint -p --single-transaction --all-databases > mysql-backup.sql`
    * 認証情報は/etc/mysql/debian.cnfを参照

# docker-ce周り

* docker exportで大事なイメージをダンプ
* dpkg-repack で docker-ce, docker-ce-cli のパッケージ deb を残しておく
