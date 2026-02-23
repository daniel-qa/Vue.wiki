https://v4.iviewui.com/components/tabs

* UI 樣式

![alt](https://github.com/daniel-qa/Vue/blob/main/PIC/iView-Tabs-Card.png?raw=true)

* EX

```
<template>
  <div>
    <Tabs type="card" v-model="activeTab" :animated="false">
      <TabPane label="標籤一" name="tab1">
        標籤一的內容        
      </TabPane>
      <TabPane label="標籤二" name="tab2">
        標籤二的內容
      </TabPane>
      <TabPane label="標籤三" name="tab3">
        標籤三的內容
      </TabPane>
    </Tabs>
  </div>
</template>

<script>
export default {
  name: 'TestComponent',
  data() {
    return {
      activeTab: 'tab1'
    }
  },
  methods: {
    
  }
}
</script>

<style scoped>

</style>
```
**type="card", 會像卡片樣式**

**添加 :animated="false" 來關閉分頁切換的動畫效果**