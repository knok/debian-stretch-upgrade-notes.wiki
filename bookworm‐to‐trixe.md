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
mailman3-web (0+20240312-1) を設定しています ...
dbconfig-common: writing config to /etc/dbconfig-common/mailman3-web.conf
CommandError: Conflicting migrations detected; multiple leaf nodes in the migration graph: (0003_auto_20230813_0609, 0003_sessions in django_mailman3).
To fix them run 'python manage.py makemigrations --merge'
dpkg: パッケージ mailman3-web の処理中にエラーが発生しました (--configure):
 installed mailman3-web package post-installation script subprocess returned error exit status 1
dpkg: 依存関係の問題により mailman3-full の設定ができません:
 mailman3-full は以下に依存 (depends) します: mailman3-web ...しかし:
  パッケージ mailman3-web はまだ設定されていません。

dpkg: パッケージ mailman3-full の処理中にエラーが発生しました (--configure):
 依存関係の問題 - 設定を見送ります
処理中にエラーが発生しました:
 mailman3-web
 mailman3-full
E: Sub-process /usr/bin/dpkg returned an error code (1)
```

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
  - mailman の問題
    - https://www.mail-archive.com/debian-bugs-dist@lists.debian.org/msg2049821.html
    - robot detection のファイルが古くて警告が出る
```
> /usr/lib/python3/dist-packages/robot_detection.py:13: SyntaxWarning: invalid 
> escape sequence '\-'
>   'google\-sitemaps',
> /usr/lib/python3/dist-packages/robot_detection.py:27: SyntaxWarning: invalid 
> escape sequence '\/'
>   '^voyager\/',
> /usr/lib/python3/dist-packages/robot_detection.py:34: SyntaxWarning: invalid 
> escape sequence '\-'
>   'fast\-webcrawler',
> /usr/lib/python3/dist-packages/robot_detection.py:35: SyntaxWarning: invalid 
> escape sequence '\-'
>   'ia_archiver\-web\.archive\.org', # Must be before ia_archiver to avoid 
> confusion with alexa
```
    - メールと同様 "/etc/cron.d/mailman3-web" を維持って stderr 出力を /dev/null に出すよう修正

- sakura
  - ichinga2
    - 依存関係解消に失敗、apt --fix-broken install で解消
  - lxcfs
    - アップグレード時にエラー
```
dpkg: アーカイブ /var/cache/apt/archives/lxcfs_6.0.4-1+deb13u1_amd64.deb の処理 中にエラーが発生しました (--unpack):
 unable to stat './var/lib/lxcfs' (which was about to be installed): 通信端点が 
```
    - lxcfs が止まって /var/lib/lxcfs にアクセスできなくなったのが原因
    - umount -l /var/lib/lxcfs して再実行
