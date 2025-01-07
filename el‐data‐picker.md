# el-data-picker

## 範例

```
<template>
  <div>
    <el-date-picker
      v-model="selectedDate"
      type="date"
      placeholder="选择日期"
      @change="updateMessage"
    />
    <p>您选择的日期是：{{ selectedDate }}</p>
    <p>存储的消息是：{{ new_msg_send }}</p>
  </div>
</template>

<script setup>
import { ref } from 'vue';

// 定义变量
const selectedDate = ref(null); // 日期绑定的变量
const new_msg_send = ref(0);    // 用于存储的变量

// 更新消息的方法
const updateMessage = (date) => {
  new_msg_send.value = date; // 将选择的日期存储到 new_msg_send 中
};
</script>
```

## 关键点：

1 . 将 new_msg_send 定义为 ref，以便动态更新值。

2 . 使用 @change 事件监听日期变化，每次用户选择日期时调用 updateMessage 方法，将日期值存入 new_msg_send。

3 . 页面上会显示用户选择的日期和存储的消息。

这样你就可以动态存储并显示日期了！