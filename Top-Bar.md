# Top Bar


```
<template>
    <!-- 按鈕區塊 -->
    <div class="top-bar">
        <el-button type="primary" size="small" @click="goToSendMsg">
            推送訊息
        </el-button>
    </div>
	
</template>

<style scoped>
.top-bar {
    display: flex;
    justify-content: flex-end; /* 讓按鈕靠右 */
    margin-bottom: 10px; /* 與表格保持間距 */
}
</style>
```