安裝
```
npm install view-design --save
```
套件版本說明

| 名稱              | npm 套件        | Vue 版本 | 備註                         |
|------------------|----------------|----------|------------------------------|
| **iView**         | `iview`        | Vue2     | 舊名稱，較老版本，最新已不維護 |
| **View Design**   | `view-design`  | Vue2     | iView 改名後的新名稱，功能一樣，維護中 |

### 全局註冊（最簡單，推薦）

在 main.js：

```
import Vue from 'vue'
import App from './App.vue'

import ViewUI from 'view-design'
import 'view-design/dist/styles/iview.css'

Vue.use(ViewUI)

new Vue({
  render: h => h(App),
}).$mount('#app')
```


局部註冊

```
<script>
import { Radio, RadioGroup } from 'view-design'

export default {
  components: {
    Radio,
    RadioGroup
  },
  data() {
    return {
      selected: ''
    }
  }
}
</script>
```
