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
