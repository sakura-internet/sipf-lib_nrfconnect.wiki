[さくらのモノプラットフォーム Client library for nRFConnect](https://github.com/sakura-internet/sipf-lib_nrfconnect) (以下、本ライブラリと記載)および サンプルプログラムをnRFConnect SDK v2.3.0対応に更新しました。

本ライブラリはNordic nRF9160上でnRFConnect SDKを使用したアプリケーションから[さくらのモノプラットフォーム](https://iot.sakura.ad.jp/platform/)を利用するためのクライアント機能を提供します。

今まで公開していた本ライブラリ及びサンプルプログラムが対応していたnRFConnect SDK v1.7.1と2023年3月現在の最新版v2.3.0では非互換が多く、そのままではビルドも通りませんでした。

v2.3.0対応と合わせて、本ライブラリのファイル送信/ファイル受信のサンプルプログラムも追加しました。

さくらのモノプラットフォーム対応のファームウェアを開発される際にご利用ください。

## ライブラリ

- [v230309](https://github.com/sakura-internet/sipf-lib_nrfconnect/releases/tag/v230309)

## サンプルプログラム

- オブジェクト送信プログラム [v230310](https://github.com/sakura-internet/sipf-lib_sample_app_tx_nrf9160/releases/tag/v230310)
- オブジェクト受信プログラム [v230310](https://github.com/sakura-internet/sipf-lib_sample_app_rx_nrf9160/releases/tag/v230310)
- ファイル送信プログラム [v230315](https://github.com/sakura-internet/sipf-lib_sample_app_fileupload_nrf9160/releases/tag/v230315)
- ファイル受信プログラム [v230315](https://github.com/sakura-internet/sipf-lib_sample_app_filedownload_nrf9160/releases/tag/v230315)
