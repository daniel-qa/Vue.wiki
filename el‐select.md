# el-select

* 範例

```
<template>
  <div>
    <el-select
      v-model="selectedValue"
      placeholder="請選擇"
      clearable
      style="width: 240px"
    >
      <el-option
        v-for="item in options"
        :key="item.value"
        :label="item.label"
        :value="item.value"
      />
    </el-select>
    <p>選擇的值: {{ selectedValue }}</p>
  </div>
</template>

<script setup>
import { ref } from 'vue'

// 選擇框的值
const selectedValue = ref('')

// 選項列表
const options = [
  { value: 'option1', label: '選項一' },
  { value: 'option2', label: '選項二' },
  { value: 'option3', label: '選項三' }
]
</script>

<style scoped>
/* 可以根據需求自定義樣式 */
</style>
```
