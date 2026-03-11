[#](https://iview.github.io/components/select)






***

### 父組件汙染問題

TestComponent 受到了父組件 schooliot.vue 的全局樣式污染：

```
/* schooliot.vue 中的全局樣式 */
/deep/ .ivu-select-selection {
  background-color: #021f554a !important;
  width: 200px;  /* 強制所有 Select 寬度為 200px */
  border-radius: 5px;
  height: 30px;
}
```

這些 /deep/ 樣式會穿透到所有子組件，導致：

```
❌ Select 寬度被強制設為 200px
❌ 背景色變成深藍色半透明
❌ 下拉選單背景色變成藍色
❌ 文字顏色變成白色
```

✅ 解決方案

在 TestComponent 中添加了更高優先級的樣式覆蓋：

**::v-deep .ivu-select-selection** ，還要加上 **important**

 

```
::v-deep .ivu-select-selection {
  background-color: #fff !important;
  width: auto !important;  /* 恢復自動寬度 */
  border-radius: 4px !important;
  height: 32px !important;
  border: 1px solid #dcdee2 !important;
}
```

現在 TestComponent 中的 Select 會顯示為：

```
✅ 白色背景
✅ 寬度由 style="width: 100px" 控制
✅ 標準的 iView 樣式
✅ 不受父組件污染
```
重新載入頁面，現在應該能看到正常的 Select 樣式了！