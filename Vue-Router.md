# Vue Router [#](https://router.vuejs.org/zh/guide/)

**Vue Router 是 Vue 官方的客户端路由解决方案**。

**客户端路由的作用是在单页应用 (SPA) 中将浏览器的 URL 和用户看到的内容绑定起来**。**当用户在应用中浏览不同页面时，URL 会随之更新，但页面不需要从服务器重新加载**。

**Vue Router 基于 Vue 的组件系统构建**，**通过配置路由来告诉 Vue Router 为每个 URL 路径显示哪些组件**。



***

* [useRouter() 和 useRoute()](https://github.com/daniel-qa/Vue/wiki/useRouter()-%E5%92%8C-useRoute())

* [router 範例](https://github.com/daniel-qa/Vue/wiki/vue-router-%E7%AF%84%E4%BE%8B)

* [带参数的动态路由匹配](https://github.com/daniel-qa/Vue/wiki/%E5%B8%A6%E5%8F%82%E6%95%B0%E7%9A%84%E5%8A%A8%E6%80%81%E8%B7%AF%E7%94%B1%E5%8C%B9%E9%85%8D)

***

* 點擊後路由新頁面

```
function skipcreated () {
  router.push('/home/createdpush')
}
```

* 要把 **/home/createdpush** 被定义在路由列表，路徑為 **router/index.js**