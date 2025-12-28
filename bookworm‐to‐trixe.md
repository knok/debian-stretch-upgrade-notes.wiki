# memo

## link

- [Debian 13 (trixie) リリースノート — release-notes ドキュメント](https://www.debian.org/releases/trixie/release-notes/index.ja.html)
  - [4. Debian 12 (bookworm) からのアップグレード — release-notes ドキュメント](https://www.debian.org/releases/trixie/release-notes/upgrading.ja.html)

## 基本

- 重要ファイルバックアップ
  - /etc
  - /var/lib/dpkg
  - /var/lib/apt/extended_status
  - `dpkg --get-selections '*' `
- 非公式deb, backportがあれば外しておく
- apt line 更新
  - 新しい書式 `/etc/apt/sources.list.d/debian.sources`
```
Types: deb
URIs: https://deb.debian.org/debian
Suites: trixie trixie-updates
Components: main non-free-firmware
Signed-By: /usr/share/keyrings/debian-archive-keyring.gpg

Types: deb
URIs: https://security.debian.org/debian-security
Suites: trixie-security
Components: main non-free-firmware
Signed-By: /usr/share/keyrings/debian-archive-keyring.gpg

```
  - ファイル使用量を確認 `apt -o APT::Get::Trivial-Only=true full-upgrade`
  - 最小限更新 `apt upgrade --without-new-pkgs`
  - すべて更新 `apt full-upgrade`


### 個別メモ

- putia
  - 途中で apt full-upgrade が終了
```
 create mode 100644 xdg/autostart/polkit-mate-authentication-agent-1.desktop
 delete mode 100644 xdg/menus/kinfocenter.menu
 create mode 100644 xdg/menus/plasma-applications.menu
E: Sub-process /usr/bin/dpkg returned an error code (1)
```
  - apt-get -f upgrade で処理を再開
```
Autoinstall of module px4_drv/0.2.1 for kernel 6.12.57+deb13-amd64 (x86_64)
Building module(s)...(bad exit status: 2)
Failed command:
cd ./driver; make KVER=6.12.57+deb13-amd64 px4_drv.ko
```
  - pt3/px4 dkmsがこけていた -> /var/lib/dkms から削除して再度 -f upgrade

- mailman3
  - mailman3-web のマイグレーションでこけた
```
# cd /usr/share/mailman3-web
# python3 /usr/share/mailman3-web/manage.py makemigrations --merge
Merging django_mailman3
  Branch 0003_auto_20230813_0609
    - Alter field id on maildomain
    - Alter field id on profile
  Branch 0003_sessions
    - Raw Python operation

Merging will only work if the operations printed above do not conflict
with each other (working on different fields or models)
Should these migration branches be merged? [y/N] y

Created new merge migration /usr/lib/python3/dist-packages/django_mailman3/migrations/0004_merge_0003_auto_20230813_0609_0003_sessions.py

```
