[#](https://echarts.apache.org/handbook/zh/get-started/)



* 範例

```
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8" />
    <title>Vue2 + ECharts 簡易示例</title>
    <!-- Vue 2 CDN -->
    <script src="https://cdn.jsdelivr.net/npm/vue@2/dist/vue.js"></script>
    <!-- ECharts CDN -->
    <script src="https://cdn.jsdelivr.net/npm/echarts/dist/echarts.min.js"></script>
    <style>
      /* 容器位置與大小控制圖表 */
      #chart {
        width: 500px;
        height: 300px;
        position: absolute;  /* 可以自由定位 */
        top: 50px;
        left: 100px;
        border: 1px solid #ccc; /* 可選，方便看容器位置 */
      }
    </style>
  </head>
  <body>
    <div id="app">
      <div id="chart"></div> <!-- 圖表容器 -->
    </div>

    <script>
      new Vue({
        el: '#app',
        mounted() {
          // 1️⃣ 初始化圖表
          var myChart = echarts.init(document.getElementById('chart'));

          // 2️⃣ 設定資料與配置
          var option = {
            title: { text: '精簡柱狀圖' },
            tooltip: {},
            xAxis: { data: ['A','B','C','D'] },
            yAxis: {},
            series: [{ name:'數量', type:'bar', data:[10, 20, 30, 15] }]
          };

          // 3️⃣ 渲染圖表
          myChart.setOption(option);

          // 4️⃣ 視窗縮放自動調整圖表
          window.addEventListener('resize', () => myChart.resize());
        }
      });
    </script>
  </body>
</html>
```

掛載方式：CDN <script src="echarts.min.js"> → 全域 echarts。

容器控制位置：<div id="chart"> + CSS (position, top, left)。

初始化圖表：echarts.init(container) → 回傳圖表實例。

設定資料：setOption(option) → 畫出圖表。

自動調整：resize() → 配合 window.resize。