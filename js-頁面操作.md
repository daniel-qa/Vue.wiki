# js 頁面操作

## [時間等待](https://github.com/daniel-qa/Vue/wiki/js-%E6%99%82%E9%96%93%E7%AD%89%E5%BE%85)

## 重整頁面（例如重新加載整個應用程序）

* **1 . 使用 window.location.reload()**
```
<script setup>
function reloadPage() {
  window.location.reload();
}
</script>
```