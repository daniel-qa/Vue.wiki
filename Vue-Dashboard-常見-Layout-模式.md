Vue Dashboard 常見 Layout 模式（5 種）

* **1 .左右對齊（Header / Toolbar 最常見）**

用途

標題 + 控制元件

標題 + 篩選器

標題 + 按鈕

```
[Title]                         [Filter] [Button]
```
```
<div class="row">
  <div class="left">基礎數據</div>

  <div class="right">
    <Select />
    <Select />
  </div>
</div>
```
```
.row {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.right {
  display: flex;
  gap: 8px;
}
```
