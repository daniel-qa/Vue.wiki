利用 Lifecycle 特性處理 Data Loading 特效

**API 請求的網路延遲通常遠大於 DOM 渲染時間。因此，為了提供更好的使用者體驗，應將 isLoading 狀態與 API 請求的完成綁定。**

* **在 created 階段**：**將 isLoading 設為 true** 並發出所有 API 請求。

* **在 API 請求完成後（不論成功或失敗）**：**將 isLoading 設為 false**。

這樣做能確保載入畫面精準地覆蓋從資料請求到資料就緒的整個過程，避免使用者看到空白或不完整的畫面。