# 新增加一個 vue 網頁連結

在 Vue 應用中，若要新增一個連結以便在新頁面中開啟另一個 Vue 網頁，通常可以使用 Vue Router 來實現路由導航。以下是如何設定的步驟：

## 1. 安裝 Vue Router

```
npm install vue-router
```

## 2. 設定路由

在你的 Vue 應用中，創建一個路由配置文件（例如 router/index.js）：

```
import { createRouter, createWebHistory } from 'vue-router';
import Home from '../views/Home.vue'; // 假設你的首頁
import NewPage from '../views/NewPage.vue'; // 新的 Vue 網頁

const routes = [
  {
    path: '/',
    name: 'Home',
    component: Home,
  },
  {
    path: '/new-page',
    name: 'NewPage',
    component: NewPage,
  },
];

const router = createRouter({
  history: createWebHistory(process.env.BASE_URL),
  routes,
});

export default router;

```