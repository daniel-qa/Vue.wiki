# Layout 布局 [#](https://element.eleme.io/#/zh-CN/component/layout)

## el-container

el-container 和它的子组件（如 el-header, el-main, el-footer, el-aside）配合使用，可以帮助开发者轻松地构建常见的页面布局结构。它提供了一种结构化的方式，确保页面的元素有明确的区分和自适应布局。

* **el-header**: 页面头部区域

* **el-main**: 页面主内容区域

* **el-footer**: 页面底部区域

* **el-aside**: 页面侧边栏区域

### el-container 的高度


**el-container 本身并没有预设的固定高度，它的高度是由其父容器决定的。**

通常，el-container 作为父容器，可以包含以下几个子组件：

el-header（头部）

el-aside（侧边栏）

el-main（主内容区域）

el-footer（底部）

**这些子组件的高度会影响 el-container 的总高度。如果这些子组件的高度没有被明确设置，el-container 的高度就会继承自其父级容器。**

### 優點

**el-container 可以方便地控制不同区域的大小，尤其是配合 el-aside、el-header 和 el-footer 使用时，可以很容易地调整这些区域的占比或者布局方式**。

例如，**通过设置 style 来调整 el-header 的高度、el-footer 的位置**等，保持整体布局的灵活性。

**el-container 提供了一种简洁的方式来管理页面的主区域和其他区域的布局，避免了使用大量的 div 标签和 CSS 来手动控制布局**。

例如，**传统布局可能需要很多额外的 div 和 class 来实现类似的效果，而 el-container 通过组件化的方式，减少了这种重复性的代码**。

**el-container 自带一些常用的布局样式，比如垂直和水平居中、自动调整高度等，这些可以节省开发者大量的样式设置工作**。它的布局结构已经为你预设了许多合理的默认值和样式，帮助你快速搭建出功能完善的页面。


## 示例：

假设我们在页面上需要一个包含头部、主内容区和底部的布局。使用 el-container 可以非常简单地实现这一结构：

```
<el-container style="height: 100vh">
  <!-- 页面头部 -->
  <el-header>头部</el-header>

  <!-- 页面主体内容 -->
  <el-main>主内容</el-main>

  <!-- 页面底部 -->
  <el-footer>底部</el-footer>
</el-container>
```
