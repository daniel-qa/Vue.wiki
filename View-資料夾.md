# View 資料夾

在 Vue.js 項目中，src 資料夾通常包含應用的核心代碼和資源。

**views 資料夾通常用來存放應用的不同視圖組件，每個視圖對應一個路由**。以下是一些常見的結構和做法：

* **資料夾結構**

```
src/
├── assets/        # 靜態資源，如圖片、字體等
├── components/    # 可重用的 Vue 組件
├── router/        # 路由配置
├── store/         # Vuex 狀態管理
├── views/         # 應用的不同視圖組件
│   ├── Home.vue   # 首頁視圖
│   ├── About.vue  # 關於頁面
│   └── Contact.vue # 聯絡頁面
└── App.vue        # 根組件
```