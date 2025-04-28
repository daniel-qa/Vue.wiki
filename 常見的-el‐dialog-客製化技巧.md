# 常見的 el-dialog 客製化技巧


## el-dialog 的組件結構

```
+------------------------+
| 標題 Title（header）    |
+------------------------+
| 內容區（body）高度你想設多高就設多高 |
| 這邊可以滾動！                         |
+------------------------+
| 按鈕區（footer）          |
+------------------------+
```

.el-dialog 是整個 Dialog 的容器

.el-dialog__header 是標題區

.el-dialog__body 是內文區（你剛說的中間）

.el-dialog__footer 是底部按鈕區


***

* 1 . 使用 custom-class 或 class 進行樣式覆蓋
在 Element Plus 中，為了避免全局樣式污染，建議為特定的 Dialog 添加自定義類名，然後針對該類名進行樣式調整。例如：


```
<el-dialog
  v-model="dialogVisible"
  class="custom-dialog"
  append-to-body
>
  <!-- Dialog 內容 -->
</el-dialog>
```

```
.custom-dialog .el-dialog__header {
  padding: 0;
  background-color: #f5f5f5;
}
.custom-dialog .el-dialog__body {
  padding: 20px;
}
.custom-dialog .el-dialog__footer {
  padding: 10px 20px;
}
```
這樣的做法可以確保樣式只作用於特定的 Dialog，避免影響其他組件。