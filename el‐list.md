# el-list

```
<template>
  <el-scrollbar style="height: 300px; width: 300px;">
    <el-list>
      <el-list-item v-for="(item, index) in items" :key="index">
        {{ item }}
      </el-list-item>
    </el-list>
  </el-scrollbar>
</template>

<script setup>
import { ref } from 'vue';

const items = ref([
  'Item 1',
  'Item 2',
  'Item 3',
  'Item 4',
  'Item 5',
]);
</script>

<style scoped>
.el-scrollbar {
  /* 可以根据需要设置宽高 */
  height: 300px;
  max-height: 400px;
}
</style>
```

* el-list 垂直排列

```
<el-list style="display: flex; flex-direction: column;">
```

```
 <el-list class="custom-list">   <!--  套用 custom-list  -->
```

```
.custom-list {
  display: flex;
  flex-direction: column; /* 确保子元素按列排列 */
}
```




## el-list-item 使用更緊湊的樣式

```
<el-list>
  <el-list-item v-for="(school, index) in schoolList" :key="index" style="display: flex; justify-content: space-between; align-items: center; padding: 5px 10px; line-height: 1.5; height: auto;">
    <span>{{ school.name }}</span>
    <el-button type="primary" size="small" @click="addSchool(school)">加入</el-button>
  </el-list-item>
</el-list>

```


* 關鍵樣式解釋

```
padding: 5px 10px;    /* 減少內邊距，讓每列的高度變得更緊湊。*/

line-height: 1.5;   /* 設置行高為 1.5，以控制文字的垂直間距。*/

height: auto;   /* 確保高度是根據內容自動調整，而不是被默認的高度限制。*/
```


* 如果想讓所有 el-list-item 都使用更緊湊的樣式，可以在 style 中添加全局樣式：

```
<style scoped>
.el-list-item {
  padding: 5px 10px !important;
  line-height: 1.5 !important;
  height: auto !important;
}
</style>
```
這樣就不需要為每個 el-list-item 單獨設置樣式。

## 配合 l-scrollbar

```
<template>
  <el-scrollbar style="max-height: 300px;">
    <el-list>
      <el-list-item v-for="(item, index) in items" :key="index">
        {{ item }}
      </el-list-item>
    </el-list>
  </el-scrollbar>
</template>

<script setup>
const items = Array.from({ length: 50 }, (_, i) => `學校 ${i + 1}`);
</script>
```
**比起原生滾動條，el-scrollbar 提供了更細緻且風格統一的滾動條。**

**支持事件如 scroll，可以在滾動時觸發回調函數。**