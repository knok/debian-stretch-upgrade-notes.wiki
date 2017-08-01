# Debian strechアップグレードに伴う個人的ノート

## Wanderlust + SSL

* gnutlsを標準で使うようになった
  * tls-program変数で制御する
  * 証明書のチェックを無視する場合
```
(setq tls-program
 '("gnutls-cli --insecure --x509cafile %t -p %p %h"))
```
