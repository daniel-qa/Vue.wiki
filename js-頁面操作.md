# js 頁面操作

## 重整頁面（例如重新加載整個應用程序）

* **1 . 使用 window.location.reload()**
```
<script setup>
function reloadPage() {
  window.location.reload();
}
</script>
```