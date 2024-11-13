# [Element UI](https://element-plus.org/en-US/component/checkbox.html)

```
element-ui：是舊版本，僅支持 Vue 2.x。
element-plus：是針對 Vue 3 重新設計的版本，支持 Vue 3.x。
```
* Vue 和 Element UI CDN

```
<!-- 引入 Vue 3 -->
<script src="https://cdn.jsdelivr.net/npm/vue@3.2.37/dist/vue.global.js"></script>

<!-- 引入 Element Plus CSS -->
<link rel="stylesheet" href="https://unpkg.com/element-plus/dist/index.css">

<!-- 引入 Element Plus JS -->
<script src="https://unpkg.com/element-plus/dist/index.full.js"></script>
```

## 在项目中使用 Element Plus

现在，我们可以在 Vue 项目中使用 Element Plus。打开 src/main.js，并在其中进行如下修改：

**src/main.js 示例代码：**

```
import { createApp } from 'vue'
import App from './App.vue'

// 导入 Element Plus 和样式
import ElementPlus from 'element-plus'
import 'element-plus/dist/index.css'

const app = createApp(App)

// 使用 Element Plus 插件
app.use(ElementPlus)

// 挂载应用
app.mount('#app')
```




* [icon](https://github.com/daniel-qa/Vue/wiki/Element-Icon)