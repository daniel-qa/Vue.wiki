因為 .school-name 是一個父層 div，在裡面用 /deep/ 就可以統一管理該區域內所有子元件的樣式，不用跑到別的地方去找：


```
css.school-name {
  // 自己的樣式
  position: absolute;
  ...

  // 統一管理這個區域內的 iView 元件樣式
  /deep/ .ivu-select-selection { ... }   // 影響區域內所有 Select
  /deep/ .ivu-input { ... }              // 影響區域內所有 Input
  /deep/ .ivu-date-picker-rel .ivu-input { ... }  // 只影響 DatePicker 的 Input
}
```

好處是：

樣式集中管理，易維護

不會影響到 .school-name 以外的地方

可以針對不同子元件做細部調整