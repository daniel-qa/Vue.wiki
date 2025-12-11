
[#](https://iview.github.io/components/radio)


* **Button style**

```
<Radio-group v-model="button1" type="button">
	<Radio label="北京"></Radio>
	<Radio label="上海"></Radio>
	<Radio label="深圳"></Radio>
	<Radio label="杭州"></Radio>
</Radio-group>
```

***

iView 的 <Radio> 有支援 type="button" 和 label，但 沒有直接提供 block 類型。
不過 <Radio-group> 裡的每個 <Radio> 都是行內元素，我們可以用 CSS 讓它變成 block。

* **每個 Radio 都變成獨立一行**

```
<template>
  <div>
    <Radio-group v-model="selectedOption">
      <Radio label="金斑蝶" disabled class="radio-block"></Radio>
      <Radio label="爪哇犀牛" class="radio-block"></Radio>
      <Radio label="印度黑羚" class="radio-block"></Radio>
    </Radio-group>

    <Radio v-model="disabledSingle" disabled class="radio-block">Radio</Radio>

  </div>
</template>

<script>
export default {
  data () {
    return {
      disabledSingle: true,
      selectedOption: '爪哇犀牛'
    }
  }
}
</script>

<style>
.radio-block {
  display: block;
  margin-bottom: 6px; /* 可加可不加，看你爽度 */
}
</style>
```

* **Radio-group : 綁定整組選項的選取結果**

* **v-model 綁定單選按鈕的值** (被選中 ⇒ true，沒選 ⇒ false)

**< RadioGroup>，預設就是「只能選一個」的互斥選項組。**