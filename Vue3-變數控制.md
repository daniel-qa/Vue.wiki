# Vue3 變數控制

* **computed** 

監聽變數

要根據 selectedPath 的值來動態調整 el-col 的 span 值。當 selectedPath 為 0 時，span 的值為 8。

```
const computedColWidth = computed(() => {
  return selectedPath.value === 0 ? 8 : 12; // 其他條件下的值
});
```

```
<template>
  <el-row>
    <el-col :span="computedColWidth">
      </el-col>
  </el-row>
</template>

<script setup>
import { ref, computed } from 'vue';

const selectedPath = ref(0);

const computedColWidth = computed(() => {
  return selectedPath.value === 0 ? 8 : 12; // 其他條件下的值
});
</script>
```