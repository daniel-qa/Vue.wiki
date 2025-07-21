# iView

for vue2

## Table

```
<Table border :columns="tableColumns" :data="tableData" @on-select="handleSelect"></Table>
```

```
:columns="tableColumns" 定義表格的列結構
:data="tableData" 提供表格數據
border 屬性添加邊框
@on-select 監聽選擇事件
```
這比使用原生 HTML table 要簡潔得多，如果用原生 HTML 實現相同功能，需要寫很多重複的標籤和處理邏輯。
