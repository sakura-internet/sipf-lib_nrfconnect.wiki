# さくらのモノプラットフォーム Client library for nRFConnect

さくらのモノプラットフォーム Client library for nRFConnect(モノプラライブラリ)は、さくらのモノプラットフォームとの通信を行うNordic社のnRF9160向けのクライアントライブラリです。

nRF9160のSDKであるnRFConnect SDKと併せて使用します。

## サンプルプログラム

本ライブラリを使用したサンプルプログラムは以下の通りです。

- [オブジェクト送信](https://github.com/sakura-internet/sipf-lib_sample_app_tx_nrf9160)
- オブジェクト受信(作りたいね)

## リファレンス

```
+- include
|   +- sipf
|        +- cert
+- src
+- zephyr
```

本ライブラリには、さくらのモノプラットフォームの以下の機能に対応したクライアントが含まれています。

- [SIPF_AUTH: SIM(IPアドレス)認証クライアント](SIPF_AUTH)
- [SIPF_OBJECT: オブジェクト送受信クライアント](SIPF_OBJECT)
- [SIPF_FILE: ファイル送受信クライアント](SIPF_FILE)

また、各クライアントが共通で使用する以下の機能がふくまれます。

- [HTTPクライアント](sipf_client_http)