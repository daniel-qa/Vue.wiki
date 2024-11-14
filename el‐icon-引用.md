# el-icon 引用

[#](https://element-plus.org/en-US/component/icon.html#combined-with-el-icon)


* 安裝 icon 套件
```
npm install @element-plus/icons-vue
```

```
<template>
  <el-icon :size="20">
    <Search />
  </el-icon>
</template>

<script>
import { Search } from '@element-plus/icons-vue';

export default {
  components: {
    Search
  }
}
```

* 範例
```
<template>
  <p>
    with extra class <b>is-loading</b>, your icon is able to rotate 360 deg in 2
    seconds, you can also override this
  </p>
  <el-icon :size="20">
    <Edit />
  </el-icon>
  <el-icon color="#409efc" class="no-inherit">
    <Share />
  </el-icon>
  <el-icon>
    <Delete />
  </el-icon>
  <el-icon class="is-loading">
    <Loading />
  </el-icon>
  <el-button type="primary">
    <el-icon style="vertical-align: middle">
      <Search />
    </el-icon>
    <span style="vertical-align: middle"> Search </span>
  </el-button>
</template>
```