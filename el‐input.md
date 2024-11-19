# el-input


* **input-style 参数动态设置样式（行高）**。

如果你使用的是**较新的 Element Plus 版本，可以通过 input-style 参数动态设置样式（行高）**。

```
<template>
  <el-input
    v-model="inputValue"
    placeholder="请输入内容"
    :input-style="{ lineHeight: '2', fontSize: '16px' }"
  ></el-input>
</template>

<script>
export default {
  data() {
    return {
      inputValue: "",
    };
  },
};
</script>
```