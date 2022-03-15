# SIPF_FILE: ファイル送受信クライアント
## sipf/sipf_file.h
### マクロ

### 型定義
```c
typedef int (*sipfFileDownload_cb_t)(uint8_t *buff, size_t len);
```

### 関数定義
```c
int SipfFileRequestDownloadURL(const char *file_id, char *url, int sz_url);
```

```c
int SipfFileRequestUploadURL(const char *file_id, char *url, int sz_url);
```

```c
int SipfFileUploadComplete(const char *file_id);
```

```c
int SipfFileUpload(char *file_id, uint8_t *buff, http_payload_cb_t cb, int sz_payload);
```

```c
int SipfFileDownload(const char *file_id, uint8_t *buff, size_t sz_download, sipfFileDownload_cb_t cb);
```