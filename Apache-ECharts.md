[#](https://echarts.apache.org/handbook/zh/get-started/)



* 範例

```
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8" />
    <title>簡易 ECharts 示例</title>
    <!-- 直接使用 CDN 引入最新的 ECharts -->
    <script src="https://cdn.jsdelivr.net/npm/echarts/dist/echarts.min.js"></script>
  </head>

  <body>
    <!-- 這個 div 會成為圖表容器，一定要定義寬高 -->
    <div id="main" style="width: 600px; height: 400px;"></div>

    <script>
      // 1️⃣ 初始化 ECharts 實例
      var myChart = echarts.init(document.getElementById("main"));

      // 2️⃣ 設定圖表配置與資料
      var option = {
        title: {
          text: "簡易柱狀圖",
        },
        tooltip: {},
        legend: {
          data: ["銷量"],
        },
        xAxis: {
          data: ["衬衫", "毛衣", "雪纺衫", "裤子", "高跟鞋", "襪子"],
        },
        yAxis: {},
        series: [
          {
            name: "銷量",
            type: "bar",         // 📊 柱狀圖
            data: [5, 20, 36, 10, 10, 20],
          },
        ],
      };

      // 3️⃣ 把配置「畫」出來
      myChart.setOption(option);
    </script>
  </body>
</html>
```