
[#](https://iview.github.io/components/tree)


```
<template>
  <div style="padding: 20px;">
    <h3>學科與冊別選擇</h3>

    <!-- 樹狀選單 -->
    <Tree
      :data="subjectTreeData"
      show-checkbox
      @on-check-change="updateSelections"
    />

    <!-- 已選擇項目 -->
    <div style="margin-top: 15px; padding: 10px; background: #f5f5f5;">
      <strong>已選擇項目：</strong>

      <div v-if="selectedItems.length === 0" style="color: #999; margin-top: 5px;">
        尚未選擇任何項目
      </div>

      <div v-else style="margin-top: 5px;">
        <Tag
          v-for="item in selectedItems"
          :key="item.key"
          closable
          @on-close="removeItem(item)"
          style="margin: 2px;"
        >
          {{ item.title }}
        </Tag>
      </div>
    </div>

    <!-- 操作按鈕 -->
    <div style="margin-top: 20px;">
      <Button type="default" @click="clearAll">清除所有選擇</Button>
      <Button type="success" @click="getSelected">獲取選中資料</Button>
    </div>
  </div>
</template>

```