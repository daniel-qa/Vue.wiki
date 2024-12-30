# el-input

[#](https://element-plus.org/en-US/component/input.html)

必須要 v-model，才能輸入文字

```
<template>
  <el-input v-model="input" style="width: 240px" placeholder="Please input" />
</template>

<script lang="ts" setup>
import { ref } from 'vue'
const input = ref('')
</script>
```