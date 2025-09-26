# Vuex


* **Vuex 的 commit() 語法**：

```
this.$store.commit( mutationType, payload )
```

**mutationType**：要呼叫的 mutation 名稱（字串）

**payload（可選）**：傳給 mutation 的資料（可以是物件、字串、數字…）

ex:

```
this.$store.commit('user/updTeacher', this.updTeachers)
```

| 部分 | 意思 | 說明 |
|------|------|------|
| this.$store |  Vuex store 物件 | Vue 元件內部自動可用，用來呼叫 **state、getter、mutation、action** |
| .commit() | 呼叫 mutation 的方法 | 用來「**同步修改 state**」的唯一推薦方式 |
| 'user/updTeacher' | ✅ mutationType：「模組名/方法名」 | 表示你要執行 **user 模組裡的 updTeacher 這個 mutation** |
| this.updTeachers | ✅ payload：傳遞資料 | 傳給 updTeacher 的參數（通常是要更新的老師資料） |


* updTeacher 的 muation

```
updTeacher(state, teachers) {
    if (teachers && teachers.length) {
        teachers.forEach((item) => {
            let index = state.teachers.findIndex(t => t.id == item.id)
            debugger
            if (index > -1) {
                state.teachers.splice(index, 1, item)
            }
        })
    }
}
```
🔹 參數說明

**state** :  mutation 第1個參數永遠是 state, 是自動傳入的該模組（或全域 store）的 state。

**teachers** :commit 時你傳入的 payload

***

* **版本概念**

Vue 2 + Vuex 3 , Vue 3 + Vuex 4

**Vuex 提供了資料抽象隔離，和 API 操作的抽象，使組件可以專注於 UI 邏輯，而不需要關心資料如何獲取和更新。**

p.s  Vuex 是在 src/stroe 資料夾下, /src/api 是純粹的 API 呼叫，不涉及狀態管理

***
* **ex**
```
this.$store.dispatch('user/getSchoolTeacher')
```

**this.$store** 指的是  **ClientApp\src\store** 資料夾

**user** 代表的是 **user.js**, 位於  **\\ClientApp\src\store\module\user.js** 


**getSchoolTeacher** 則是實際使用的 function 名稱

**在 store 的 module 下面的 user.js 的 user 是要引用的名稱( 在 getSchoolTeacher 函式前的前綴)**

***

* Vuex Store 使用範例

先用 computed 的 mapGetters 從 Vuex store 中取得資料，同樣在 computed，用陣列組組成所需要資料

```
computed: {
  ...mapGetters({
    teacherJoin: 'user/getTeacherJoined',  // 取得已加入此學校的使用者
```

```
computed: {
 teachers() {
   let data = []
   data.push(...this.teacherJoin)
```


***

### action

**Vuex 的設計裡，action 最後還是要靠 commit mutation 來更新 state，這是核心規則**

action 可以做異步、邏輯運算、API 請求等，但不能直接改 state

***


* [Vuex 目錄結構](https://github.com/daniel-qa/Vue/wiki/Vuex-%E7%9B%AE%E9%8C%84%E7%B5%90%E6%A7%8B)

***
* 什麼是 Vuex？

Vuex 是專為 Vue.js 應用程式設計的狀態管理库。
**提供了一個集中式的儲存(store)來管理應用程式的所有组件的狀態**
，並以一種可預測的方式發出狀態更新。

簡單來說，**Vuex 就是一個存放應用程式所有狀態的容器，並且具備一套完整的機制來管理狀態的變更**。

* 為什麼需要 Vuex？

**狀態集中管理**： 所有组件的狀態都存放在一個地方，方便管理和追踪。

**狀態變更可追蹤**： 狀態的變更只能**通過 mutations** 進行，**確保狀態變更的可預測性**。

**複雜應用狀態管理**： **對於大型應用，Vuex 可以有效地管理複雜的應用狀態**。

## Vuex 的核心概念

| 概念      | 描述                                                                         |
|-----------|------------------------------------------------------------------------------|
| **State**     | 就是**資料**。                                                  |
| **Mutations** | 這是唯一可以**改變 state 的方法**，並且**必須是同步的**。                          |
| **Actions**   | Actions 可以包含任意**異步操作**，並最終**通過 commit mutation 來更新 state**。    |
| **Getters**   | 可以從 state 中衍生出一些**計算屬性**，方便組件使用。                          |
| **Modules**   | **將 Vuex store 拆分成更小的、可管理的模組**。                                 |


* [Getters 和 mapGetters](https://github.com/daniel-qa/Vue/wiki/Getters-%E5%92%8C-mapGetters)

* **Mutation 是什麼？**

在 Vuex 中，mutation 是唯一可以「同步地」修改 state 的方式。

就像是你要改資料庫裡的值，一定要透過「表單」來送出，不可以直接偷改欄位 😏。

* 基本語法
```
mutations: {
  setUserName(state, newName) {
    state.userName = newName;
  }
}
```

用法（元件中觸發）：

```
this.$store.commit('setUserName', '小明');
```

* state 是哪來的？

當你**建立一個 Vuex store**，通常會這樣寫：

```
const store = new Vuex.Store({
  state: {
    userName: '小明',
    age: 30
  },
  mutations: {
    updateName(state, newName) {
      // 這裡的 state 指的就是上面那個 state
      state.userName = newName;
    }
  }
});
```

**當 mutation 被呼叫時，Vuex 會自動把這個 state 傳進去，讓你可以直接對它做操作！**


* [**getters 和 mapGetters 寫法**]()


## Vuex 的基本使用範例

```
import Vue from 'vue'
import Vuex from 'vuex'

Vue.use(Vuex)

const store = new Vuex.Store({
  state: {
    count: 0
  },
  mutations: {
    increment (state) {
      state.count++
    }
  }
})

new Vue({
  store,
  template: `
    <div>
      <p>You clicked button {{ count }} times.</p>
      <button @click="increment">+</button>
    </div>
  `,
  computed: {
    count () {
      return this.$store.state.count
    }
  },
  methods: {
    increment () {
      this.$store.commit('increment')
    }
  }
})
```
### 說明

* 在 Vue 组件中，有一个 computed 属性定义了一个计算属性 count：

```
computed: {
  count () {
    return this.$store.state.count
  }
}
```
这个计算属性从 Vuex Store 的 state 中获取 count 的值。每当 state.count 发生变化时，computed 属性会自动更新，触发视图的重新渲染。


* uex Store 的 mutations

当用户点击按钮时，increment 方法被调用：

```
methods: {
  increment () {
    this.$store.commit('increment')
  }
}
```
在这个方法中，调用了 **this.$store.commit('increment')，这会触发 Vuex Store 中的 increment mutation**：

```
mutations: {
  increment (state) {
    state.count++
  }
}
```

**在这个 mutation 中，state.count 的值增加 1**。

* 更新和传递值

**当 count 的值通过 mutation 更新后，Vue 的响应式系统会自动检测到这个变化。由于 count 是在 computed 属性中引用的，Vue 会重新计算这个值，并更新视图**。

***

## 基本範例

* 建立 store:

```
// store.js
import { createStore } from 'vuex';

const store = createStore({
  state: {
    count: 0
  },
  getters: {
    getCount(state) {
      return state.count;
    }
  },
  mutations: {
    increment(state) {
      state.count++;
    },
    decrement(state) {
      state.count--;
    }
  },
  actions: {
    increment({ commit }) {
      commit('increment');
    },
    decrement({ commit }) {
      commit('decrement');
    }
  }
});

export default store;
```

* 在 Vue 應用中使用 Vuex:

```
// main.js
import { createApp } from 'vue';
import App from './App.vue';
import store from './store';

const app = createApp(App);
app.use(store);
app.mount('#app');
```

* 在組件中使用 Vuex:

vue
```
<template>
  <div>
    <p>Count: {{ count }}</p>
    <button @click="increment">Increment</button>
    <button @click="decrement">Decrement</button>
  </div>
</template>

<script>
import { mapState, mapActions } from 'vuex';

export default {
  computed: {
    ...mapState(['count'])
  },
  methods: {
    ...mapActions(['increment', 'decrement'])
  }
};
</script>
```