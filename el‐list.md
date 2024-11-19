# el-list

```
<template>
  <el-scrollbar style="height: 300px; width: 300px;">
    <el-list>
      <el-list-item v-for="(item, index) in items" :key="index">
        {{ item }}
      </el-list-item>
    </el-list>
  </el-scrollbar>
</template>

<script setup>
import { ref } from 'vue';

const items = ref([
  'Item 1',
  'Item 2',
  'Item 3',
  'Item 4',
  'Item 5',
  'Item 6',
  'Item 7',
  'Item 8',
  'Item 9',
  'Item 10'
]);
</script>

<style scoped>
.el-scrollbar {
  /* 可以根据需要设置宽高 */
  height: 300px;
  max-height: 400px;
}
</style>
```

* **el-list-item 使用更緊湊的樣式**

如果想讓所有 el-list-item 都使用更緊湊的樣式，可以在 style 中添加全局樣式：

```
<style scoped>
.el-list-item {
  padding: 5px 10px !important;
  line-height: 1.5 !important;
  height: auto !important;
}
</style>
```
這樣就不需要為每個 el-list-item 單獨設置樣式。
