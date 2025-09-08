Vue2 原型鍊方法

**Vue.prototype** 指向 Vue 實例的原型

**所有 Vue 組件都會沿著這個原型鏈尋找 $mindMapInfo**

沒寫 Vue.prototype → 這個屬性就只存在單一物件或單一組件，無法全局共享


```
 Vue.prototype.$mindMapInfo = this

this.$mindMapInfo.變數或method 

vue2超實用
```


你可以透過修改 Vue.prototype 來為所有 Vue 實例新增全域方法或屬性。這在開發插件或新增一些常用工具方法時非常有用。

```
// 範例：新增一個全域的工具方法
Vue.prototype.$myGlobalMethod = function (text) {
  console.log('這是一個全域方法：', text);
};

const app = new Vue({
  el: '#app',
  mounted() {
    // 這裡可以直接使用 $myGlobalMethod
    this.$myGlobalMethod('透過原型鍊輕鬆使用！');
  }
});
```
這樣一來，**所有由 new Vue() 創建的實例都能直接存取 this.$myGlobalMethod，而不需要在每個元件中單獨引入或定義。**

總結來說，Vue 2 的原型鍊機制是它實現核心功能的重要基石，它讓所有元件實例都能繼承並共用 Vue 的核心功能，同時也提供了一個方便的擴展點。