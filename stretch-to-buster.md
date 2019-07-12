# Debian Busterへのアップグレードメモ

## 基本

https://www.debian.org/releases/stable/i386/release-notes/ch-upgrading.ja.html#backup

### バックアップをとる

* /etc
* /var/lib/dpkg
* /var/lib/apt/extended_status
* dpkg --get-selections "*"

### scriptの上で作業

scriptコマンドを起動して、端末上の入出力をまとめて記録

```
# script -t 2>~/upgrade-busterstep.time -a ~/upgrade-busterstep.script
```

### サードパーティrepoの一時的な無効化

/etc/apt/sources.list, /etc/apt/sources.list.d/*.list

### upgrade

apt update && apt upgrade

いくつかdebconfの質問が出るので答える

* daemon類の再起動

### full-upgrade

apt full-upgrade

# 問題

## Chromeがやたら重くなる

一部のextentionが原因ぽい。具体的にどのextentionかは判明していないが、整理したら動作した。
chromeが重すぎてどうにもならない場合はchromiumでログインして不要なものを消す。