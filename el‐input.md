# el-input

[#](https://element-plus.org/en-US/component/input.html)


* [輸入多行文字](https://github.com/daniel-qa/Vue/wiki/%E8%BC%B8%E5%85%A5%E5%A4%9A%E8%A1%8C%E6%96%87%E5%AD%97)

* **範例**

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

##  字串 Map

轉換對應的中文字串

```
<script setup>
import { reactive } from 'vue'

const typeMap = {
  mail: '郵件',
  notify: '端外',
  sms: '簡訊'
}

const form = reactive({
  msgType: 'notify'  // 或從後端拿到的值
})
</script>

<template>
  <el-form-item label="發送類型">
    <el-input
      :model-value="typeMap[form.msgType] || form.msgType"
      disabled
      style="width: 50%;"
    />
  </el-form-item>
</template>

```

