# ElMessage

[#](https://element-plus.org/en-US/component/message)

* **ElMessage 主要用于简单的提示消息，如成功、错误、警告等，通常是短暂的、不需要用户交互的通知。**

* **ElMessage 會自动关闭的，除非设置为手动关闭。**


```
ElMessage({
    message: `已加入 ${school.name}`,  // 显示的提示信息，动态插入 school.name
    type: "success",  // 消息类型为 "success"，表示成功
});
```


* **ElMessage 可以设置消息类型**

**success、error、warning、持续时间、位置等，给开发者提供了更多的控制**。