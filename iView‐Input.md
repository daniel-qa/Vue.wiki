
[#](https://v4.iviewui.com/components/input)

* 搜尋框

固定寬度，有提示字串

```
<Input v-model="keyword"
	   placeholder="搜尋關鍵字"
	   clearable
	   @on-change="handleSearch"
	   style="width: 260px;">
<Icon slot="prefix" type="ios-search" />
</Input>
```