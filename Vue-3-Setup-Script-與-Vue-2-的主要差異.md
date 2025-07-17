# Vue 3 Setup Script 與 Vue 2 的主要差異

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

2. 響應式數據
Vue 2
javascript
data() {
  return {
    message: 'Hello',
    user: {
      name: 'John',
      age: 30
    }
  }
}
Vue 3
vue
<script setup>
import { ref, reactive } from 'vue'

const message = ref('Hello')
const user = reactive({
  name: 'John',
  age: 30
})
</script>