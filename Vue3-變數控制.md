# Vue3 變數控制


* **watch**
```
// 监听 inputValue 的变化
watch(
  inputValue,
  (newValue, oldValue) => {
    console.log(`Input changed from "${oldValue}" to "${newValue}"`)
    // 发送网络请求
    fetchData(newValue)
  }
)
```

* **computed** 

監聽變數

要根據 selectedPath 的值來動態調整 el-col 的 span 值。當 selectedPath 為 0 時，span 的值為 8。

```
<script setup>
import { ref, computed, watch } from 'vue';

const selectedPath = ref(0);

const computedColWidth = computed(() => {
  return selectedPath.value === 0 ? 8 : 12;
});

watch(selectedPath, (newValue, oldValue) => {
  console.log('selectedPath has changed:', newValue, oldValue);
  // 在這裡執行其他操作，例如發送網絡請求

   selectedPath.value === 0 ? 8 : 12;
});
</script>
```