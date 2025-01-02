# el-text

[#](https://element-plus.org/en-US/component/text.html)

## Type

![](https://github.com/daniel-qa/Vue/blob/main/PIC/el-text_Type.png?raw=true)

```
<template>
  <el-text class="mx-1">Default</el-text>
  <el-text class="mx-1" type="primary">Primary</el-text>
  <el-text class="mx-1" type="success">Success</el-text>
  <el-text class="mx-1" type="info">Info</el-text>
  <el-text class="mx-1" type="warning">Warning</el-text>
  <el-text class="mx-1" type="danger">Danger</el-text>
</template>
```


## Tag

[#](https://element-plus.org/en-US/component/text.html)


![](https://github.com/daniel-qa/Vue/blob/main/PIC/el-text_style.png?raw=true)

```
<template>
  <el-space direction="vertical">
    <el-text>span</el-text>
    <el-text tag="p">This is a paragraph.</el-text>
    <el-text tag="b">Bold</el-text>
    <el-text tag="i">Italic</el-text>
    <el-text>
      This is
      <el-text tag="sub" size="small">subscript</el-text>
    </el-text>
    <el-text>
      This is
      <el-text tag="sup" size="small">superscript</el-text>
    </el-text>
    <el-text tag="ins">Inserted</el-text>
    <el-text tag="del">Deleted</el-text>
    <el-text tag="mark">Marked</el-text>
  </el-space>
</template>

```

## Size

Use attribute size to set additional sizes with **large, default or small.**

![](https://github.com/daniel-qa/Vue/blob/main/PIC/el-text_Size.png?raw=true)

```
<template>
  <el-text class="mx-1" size="large">Large</el-text>
  <el-text class="mx-1">Default</el-text>
  <el-text class="mx-1" size="small">Small</el-text>
</template>
```
