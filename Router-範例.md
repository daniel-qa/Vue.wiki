# Router 範例

下面是一个简单的 **router.beforeEach 示例，展示如何使用 Vue Router 的导航守卫来处理路由访问权限**。

在这个例子中，我们将确保用户在访问特定页面之前已经登录。


javascript

```
import { createRouter, createWebHashHistory } from 'vue-router';

// 定义路由
const routes = [
  {
    path: '/login',
    name: 'Login',
    component: () => import('@/views/Login.vue'),
  },
  {
    path: '/dashboard',
    name: 'Dashboard',
    component: () => import('@/views/Dashboard.vue'),
    meta: { requiresAuth: true } // 需要身份验证
  },
  {
    path: '/:pathMatch(.*)*', // 404 页面
    name: 'NotFound',
    component: () => import('@/views/NotFound.vue'),
  }
];

// 创建路由实例
const router = createRouter({
  history: createWebHashHistory(),
  routes,
});

// 全局前置守卫
router.beforeEach((to, from, next) => {
  // 如果目标路由需要身份验证
  if (to.meta.requiresAuth) {
    const isLoggedIn = !!localStorage.getItem('user'); // 检查用户是否登录
    if (!isLoggedIn) {
      return next('/login'); // 未登录，重定向到登录页面
    }
  }
  next(); // 允许访问目标路由
});

// 导出路由实例
export default router;
```