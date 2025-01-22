# js 頁面操作

## 時間等待

```
 // 等訊息顯示完成
 setTimeout(() => console.log("3 秒已過去，執行操作"), 3000);
```
## 重整頁面（例如重新加載整個應用程序）

* **1 . 使用 window.location.reload()**
```
<script setup>
function reloadPage() {
  window.location.reload();
}
</script>
```