## 1. 架构设计

```mermaid
graph TD
    A["浏览器端"] --> B["HTML5 页面结构"]
    A --> C["CSS3 样式与动画"]
    A --> D["JavaScript 业务逻辑"]
    D --> E["日出日落计算算法"]
    D --> F["Geolocation API"]
    D --> G["Canvas 2D 绘图"]
    D --> H["日期时间处理"]
    
    style A fill:#f9f,stroke:#333
    style E fill:#9f9,stroke:#333
    style G fill:#99f,stroke:#333
```

## 2. 技术描述

- **前端技术栈**：纯 HTML5 + CSS3 + 原生 JavaScript（ES6+）
- **构建工具**：无需构建工具，单文件直接运行
- **核心算法**：基于太阳位置计算公式实现日出日落时间计算
- **浏览器API**：
  - Geolocation API - 获取用户当前位置
  - Canvas 2D API - 绘制昼夜可视化图表
  - Date API - 日期时间处理

## 3. 项目结构

```
/
├── index.html          # 主页面（包含HTML、CSS、JS）
└── .trae/documents/
    ├── prd.md          # 产品需求文档
    └── tech-arch.md    # 技术架构文档
```

## 4. 核心算法说明

### 4.1 日出日落计算算法

使用标准的太阳位置计算方法，基于以下参数：
- 儒略日计算
- 太阳黄经计算
- 太阳赤纬计算
- 时角计算
- 大气折射校正

### 4.2 核心函数定义

```javascript
// 计算日出日落时间
function calculateSunTimes(lat, lon, date) {
  // 返回: { sunrise: Date, sunset: Date, solarNoon: Date, dayLength: number }
}

// 绘制昼夜圆弧图
function drawDayNightArc(canvas, dayLengthPercent) {
  // dayLengthPercent: 0-1 之间的小数
}

// 格式化时长为"X小时Y分钟"
function formatDuration(minutes) {
  // 返回格式化字符串
}

// 获取周数据（前后7天）
function getWeekData(lat, lon, baseDate) {
  // 返回7天的日出日落数据数组
}
```

## 5. Canvas 可视化设计

### 5.1 绘制参数

- 画布尺寸：300x300px（可自适应）
- 圆心：画布中心
- 外圆半径：120px
- 内圆半径：90px（环形宽度30px）
- 起始角度：-Math.PI/2（12点钟方向）

### 5.2 颜色方案

- 白昼圆弧：#FFD700（金黄色）渐变到 #FFA500（橙色）
- 黑夜圆弧：#1a1a4e（深蓝色）渐变到 #0d0d2b（深靛蓝）
- 中心区域：半透明白色或渐变色

## 6. 性能优化

- 计算结果缓存，避免重复计算
- Canvas使用requestAnimationFrame进行平滑动画
- 事件防抖处理（输入框延迟计算）
