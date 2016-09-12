## 使用方法
官方文档：[ChartJS](http://www.chartjs.org/docs/)

### 实列
```javascript
<script type="text/javascript">
$(function(){
    // 加载插件
    $.webmis.inc({files:[
        $webmis_plugin+'chart/Chart.min.js'
    ]});
    // 数据
    var data = {
        labels: ["January", "February", "March", "April", "May", "June", "July"],
        datasets: [
            {
                label: "My First dataset",
                backgroundColor: "rgba(151,187,205,0.2)",
                borderColor: "rgba(151,187,205,1)",
                borderWidth: 2,
                data: [28, 48, 40, 19, 86, 27, 90]
            },
            {
                label: "My Second dataset",
                backgroundColor: "rgba(220,220,220,0.2)",
                borderColor: "rgba(220,220,220,1)",
                borderWidth: 2,
                data: [65, 59, 80, 81, 56, 55, 40]
            }
        ]
    };
    var ctx = $("#myChart");
    var myNewChart = new Chart(ctx,{type: 'line',data:data});
});
</script>
```