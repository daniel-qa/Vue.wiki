# el-card

**EX**

```
<el-row gutter="20">
  <el-col>
    <el-card>區塊 1</el-card>
  </el-col>
  <el-col>
    <el-card>區塊 2</el-card>
  </el-col>
  <el-col>
    <el-card>區塊 3</el-card>
  </el-col>
</el-row>
```

* **box-card** 是一個常見的自定義類別，用來為 el-card 添加自定義樣式。
Element UI 並沒有提供預設的 .box-card 類別，這只是開發者在實際開發中自行使用的命名習慣或慣例。

即使不使用 box-card 類別，el-card 本身也會有預設的樣式，例如：邊框、陰影效果, 頭部區域（如果使用了 slot="header"）, 內容區域的排版等。
