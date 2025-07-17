# vu2與vue3的用法差異

## Vue 3 Setup Script 與 Vue 2 的主要差異

### 1. 組件定義方式

* **Vue 2 (選項式 API)**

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
* **Vue 3 (組合式 API + <script setup>)**

```
<script setup>
import { ref } from 'vue'

const count = ref(0)
const increment = () => {
  count.value++
}
</script>
```