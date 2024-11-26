# el-cascader

## 跨层自定义样式：

 **不同层级的菜单宽度可以通过 node.level 条件单独设置样式。**


* **通过层级判断（推荐）**：

node.level 可以用来判断菜单的层级，并动态绑定样式：

```
<template #default="{ node, data }">
  <div
    :style="{
      minWidth: node.level === 2 ? '300px' : '200px',
      maxWidth: node.level === 2 ? '500px' : '300px',
    }"
  >
    {{ data.label }}
  </div>
</template>
```


***

* [**多級選擇器**](https://github.com/daniel-qa/Vue/wiki/el%E2%80%90cascader%E2%80%90Ex)

* [**Cascarder 加上 Slot**](https://github.com/daniel-qa/Vue/wiki/Cascader-%E5%8A%A0%E4%B8%8A-Slot)

* [**el‐cascader‐menu‐item**](https://github.com/daniel-qa/Vue/wiki/el%E2%80%90cascader%E2%80%90menu%E2%80%90item)


## Cascader 的插槽功能

用來對 Menu-Item **進行客製**，比如增加 Button

```
<template>

  <el-cascader
    :options="options"
    v-model="selectedValue"
    expand-trigger="hover"
  >
    <!-- 自定義插槽 -->
    <template #default="{ node, data }">
      <div class="custom-menu-item">
        <span>{{ data.label }}</span>
        <el-button
          type="text"
          size="mini"
          @click.stop="onButtonClick(data)"
        >
          按鈕
        </el-button>
      </div>
    </template>

  </el-cascader>

</template>

<script>
import { defineComponent, ref } from "vue";

export default defineComponent({
  setup() {
    const options = ref([
      {
        value: "option1",
        label: "選項 1",
        children: [
          {
            value: "option1-1",
            label: "選項 1-1",
          },
        ],
      },
      {
        value: "option2",
        label: "選項 2",
      },
    ]);

    const selectedValue = ref([]);

    const onButtonClick = (data) => {
      alert(`你點擊了按鈕: ${data.label}`);
    };

    return {
      options,
      selectedValue,
      onButtonClick,
    };
  },
});
</script>

<style>
.custom-menu-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
}
</style>
```


