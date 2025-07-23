# Composition API

* 在 Vue 2.7 版本
 
 Vue 2.7 版本（您目前使用的版本, 也是 vue2 最後版本）已經將 Composition API 直接整合到核心庫中，所以不需要再安裝額外的 @vue/composition-api 套件。您可以直接從 Vue 中引入這些功能：

* defineProps / defineEmits：用於 script setup 中定義 props 和 emits。

* onMounted, onUnmounted：替代 Vue 2 的 mounted, destroyed。