# index.vue 執行順序

在这段 Vue 3 代码中，执行顺序可以分为几个主要步骤。以下是大致的执行顺序：

## 组件初始化：

组件被创建时，**<template> 中的内容会被解析和渲染**。

**script setup 中的代码会被执行**。

## 导入和引用：

导入所需的 Vue 函数、Element Plus 组件、路由和 Vuex 存储等。

**获取当前组件实例 getCurrentInstance()**。

## 响应式状态定义：

使用 ref 和 reactive 定义响应式状态，如 transmitModel、searchvalue、searchRecordsArr 等。
从 Vuex 存储中获取初始数据（如 transmitUser）。


## 提供依赖：

**provide('transmitShow', transmitModel.value) 将 transmitModel 提供给子组件**。


## 组件的生命周期：

任何 watch 监听器或计算属性（如果有）将被初始化。
**mounted** 钩子（如果定义了）会在组件挂载后被调用。

## 用户交互：

用户与 UI 进行交互，例如输入搜索内容、切换标签等。
根据用户输入触发 seachSole() 方法。

## 搜索功能：

在 seachSole 方法中，进行搜索逻辑，包括格式化输入、发起 API 请求、处理返回的数据等。
数据更新与渲染：

搜索结果更新后，响应式数据会导致视图重新渲染。

## 记录管理：

用户的搜索记录被管理和存储到 localStorage。

## 组件的切换：

根据 pageShow 状态的变化，在不同的视图之间切换。
每个步骤中的函数调用和响应式数据的变化都会触发 Vue 的重新渲染机制，从而更新 UI。