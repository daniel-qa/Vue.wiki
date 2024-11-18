# Axios 發起 HTTP 請求

```
<template>
  <div>
    <h1>学区学校列表</h1>
    <ul v-if="areaList.length">
      <li v-for="(area, index) in areaList" :key="index">{{ area.name }}</li>
    </ul>
    <p v-else>正在加载...</p>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import axios from 'axios'
import { ElMessage } from 'element-plus' // 引入 Element Plus 的 ElMessage

const areaList = ref([])

const getArealist = async () => {
  try {
    const response = await axios.get('https://api.example.com/capacity')

    if (response.status === 200) {
      areaList.value = response.data.areas
    } else {
      ElMessage.error(`请求失败，状态码：${response.status}`)
    }
  } catch (error) {
    ElMessage.error('API 请求失败')
    console.error('请求错误:', error)
  }
}

onMounted(() => {
  getArealist()
})
</script>

<style scoped>
/* 你可以在这里添加样式 */
</style>

```