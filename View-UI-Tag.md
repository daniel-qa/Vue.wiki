
[Tag](https://v4.iviewui.com/components/tag)

* closable 

修改 cross 的顏色


* 顏色
```
<Tag color="gold">gold</Tag>
```

* Ex:
```
<template>
    <Tag>标签一</Tag>
    <Tag>标签二</Tag>
    <Tag v-if="show" closable @on-close="handleClose">标签三</Tag>
</template>
<script>
    export default {
        data () {
            return {
                show: true
            }
        },
        methods: {
            handleClose () {
                this.show = false;
            }
        }
    }
</script>
```
