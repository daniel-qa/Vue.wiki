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