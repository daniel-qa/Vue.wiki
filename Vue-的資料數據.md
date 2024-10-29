# Vue 的資料數據


在 JavaScript 中，特别是使用 Vue.js 的 ref 和响应式对象时，数据的类型通常是在赋值时动态决定的，而不是事先声明的。
这种灵活性**允许你根据后续的数据输入来自动调整数据类型**


* 使用範例

```
let constructorData = ref({
  basic: {
    title: '',
    content: '',
    // type: 0,
    skipstate: false,
    skipUrl: '',
    callbackstate: false,
    callbackFn: '2',
  },
  receivedata: {
    area: [],
    school: [],
    personage: [],
    batchPersonage: []
  },
  receiveType: 'hita5',
  source: '',
  systemType:'',
  timeType: 'immediately',      // immediately or preordered
  time: 0,
})


<div class="receivetype-select">
  <el-radio-group v-model="constructorData.receiveType">
    <el-radio label="hita5" />
    <el-radio label="HiTeach" disabled />
    <el-radio label="IES" disabled />
  </el-radio-group>
</div>
```

* 数据类型总结：
```
字符串：title, content, skipUrl, callbackFn, receiveType, source, systemType, timeType
布尔值：skipstate, callbackstate
数组：area, school, personage, batchPersonage
数字：time
```