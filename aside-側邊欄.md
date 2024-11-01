# Aside 側邊欄


构建一个 Vue 项目的侧边栏组件（Aside）可以使用 Vue 的单文件组件结构。下面是一个基本的示例：

* 1. 创建 Aside 组件

首先，创建一个新的 Vue 文件，比如 **Aside.vue**：

vue

```
<template>
  <aside class="aside">
    <nav>
      <ul>
        <li v-for="item in menuItems" :key="item.name">
          <router-link :to="item.path">{{ item.name }}</router-link>
        </li>
      </ul>
    </nav>
  </aside>
</template>

<script>
export default {
  name: 'Aside',
  data() {
    return {
      menuItems: [
        { name: '首页', path: '/' },
        { name: '关于', path: '/about' },
        { name: '服务', path: '/services' },
        { name: '联系', path: '/contact' }
      ]
    };
  }
};
</script>

<style scoped>
.aside {
  width: 250px;
  background-color: #f4f4f4;
  padding: 20px;
  height: 100vh;
  position: fixed;
}

nav ul {
  list-style: none;
  padding: 0;
}

nav li {
  margin: 15px 0;
}

nav a {
  text-decoration: none;
  color: #333;
}

nav a:hover {
  color: #42b983;
}
</style>
```