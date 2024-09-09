# 查看 vue 版本

* **在 package.json 文件中查看**

你还可以直接查看 package.json 文件中的依赖项。找到 dependencies 部分，查看 vue 的版本号。例如：

```
"dependencies": {
  "vue": "^2.6.10",
}
```

* **打开浏览器的开发者工具（通常可以通过按 F12 或 Ctrl+Shift+I 打开）**。

在控制台中输入 

```
Vue.version
```
然后按回车。这将显示 Vue.js 的版本号。

## 查看使用框架，套件

**package.json** 文件或命令行工具查看项目中使用的其他依赖项和套件。

> package.json 文件:

在 dependencies 和 devDependencies 部分，你可以找到所有的项目依赖项和开发依赖项。例如：

```
"dependencies": {
  "vue": "^3.2.0",
  "vue-router": "^4.0.0",
  "vuex": "^4.0.0",
  ...
},
"devDependencies": {
  "eslint": "^7.0.0",
  "babel-eslint": "^10.0.0",
  ...
}
```
**这显示了 Vue 相关的库（如 vue-router 和 vuex）以及其他开发工具的版本**。

> 使用终端命令:

要查看所有已安装的包及其版本，可以使用以下命令：

```
npm list --depth=0
```

这些命令会显示项目中所有顶级依赖项及其版本。

*** 

* 1 .在浏览器的控制台中查看

如果你的项目在浏览器中运行，可以通过以下方式在控制台中查看 Vue.js 版本：

打开你的应用程序。

打开浏览器的开发者工具（通常可以通过按 F12 或 Ctrl+Shift+I 打开）。

**在控制台中输入 Vue.version，然后按回车。这将显示 Vue.js 的版本号**。

* 2. 通过 npm 或 yarn 查看

如果你使用 npm 或 yarn 来管理依赖项，可以在项目目录中运行以下命令来查看 Vue.js 的版本：

使用 npm：

```
npm list vue
```
使用 yarn：
```
yarn list --pattern vue
```
这将显示你项目中安装的 Vue.js 版本。

* 3 . 在 package.json 文件中查看
你还可以直接查看 package.json 文件中的依赖项。找到 dependencies 部分，查看 vue 的版本号。例如：

```
"dependencies": {
  "vue": "^3.2.0"
}
```

* 4. 在项目代码中查看
如果你有 Vue 实例或组件代码，你可以在其中打印版本号。例如，在 Vue 3 中，你可以在组件或应用的 setup 函数中使用以下代码：

```
import { version } from 'vue';

console.log(version);
```
以上是查看 Vue.js 版本的几种常见方法。根据你的项目配置和需求，选择最适合的方法来查看版本号。