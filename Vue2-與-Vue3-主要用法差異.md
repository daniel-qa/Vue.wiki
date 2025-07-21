# Vue2 與 Vue3 主要用法差異

## vue2 特性

* **props 與 data:**
```
props：
用於接收從父組件傳來的數據
是單向數據流（父組件 → 子組件）
子組件不應該直接修改 props 的值
在 

data：
用於定義組件內部的響應式數據
是組件私有的，其他組件無法直接訪問
組件可以自由修改 data 中的值
```

* **props: { productInfo: { ... } }**

這是 Vue 2 的 props 宣告方式。

這段定義了 productInfo 這個 prop，代表這個元件可以**從父元件接收到一個 productInfo 的屬性**。


* **type: Object**

指定這個 prop 必須是「**物件**」型別。


* **default: () => { return {} }**

這是 預設值定義。

因為 Object 是參照型別，所以 必須用函式回傳一個新物件，否則多個元件會共用同一份物件導致資料錯亂。
***

## 1. 組件定義方式

### Vue 2 (選項式 API)

```
export default {
  data() {
    return {
      count: 0
    }
  },
  methods: {
    increment() {
      this.count++
    }
  }
}
```
### Vue 3 (組合式 API + <script setup>)

```
<script setup>
import { ref } from 'vue'

const count = ref(0)
const increment = () => {
  count.value++
}
</script>
```

## 2. 響應式數據

* **Vue 2**

```
data() {
  return {
    message: 'Hello',
    user: {
      name: 'John',
      age: 30
    }
  }
}
```
* **Vue 3**

```
<script setup>
import { ref, reactive } from 'vue'

const message = ref('Hello')
const user = reactive({
  name: 'John',
  age: 30
})
</script>
```

## 3. 計算屬性

* **Vue 2**
```
computed: {
  fullName() {
    return this.firstName + ' ' + this.lastName
  }
}
```
* Vue 3
```
<script setup>
import { computed } from 'vue'

const fullName = computed(() => {
  return firstName.value + ' ' + lastName.value
})
</script>
```