# el-radio

[#](https://element-plus.org/en-US/component/radio.html)

推荐写法（兼容 Vue 3 和未来版本）
为了确保代码的可维护性并避免未来的版本问题，**建议统一使用 value 属性：**

p.s 有時 lable 會比較好用 

```
<template>
  <el-radio-group v-model="radio1">
    <!-- 推荐使用 value -->
    <el-radio value="Value 1">Option 1</el-radio>
    <el-radio value="Value 2">Option 2</el-radio>
  </el-radio-group>
</template>

<script setup>
import { ref } from "vue";

const radio1 = ref("Value 1");
</script>
```

radio 不應該有太多的選擇。否則，請改用 Select 組件。