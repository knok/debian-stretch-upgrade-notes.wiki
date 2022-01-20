# Debian Busterへのアップグレードメモ

## 基本

https://www.debian.org/releases/buster/amd64/release-notes/index.ja.html

### バックアップをとる

* /etc
* /var/lib/dpkg
* /var/lib/apt/extended_status
* dpkg --get-selections "*"

### scriptの上で作業

scriptコマンドを起動して、端末上の入出力をまとめて記録

```
# script -t 2&>~/upgrade-busterstep.time -a ~/upgrade-busterstep.script
```

### データベースのバックアップ

* mysql: see /etc/mysql/debian.cnf
  * `mysqldump  -u debian-sys-maint -p -x --all-databases > mysql-dump.sql`
* postgresql
  * pg_dumpall > pgsql-dump.sql

### サードパーティrepoの一時的な無効化

/etc/apt/sources.list, /etc/apt/sources.list.d/*.list

### upgrade


apt update && apt upgrade

いくつかdebconfの質問が出るので答える

* daemon類の再起動
* /etc 以下のファイルの差分提示とその処理
  * 'd' で差分を取り、必要なら 'z' でshellに降りて *.dpkg-new に自分で記述した設定を反映
  * 'y' で *.dpkg-new に置き換える
  * 'n' なら新しい設定ファイルは保持される。差分を見てそのまま設定ファイルが利用できそうな時はこちらを選ぶ

### full-upgrade

apt full-upgrade

# サードパーティrepoの動作

## Chrome
問題の方で記述。

```
source.list.d/google-chrome.list
deb [arch=amd64] http://dl.google.com/linux/chrome/deb/ stable main
```

## slack app
問題なさそう。でもdistributionがjessieなのが気になる。

```
source.list.d/slack.list
deb https://packagecloud.io/slacktechnologies/slack/debian/ jessie main
```

## VS Code
問題なさそう。stretchの時とURLは同じ。

```
sources.list.d/vscode.list
deb [arch=amd64] http://packages.microsoft.com/repos/vscode stable main
```

# 注意が必要?

docker-ceはbuster公式版があり、third party repoからそちらにアップグレードが行われる。既存のコンテナにどういう影響が出るか(あるいは出ないか)を見守る必要あり。

# 問題

## Chromeがやたら重くなる

Nextcloudの拡張Passmanが原因。chromeが重すぎてどうにもならない場合はchromiumでログインして消すかdisable。重いときは反映にしばらく時間がかかるので気をつける。

## python3のバージョンは3.5 -> 3.7となる

### twoot.pyが動かない

patch: ~~~https://github.com/wtsnjp/twoot.py/issues/1~~~ mergeされた
* jsonのpositional argumentでencodingの位置が変わったため

### locale絡みでエラーが出ることがある

例: (munin)
```
perl: warning: Setting locale failed.
perl: warning: Please check that your locale settings:
        LANGUAGE = (unset),
        LC_ALL = (unset),
        LANG = "en_US.UTF-8"
```
locale-genを再実行して修正/dpkg-reconfigure localesでデフォルトロケールを設定

### qemu/libvirtの問題

* 一部ファイルがqemu-system-dataに分かれて、先にインストールが必要な場合がある
  * ref: https://gns3.com/community/discussion/debian-gns3-qemu-won-t-start-cou
  * 発生するエラー例:
```
libvirtd[xxxx]: internal error: qemu unexpectedly closed the monitor: Could not read keymap file: 'en-us'
libvirtd[xxxx]: internal error: Failed to autostart VM 'xxx-kvm': internal error: qemu unexpectedly closed the monitor: Could not read keymap file: 'ja'
```
    * keymapファイルがqemu-system-dataに移動してしまい、読み込みに失敗、結果libvirtdのrestartに失敗してアップグレードを阻害する

### easy-rsa

* メジャーバージョンが上がるので挙動が変わる点に注意

### appstremのエラー

```
The AppStream system cache was updated, but some errors were detected, which might lead to missing metadata. Refer to the verbose log for more information.
Reading package lists... Done
E: Problem executing scripts APT::Update::Post-Invoke-Success 'if /usr/bin/test -w /var/cache/app-info -a -e /usr/bin/appstreamcli; then appstreamcli refresh-cache > /dev/null; fi'
E: Sub-process returned an error code
```

* 対処: apt remove appstreamを実行して無効化しておく

### uim関連

* バグがあり、場合によって失敗する
  * 最新のproposed-updatesで治っているはず
  * 一番手っ取り早いのは、アップグレード前にuninstallしてあとから入れる
  * はまったら/var/lib/dpkg/info/*uim*.prerm 等を編集しエラーを無視して処理を続行させたり、--force-overwriteで移行前パッケージに含まれるファイルを無理やり上書きする等で回避

### wiliki/gdbm

* new upstreamでgdbmのバイナリ互換性がなくなった模様
  * schroot環境等でstretchにgauche, gauche-gdbmを入れる
  * [gosh dbm/dump, gosh dbm/restore で変換する](https://practical-scheme.net/gauche/man/gauche-refj/Fan-Yong-DBMintahuesu.html#DBM_30c7_30fc_30bf_30d9_30fc_30b9_306e_30c0_30f3_30d7_3068_30ea_30b9_30c8_30a2)

### dbus

ヘッドレス環境で sudo が妙に遅い問題が発生し、その原因は dbus との通信でタイムアウトに5秒ほどかかっていた。
dbusをとりあえず止めることで遅くならなくなった。

### fml

既にサポート対象外ではあるが、libperl4-corelibs-perlを入れることでlocaltime.plが使えるようになり、コントロールメッセージが扱えるようになる。
