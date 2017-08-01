# Debian strechアップグレードに伴う個人的ノート

## Wanderlust + SSL

* gnutlsを標準で使うようになった
  * tls-program変数で制御する
  * 証明書のチェックを無視する場合は以下
```
(setq tls-program
 '("gnutls-cli --insecure --x509cafile %t -p %p %h"))
```

## iproute2

* メジャーバージョンが3から4に変わった
  * 受け付ける書式が微妙に変わった
  * 未解決

## apache2

* default-ssl.confを直接いじって証明書ファイルを設定していた
  * conffileのoverwriteではまる
  * 本来どう設定すべきか?

## firefox-esr/selenium

* 最新のseleniumはstretchのfirefox 52より新しい物を要求する
  * selenium==2.53.2を使うことで解決