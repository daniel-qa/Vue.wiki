# Vue2 與 Vue3 主要用法差異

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