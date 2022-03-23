# SIPF_FILE: ファイル送受信クライアント

SIPF_FILEプロトコルでファイルを送受信する機能を提供します。

## sipf/sipf_file.h
### マクロ
なし
### 型定義
#### `sipfFileDownload_cb_t` ダウンロードコールバック関数
`SipfFileDownload()`実行時に部分ダウンロード完了ごとに呼び出されるコールバック関数

```c
typedef int (*sipfFileDownload_cb_t)(uint8_t *buff, size_t len);
```

|  | 引数 | 説明 |
|---|---|---|
| [in]buff | 部分ダウンロードで取得したペイロードを格納したバッファ | |
| [in]len | バッファに格納されたペイロード長 | バイト単位 |

| 戻り値 | 説明 |
|---|---|
| 実行成否 | 成功: 0、失敗: 0未満(負)の任意の値 |

buffで参照できるペイロードに対してコールバック関数内で処理を行い、成功だった場合は0、失敗だった場合は負の任意の値をを返してください。  
コールバック関数呼び出し元で成否判定に使用します。

### 関数定義
#### `SipfFileRequestDownloadURL` ダウンロードURL取得
指定したファイルID(名前)に対応するワンタイムダウンロードURLを取得します。  
nRFConnect SDKのFOTA Downloadクライアントなど、`SipfFileDownload()`以外の任意のクライアントによるダウンロードに使用できます。

```c
int SipfFileRequestDownloadURL(const char *file_id, char *url, int sz_url);
```

|  | 引数 | 説明 |
|---|---|---|
| [in]file_id | ダウンロード対象のファイルID | NULL終端文字列で指定 |
| [out]url | URLを格納するバッファ |  |
| [in]sz_url | urlバッファのサイズ | Byte単位で指定 |

| 戻り値 | 説明 |
|---|---|

#### `SipfFileRequestUploadURL` アップロードURL取得
指定したファイルID(名前)に対応するワンタイムアップロードURLを取得します。  
`SipfFileUpload()`以外の任意のクライアントによるアップロードに使用できます。

```c
int SipfFileRequestUploadURL(const char *file_id, char *url, int sz_url);
```

|  | 引数 | 説明 |
|---|---|---|
| [in]file_id | アップロード対象のファイルID | NULL終端文字列で指定 |
| [out]url | URLを格納するバッファ |  |
| [in]sz_url | urlバッファのサイズ | Byte単位で指定 |

| 戻り値 | 説明 |
|---|---|


#### `SipfFileUploadComplete` アップロード完了通知
指定したファイルID(名前)のアップロードが完了したことを通知します。

```c
int SipfFileUploadComplete(const char *file_id);
```

|  | 引数 | 説明 |
|---|---|---|
| [in]file_id | アップロード完了通知の対象のファイルID | NULL終端文字列で指定 |

#### `SipfFileUpload` ファイルアップロード
指定したファイルIDでファイルをアップロードします。

```c
int SipfFileUpload(char *file_id, uint8_t *buff, http_payload_cb_t cb, int sz_payload);
```

|  | 引数 | 説明 |
|---|---|---|
| [in]file_id | | |
| [in]buff | | |
| [in]cb | | |
| [in]sz_payload | | |

cbにコールバック関数を指定した場合は、指定したコールバック関数内で送信処理を行います。  
NULLを指定した場合はbuffの内容を送信します。

内部的に`SipfFileRequestUploadURL()`と`SipfFileUploadComplete()`を呼び出すので、本関数の呼び出し前後で明示的に実行する必要はありません。

#### ファイルダウンロード `SipfFileDownload`
ファイルIDで指定したファイルをダウンロードします。

```c
int SipfFileDownload(const char *file_id, uint8_t *buff, size_t sz_download, sipfFileDownload_cb_t cb);
```

|  | 引数 | 説明 |
|---|---|---|
| [in]file_id | | |
| buff | `RESERVED` | |
| [in]sz_download | 部分ダウンロードのサイズ | Byte単位で指定 |
| [in]cb | 部分ダウンロードコールバック関数 | 部分ダウンロード完了ごとに呼び出される |

現時点ではcbにNULLを指定しbuffへ受信内容を格納する機能は未実装です。  
buff引数は将来対応のための予約です。

内部的に`SipfFileRequestDownloadURL()`を呼び出すので、本関数の呼び出し前に明示的に実行する必要はありません。
