
[Tag](https://v4.iviewui.com/components/tag)

* **基礎用法**

```
<Tag>标签一</Tag>
<Tag>标签二</Tag>
```
![alt](https://github.com/daniel-qa/Vue/blob/main/PIC/iView-Tag-Basic.png?raw=true)

* **加入不同 Type 設定: border, dot, closable**

加入 broder 後，背景會變白色

```
<Tag type="border">标签三</Tag>
<Tag type="border" closable>标签四</Tag>
<Tag type="dot">标签一</Tag>
<Tag type="dot" closable>标签二</Tag>
```
![alt](https://github.com/daniel-qa/Vue/blob/main/PIC/iView-Tag-Type.png?raw=true)


* **設定 Color**

color 和 border, colsable 的組合

![alt](https://github.com/daniel-qa/Vue/blob/main/PIC/iView-Tag-Color.png?raw=true)

```
<Tag type="border" closable color="gold">國文</Tag>
<Tag type="border" closable color="blue">數學</Tag>
<Tag type="border" closable color="green">英文</Tag>
<Tag color="default">default</Tag>
<Tag color="primary">primary</Tag>
<Tag color="success">success</Tag>
<Tag color="error">error</Tag>
<Tag color="warning">warning</Tag>
<Tag color="gold">gold</Tag>
<Tag type="border" closable color="primary">标签一</Tag>
```


***

* **closable**

```
style="color: rgb(230, 126, 34)
```

修改 cross 的顏色

**iView Tag 的 close icon class 是：**

**.ivu-tag-close**


你只要覆蓋它即可。

🌟 建議寫在 scoped 外 or global css

```
.ivu-tag-gold .ivu-tag-close {
  color: #333;        /* 深色 */
  font-weight: bold;
}
```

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
