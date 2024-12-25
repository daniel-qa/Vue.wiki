# el-form

[#](https://element-plus.org/en-US/component/form.html)


```
<template>
  <el-form :model="form" label-width="80px">
    <!-- 標題 -->
    <el-form-item label="標題">
      <el-input v-model="form.title" placeholder="輸入標題"></el-input>
    </el-form-item>

    <!-- 內容 -->
    <el-form-item label="內容">
      <el-input v-model="form.content" placeholder="輸入內容"></el-input>
    </el-form-item>

    <!-- 按鍵 -->
    <el-form-item label="按鍵">
      <el-input v-model="form.buttonName" placeholder="按鍵名稱"></el-input>
      <el-input v-model="form.buttonUrl" placeholder="按鍵URL" style="margin-top: 10px;"></el-input>
    </el-form-item>

    <!-- 提交按鈕 -->
    <el-form-item>
      <el-button type="primary" @click="submitForm">提交</el-button>
    </el-form-item>
  </el-form>
</template>

<script setup>
import { ref } from 'vue';

const form = ref({
  title: '',
  content: '',
  buttonName: '',
  buttonUrl: ''
});

const submitForm = () => {
  console.log('提交數據:', form.value);
  alert('提交成功！');
};
</script>

<style scoped>
.el-form-item {
  margin-bottom: 15px;
}
</style>

```