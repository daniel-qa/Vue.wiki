XMLHttpRequest (傳統 XHR 物件、Axios 的瀏覽器端底層實作)



## XMLHttpRequest (XHR)

1 . 瀏覽器原生 HTTP 通訊 API

* 使用 JavaScript 發送 HTTP Request，取得 Server Response。

* Axios / Fetch 都是在它之上的封裝概念。

2 . 支援資料與檔案處理

可處理：

```
JSON / Text
Blob（PDF、圖片、Excel）
ArrayBuffer（二進位資料）
```
3 .常見使用情境

檔案上傳 / 下載

需要控制 Header、ResponseType

避免 axios 全域設定（例如 Token interceptor）影響下載流程