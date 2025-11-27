
* **切分上下區塊**

下方佔20%，上面佔80%

```
<template>
  <!-- 預設佔滿 100vh 可視高度 -->
  <div style="height: 100vh; display: flex; flex-direction: column;">
    <!-- 上面 80%：彈性填滿 -->
    <div style="flex: 1; background: #f5f7fa;">
    	        上面區塊（彈性放大）    
    </div>
    
    <!-- 下面固定 20% 高度 -->
    <div style="height: 20%; background: #e0e0e0;">
    		下面區塊（固定 20% 高度）                    
    </div>
  </div>
</template>
```