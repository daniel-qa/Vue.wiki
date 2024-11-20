# el-icon

* **EX**

```
<template>
  <div>
    <el-button type="primary" icon="Search" @click="onSearch">
      搜索
    </el-button>
  </div>
</template>

<script setup>
import { Search } from '@element-plus/icons-vue';

function onSearch() {
  console.log('搜索按钮被点击');
}
</script>
```