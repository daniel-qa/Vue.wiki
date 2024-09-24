# props

* 範例

```
<template>
  <HelloWorld msg="Welcome to Your Vue.js App"/>
</template>

<script>
  import HelloWorld from './components/HelloWorld.vue'
</script>
```

HelloWorld.vue

```
<template>
  <div class="hello">
    <h1>{{ msg }}</h1>
</template>

script>
export default {
  name: 'HelloWorld',
  props: {
    msg: String
  }
}
</script>
```


***

在 Vue 中，參數的 mapping 通常是指如何**將父組件傳遞的 props 對應到子組件的資料或方法**。這個過程可以通過以下步驟來完成：

## 1. 在父組件中傳遞 props


在父組件中，使用 **v-bind** 或 **:** 將資料傳遞給子組件。例如：

```
<template>
  <child-component :user="userData"></child-component>
</template>

<script>
import ChildComponent from './ChildComponent.vue';

export default {
  components: { ChildComponent },
  data() {
    return {
      userData: {
        name: 'John Doe',
        age: 30
      }
    };
  }
};
</script>
```

## 2. 在子組件中定義 props
在子組件中，使用 props 選項來定義接收的參數。例如：

```
<template>
  <div>
    <h1>{{ user.name }}</h1>
    <p>Age: {{ user.age }}</p>
  </div>
</template>

<script>
export default {
  props: {
    user: {
      type: Object,
      required: true
    }
  }
};
</script>
```

## 3. 使用接收的 props

在子組件的模板中，可以直接使用接收到的 props 進行渲染。