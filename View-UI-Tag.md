
[Tag](https://v4.iviewui.com/components/tag)


* 顏色
```
<Tag color="warning">warning</Tag>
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
