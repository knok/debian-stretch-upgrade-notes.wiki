# メモ

## リンク

* [公式リリースノート](https://www.debian.org/releases/bullseye/releasenotes)
  * [amd64](https://www.debian.org/releases/bullseye/amd64/release-notes/)
    * [アップグレード手順](https://www.debian.org/releases/bullseye/amd64/release-notes/ch-upgrading.ja.html)

## WSL環境

* まず point release 最新にする

* /etc
  * sudo tar cvf etc.tar.gz /etc
* /var/lib/dpkg
  * sudo tar cvf var-lib-dpkg.tar.gz /var/lib/dpkg
* /var/lib/apt/extended_states 
  * copy
* dpkg --get-selections '*' > dpkg-selections.txt

* apt-forktracer で非 buster なパッケージを調査、削除
* 3rd party apt line の不在を確認
* holdパッケージがないことを確認
* dpkg --audit

* apt line 変更
  * [セキュリティの配置変更](https://www.debian.org/releases/bullseye/amd64/release-notes/ch-information.ja.html#security-archive)に注意

* scriptセッションを開始
  * `script -t 2>~/upgrade-bullseyestep.time -a ~/upgrade-bullseyestep.script`
* `apt update`
* 空き容量確認 `apt -o APT::Get::Trivial-Only=true full-upgrade`
* `apt autoremove`
* `apt upgrade --without-new-pkgs`
* `apt full-upgrade`
  * 特にエラーなし
* `apt autoremove`
