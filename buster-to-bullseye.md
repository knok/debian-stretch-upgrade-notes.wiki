# メモ

## リンク

* [公式リリースノート](https://www.debian.org/releases/bullseye/releasenotes)
  * [amd64](https://www.debian.org/releases/bullseye/amd64/release-notes/)
    * [アップグレード手順](https://www.debian.org/releases/bullseye/amd64/release-notes/ch-upgrading.ja.html)

## WSL環境

* /etc
  * sudo tar cvf etc.tar.gz /etc
* /var/lib/dpkg
  * sudo tar cvf var-lib-dpkg.tar.gz /var/lib/dpkg
* /var/lib/apt/extended_states 
  * copy
* dpkg --get-selections '*' > dpkg-selections.txt
