[#](https://echarts.apache.org/handbook/zh/get-started/)



* 範例

```
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8" />
    <title>Vue2 + ECharts 簡單示例</title>
    <!-- Vue 2 CDN -->
    <script src="https://cdn.jsdelivr.net/npm/vue@2/dist/vue.js"></script>
    <!-- ECharts CDN -->
    <script src="https://cdn.jsdelivr.net/npm/echarts/dist/echarts.min.js"></script>
  </head>
  <body>
    <div id="app">
      <!-- 圖表容器 -->
      <div id="chart" style="width: 600px; height: 400px;"></div>
    </div>

    <script>
      new Vue({
        el: "#app",
        mounted() {
          // 1️⃣ 初始化圖表
          var myChart = echarts.init(document.getElementById("chart"));

          // 2️⃣ 設定資料與配置
          var option = {
            title: { text: "簡易柱狀圖 (Vue2)" },
            tooltip: {},
            legend: { data: ["銷量"] },
            xAxis: { data: ["衬衫", "毛衣", "雪纺衫", "裤子", "高跟鞋", "襪子"] },
            yAxis: {},
            series: [
              {
                name: "銷量",
                type: "bar",
                data: [5, 20, 36, 10, 10, 20],
              },
            ],
          };

          // 3️⃣ 渲染圖表
          myChart.setOption(option);

          // 4️⃣ 監聽視窗縮放，自動調整圖表大小
          window.addEventListener("resize", () => {
            myChart.resize();
          });
        },
      });
    </script>
  </body>
</html>
```