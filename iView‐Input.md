
[#](https://v4.iviewui.com/components/input)

* 輸入框

```
<template>
    <Input v-model="value" placeholder="Enter something..." style="width: 300px" />
</template>

<script>
    export default {
        data () {
            return {
                value: ''
            }
        }
    }
</script>
```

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