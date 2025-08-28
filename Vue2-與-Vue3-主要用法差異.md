 Vue2 與 Vue3 主要用法差異

* [Vue2 原型鍊方法](https://github.com/daniel-qa/Vue/wiki/Vue2-%E5%8E%9F%E5%9E%8B%E9%8D%8A%E6%96%B9%E6%B3%95)

* [用eventBus傳資料](https://github.com/daniel-qa/Vue/wiki/%E7%94%A8eventBus%E5%82%B3%E8%B3%87%E6%96%99)

* [Vue2子元件調用父元件函式](https://github.com/daniel-qa/Vue/wiki/Vue2%E5%AD%90%E5%85%83%E4%BB%B6%E8%AA%BF%E7%94%A8%E7%88%B6%E5%85%83%E4%BB%B6%E5%87%BD%E5%BC%8F)

* [Vue 響應式 & 更新機制](https://github.com/daniel-qa/Vue/wiki/Vue-%E9%9F%BF%E6%87%89%E5%BC%8F-&-%E6%9B%B4%E6%96%B0%E6%A9%9F%E5%88%B6)

* [接收api的方式](https://github.com/daniel-qa/Vue/wiki/%E6%8E%A5%E6%94%B6api%E7%9A%84%E6%96%B9%E5%BC%8F)

* [vue2調用子組件函式](https://github.com/daniel-qa/Vue/wiki/vue2%E8%AA%BF%E7%94%A8%E5%AD%90%E7%B5%84%E4%BB%B6%E5%87%BD%E5%BC%8F)

* [Vue 生命周期與 async/await](https://github.com/daniel-qa/Vue/wiki/Vue-%E7%94%9F%E5%91%BD%E5%91%A8%E6%9C%9F%E8%88%87-async-await)

* [查 vue 版本](https://github.com/daniel-qa/Vue/wiki/%E6%9F%A5vue%E7%89%88%E6%9C%AC)

* [table用法](https://github.com/daniel-qa/Vue/wiki/table%E7%94%A8%E6%B3%95)

* [Vuex](https://github.com/daniel-qa/Vue/wiki/Vuex)


* Vue 2 模板必須「只有一個根元素」，Vue 3 已經支援所謂的 Fragments（片段），也就是可以在 < template> 中寫多個平行的元素，不再需要硬包一層 div。

* **傳遞 object 的方式**

將 selectedProductData 往下傳

```
<HiTeachQuotaOverview :productData="selectedProductData" />
```

接收 productData
```
props: {
    productData: {
      type: Object,
      default: () => ({})
    }
  },
```


## vue2 特性


在 Vue 2 的 **Options API** 中：

* **響應式數據**

 響應式數據直接在  **data()** 函數中定義，返回一個對象

不需要使用 ref 或 reactive 來創建響應式變數

**Vue 2 會自動將 data() 返回的對象中的屬性轉換為響應式**

* **取得 API**

```
this.$api.serviceDriveAuth.getSchoolProduct(this.$store.state.userInfo.schoolCode).then(
  res => {
    this.productData = res
  }
)
```

**.then(res => { ... })**	等待 API 回應成功後，把結果 res 拿來做事（這裡是設定 productData）

**this.productData = res**	把從伺服器取得的資料響應式變數 productData，可直接用在畫面上綁定顯示

* **使用 prop 傳資料給子組件**

 **service 資料的傳遞方式**

從 Index.vue 到 Product.vue 的傳遞： 在 Index.vue 的模板中，可以看到 service 資料是通過 props 傳遞給 Service 組件（即 Product.vue）的：
```
<Service v-if="tabName == 'service'" :service="productData.service"></Service>
```
**productData.service** 是從 API 獲取的服務資料，**通過 :service 屬性傳遞給 Service 組件**。

在 Product.vue 中，**通過 props 接收這個 service 資料**：

```
props: {
  service: {
    type: Array,
    default: () => {
      return []
    }
  }
}
```

* **Watch 監看**

```
watch: {
  service: {
    deep: true,
    immediate: true,
    handler(n, o) {
      if (n) {
        this.formatData()
      }
    }
  }
}
```
| 屬性                | 意義                                     |
| ----------------- | -------------------------------------- |
| `service`         | 要監聽的資料欄位（可以是 props、data、computed）      |
| `deep: true`      | 深層監聽（如果 `service` 是一個物件或陣列，內部屬性改變也會觸發） |
| `immediate: true` | 立即執行 handler，一進來就觸發一次（不是等資料變動才執行）      |
| `handler(n, o)`   | 變動時的處理函式，`n` 是新值，`o` 是舊值               |


***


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

### 預設值 

* **default: () => { return {} }**

錯誤的例子

```
props: {
  productInfo: {
    type: Object,
    default: {}
  }
}
```
**這樣寫會讓 所有使用這個元件的實例共用同一個物件記憶體位址。**

正確寫法（每次都回傳新物件）：
```
default: () => {
  return {}
}
```
如果使用箭式，可以直接使用 箭號，省去 return
```
props: {
  tags: {
    type: Array,
    default: () => []
  }
}
```
這裡的 () => [] 是 一個箭頭函式（arrow function），

而因為沒有大括號 {}，所以它是 隱式 return。

它其實等同於：
```
default: () => {
  return []
}
```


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
***

## 參考

* [Composition API](https://github.com/daniel-qa/Vue/wiki/Composition-API)
