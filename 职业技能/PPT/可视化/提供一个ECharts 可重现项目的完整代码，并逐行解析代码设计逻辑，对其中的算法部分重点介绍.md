# ECharts 完整可重现项目 + 逐行解析 + 算法核心讲解

我为你准备一个**最实用、可直接运行**的 ECharts 项目：**企业月度销售数据可视化看板**（折线图 + 柱状图组合图表）。

这个项目包含：**数据生成算法、数据统计算法、数据格式化算法** 三大核心算法，代码复制即可在浏览器运行，无任何依赖。

## 一、完整可运行代码

新建 `.html` 后缀文件，复制以下全部代码，直接用浏览器打开就能看到效果：

html

预览

```
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ECharts 销售数据可视化</title>
    <!-- 引入ECharts官方CDN，无需本地安装 -->
    <script src="https://cdn.jsdelivr.net/npm/echarts@5.4.3/dist/echarts.min.js"></script>
    <style>
        /* 为图表容器设置固定宽高（ECharts必须要求） */
        #main {
            width: 1200px;
            height: 600px;
            margin: 50px auto;
            border: 1px solid #eee;
        }
    </style>
</head>
<body>
    <!-- ECharts渲染的DOM容器 -->
    <div id="main"></div>

    <script>
        // ===================== 1. 基础数据定义 =====================
        // 月份数组：图表X轴数据
        const months = ['1月', '2月', '3月', '4月', '5月', '6月', '7月', '8月', '9月', '10月', '11月', '12月'];
        
        // ===================== 2. 核心算法1：模拟业务数据生成算法 =====================
        /**
         * 生成指定范围的随机整数（模拟真实销售波动数据）
         * @param {number} min - 最小值
         * @param {number} max - 最大值
         * @returns {number} 随机整数
         */
        function getRandomData(min, max) {
            return Math.floor(Math.random() * (max - min + 1)) + min;
        }
        // 生成年度销量数据（单位：件）
        const salesVolume = months.map(() => getRandomData(500, 2000));
        // 生成年度销售额数据（单位：万元）
        const salesAmount = months.map(() => getRandomData(20, 150));

        // ===================== 3. 核心算法2：数据统计分析算法 =====================
        /**
         * 计算数组的 总和、平均值、最大值、最小值
         * @param {number[]} arr - 数值数组
         * @returns {object} 统计结果
         */
        function calculateStats(arr) {
            // 初始化统计值
            let sum = 0;
            let max = arr[0];
            let min = arr[0];
            // 遍历算法：循环计算所有统计指标
            for (let i = 0; i < arr.length; i++) {
                sum += arr[i]; // 累加求和
                if (arr[i] > max) max = arr[i]; // 更新最大值
                if (arr[i] < min) min = arr[i]; // 更新最小值
            }
            // 计算平均值，保留2位小数
            const avg = (sum / arr.length).toFixed(2);
            return { sum, avg, max, min };
        }
        // 计算销量、销售额的统计数据
        const volumeStats = calculateStats(salesVolume);
        const amountStats = calculateStats(salesAmount);

        // ===================== 4. 核心算法3：数据格式化算法 =====================
        /**
         *  tooltip数据格式化：为数值添加单位
         * @param {string} type - 数据类型（销量/销售额）
         * @param {number} value - 原始数值
         * @returns {string} 格式化后的文本
         */
        function formatTooltip(type, value) {
            return type === '销量' ? `${value} 件` : `${value} 万元`;
        }

        // ===================== 5. ECharts初始化 =====================
        // 获取DOM容器
        const chartDom = document.getElementById('main');
        // 初始化ECharts实例
        const myChart = echarts.init(chartDom);

        // ===================== 6. 图表配置项 =====================
        const option = {
            // 图表标题
            title: {
                text: '2024年度销售数据可视化看板',
                left: 'center',
                textStyle: { fontSize: 20 }
            },
            // 鼠标悬浮提示框
            tooltip: {
                trigger: 'axis', // 坐标轴触发
                formatter: function(params) { // 调用格式化算法
                    let result = params[0].axisValue + '<br/>';
                    params.forEach(item => {
                        result += `${item.seriesName}：${formatTooltip(item.seriesName, item.data)}<br/>`;
                    });
                    return result;
                }
            },
            // 图例
            legend: {
                data: ['销量', '销售额'],
                bottom: 10
            },
            // X轴配置
            xAxis: {
                type: 'category',
                data: months // 绑定月份数据
            },
            // Y轴双轴配置（左侧销量，右侧销售额）
            yAxis: [
                { type: 'value', name: '销量(件)', axisLabel: { formatter: '{value}' } },
                { type: 'value', name: '销售额(万元)', axisLabel: { formatter: '{value}' } }
            ],
            // 图表系列数据（核心渲染数据）
            series: [
                {
                    name: '销量',
                    type: 'bar', // 柱状图
                    yAxisIndex: 0, // 绑定左侧Y轴
                    data: salesVolume, // 绑定算法生成的销量数据
                    itemStyle: { color: '#5470c6' }
                },
                {
                    name: '销售额',
                    type: 'line', // 折线图
                    yAxisIndex: 1, // 绑定右侧Y轴
                    data: salesAmount, // 绑定算法生成的销售额数据
                    itemStyle: { color: '#ee6666' },
                    lineStyle: { width: 3 }
                }
            ]
        };

        // ===================== 7. 渲染图表 =====================
        myChart.setOption(option);
        // 窗口大小变化时自适应图表
        window.addEventListener('resize', () => myChart.resize());
    </script>
</body>
</html>
```

---

## 二、逐行代码设计逻辑解析

我将代码分为 **7 大模块**，逐行讲解设计思路，**算法模块单独重点拆解**。

### 模块 1：HTML 基础结构（第 1-9 行）

html

预览

```
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ECharts 销售数据可视化</title>
```

- 设计逻辑：标准 HTML5 文档声明，定义字符集、响应式视口、页面标题，保证浏览器兼容性。

### 模块 2：引入 ECharts 依赖（第 11 行）

html

预览

```
<script src="https://cdn.jsdelivr.net/npm/echarts@5.4.3/dist/echarts.min.js"></script>
```

- 设计逻辑：使用**官方 CDN**引入 ECharts，无需本地下载安装，开箱即用，保证项目可重现。

### 模块 3：图表容器样式（第 12-18 行）

css

```
#main {
    width: 1200px;
    height: 600px;
    margin: 50px auto;
    border: 1px solid #eee;
}
```

- 设计逻辑：**ECharts 强制要求容器必须有固定宽高**，否则无法渲染；居中布局提升美观度。

### 模块 4：DOM 容器（第 22 行）

html

预览

```
<div id="main"></div>
```

- 设计逻辑：ECharts 的渲染载体，所有图表都会绘制在这个 div 内。

---

## 三、核心算法重点讲解（项目灵魂）

ECharts 本身是**可视化渲染库**，业务价值完全依赖**数据处理算法**，本项目包含 3 个工业级常用算法：

### 算法 1：随机数据生成算法（模拟真实业务数据）

javascript

运行

```
function getRandomData(min, max) {
    return Math.floor(Math.random() * (max - min + 1)) + min;
}
const salesVolume = months.map(() => getRandomData(500, 2000));
const salesAmount = months.map(() => getRandomData(20, 150));
```

#### 算法逻辑（逐行）：

1. `Math.random()`：生成 `0~1` 的随机小数
2. `(max - min + 1)`：扩大随机数范围到指定区间
3. `Math.floor()`：向下取整，转为整数
4. `+ min`：偏移数值，保证最小值为`min`
5. `map()`：遍历月份数组，为每个月生成一条数据

#### 算法用途：

模拟企业真实的**波动销售数据**，替代后端接口返回的数据，是前端可视化必备的测试算法。

---

### 算法 2：数据统计分析算法（核心业务算法）

javascript

运行

```
function calculateStats(arr) {
    let sum = 0;
    let max = arr[0];
    let min = arr[0];
    for (let i = 0; i < arr.length; i++) {
        sum += arr[i];
        if (arr[i] > max) max = arr[i];
        if (arr[i] < min) min = arr[i];
    }
    const avg = (sum / arr.length).toFixed(2);
    return { sum, avg, max, min };
}
```

#### 算法核心：**单循环遍历统计法**（时间复杂度 O (n)，最优效率）

#### 算法步骤：

1. **初始化变量**：总和`sum=0`，最大 / 最小值默认取数组第一个元素
2. **遍历数组**：仅循环 1 次，同时完成**求和、找最大值、找最小值**
3. **计算平均值**：总和 ÷ 数据长度，保留 2 位小数
4. **返回结果**：输出 4 个核心统计指标

#### 算法优势：

- 只循环 1 次，性能远超「分别循环求和 / 找最大 / 找最小」（O (3n)）
- 企业可视化中**必用算法**：用于计算同比、环比、平均值、极值等指标

---

### 算法 3：Tooltip 数据格式化算法

javascript

运行

```
function formatTooltip(type, value) {
    return type === '销量' ? `${value} 件` : `${value} 万元`;
}
```

#### 算法逻辑：

- 条件判断数据类型，为数值**自动匹配单位**
- 解决 ECharts 默认提示框无单位、可读性差的问题

#### 算法用途：

可视化交互优化，是前端数据展示的标准格式化方案。

---

## 四、ECharts 渲染逻辑解析（非算法，基础必备）

### 模块 5：初始化 ECharts 实例

javascript

运行

```
const chartDom = document.getElementById('main');
const myChart = echarts.init(chartDom);
```

- 设计逻辑：获取 DOM 容器 → 初始化 ECharts 实例，一个容器对应一个实例。

### 模块 6：图表配置项`option`

这是 ECharts 的核心配置，所有图表样式、数据都在这里定义：

1. `title`：图表标题，居中显示
2. `tooltip`：鼠标悬浮提示框，调用**格式化算法**
3. `xAxis`：类目轴，绑定月份数据
4. `yAxis`：**双 Y 轴设计**（左侧销量、右侧销售额），解决数值量级差异问题
5. `series`：渲染数据
    
    - 柱状图：展示销量
    - 折线图：展示销售额
    - 绑定算法生成的模拟数据
    

### 模块 7：渲染与自适应

javascript

运行

```
myChart.setOption(option);
window.addEventListener('resize', () => myChart.resize());
```

- 设计逻辑：将配置项注入实例 → 渲染图表；监听窗口变化，自动适配尺寸。

---

## 总结

1. **可重现性**：代码无本地依赖，复制即可运行，是标准的 ECharts 最小可用项目
2. **设计逻辑**：`数据定义 → 算法处理 → 可视化渲染`，是企业可视化的标准流程
3. **核心算法**（重点掌握）：
    
    - ✅ 随机数据生成：模拟业务数据
    - ✅ 单循环统计算法：高性能计算指标（面试常考）
    - ✅ 数据格式化：优化可视化交互
    
4. **ECharts 核心**：配置项`option` + 数据驱动渲染，所有样式 / 功能都通过配置实现