# Vue Router [#](https://router.vuejs.org/zh/guide/)

**Vue Router 是 Vue 官方的客户端路由解决方案**。

**客户端路由的作用是在单页应用 (SPA) 中将浏览器的 URL 和用户看到的内容绑定起来**。**当用户在应用中浏览不同页面时，URL 会随之更新，但页面不需要从服务器重新加载**。

**Vue Router 基于 Vue 的组件系统构建**，**通过配置路由来告诉 Vue Router 为每个 URL 路径显示哪些组件**。



***

### useRouter() 和 useRoute()

* useRouter()

```
作用：访问路由器实例。
用途：用于进行路由导航和控制，例如编程式导航、重定向等。
示例：可以用来调用 router.push()、router.replace() 等方法。
```

```
import { useRouter } from 'vue-router';

const router = useRouter();
router.push('/new-route');
```
* useRoute()

```
作用：访问当前路由对象。
用途：用于获取当前路由的信息，例如路径、参数、查询字符串等。
示例：可以用来获取路由的动态参数或查询参数。
```
```
import { useRoute } from 'vue-router';

const route = useRoute();
console.log(route.params.id);
```
* 总结

**useRouter() 用于获取路由实例，以便执行路由操作。**

**useRoute() 用于获取当前路由的信息，以便在组件中使用。**

***

* 點擊後路由新頁面

```
function skipcreated () {
  router.push('/home/createdpush')
}
```

* 要把 **/home/createdpush** 被定义在路由列表，路徑為 **router/index.js**