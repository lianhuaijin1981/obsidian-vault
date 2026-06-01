# HTML PPT 常用 CSS 视觉效果速查表

以下效果适配 `frontend-slides-editable` 等工具，可直接复制代码使用，按 “质感提升 - 动效增强 - 布局排版” 分类整理，兼顾科技风、商务风与国潮风场景。

---

## 一、质感提升类（打造高级视觉层次）

### 1. 科技风毛玻璃卡片（适配深色 / 浅色背景）

css

```
.glass-card {
  background: rgba(255, 255, 255, 0.15);
  backdrop-filter: blur(12px);
  -webkit-backdrop-filter: blur(12px); /* 兼容Safari */
  border: 1px solid rgba(255, 255, 255, 0.2);
  border-radius: 16px;
  padding: 24px;
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.1);
}
```

**适用场景**：数据模块、核心观点卡片、侧边栏导航

### 2. 发光渐变按钮（悬停强化交互感）

css

```
.glow-btn {
  background: linear-gradient(135deg, #007bff, #00d4ff);
  border: none;
  border-radius: 8px;
  padding: 12px 24px;
  color: white;
  font-weight: 500;
  box-shadow: 0 0 10px rgba(0, 150, 255, 0.6);
  transition: all 0.3s ease;
}
.glow-btn:hover {
  box-shadow: 0 0 20px rgba(0, 150, 255, 0.9), 0 0 40px rgba(0, 150, 255, 0.4);
  transform: translateY(-2px);
}
```

**适用场景**：重点强调按钮、CTA 引导、演示页互动元素

### 3. 文字渐变 + 描边（突出标题 / 核心数据）

css

```
.gradient-title {
  background: linear-gradient(90deg, #2c3e50, #3498db, #8e44ad);
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
  font-size: 3rem;
  font-weight: 700;
  text-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}
.outline-text {
  color: transparent;
  -webkit-text-stroke: 1px #2c3e50;
  font-size: 2.5rem;
  font-weight: 600;
}
```

**适用场景**：封面标题、章节标题、关键数据展示

### 4. 多层阴影立体卡片（模拟 3D 质感）

css

```
.elevated-card {
  background: white;
  border-radius: 12px;
  padding: 20px;
  box-shadow: 
    0 1px 3px rgba(0,0,0,0.12), 
    0 4px 6px rgba(0,0,0,0.1), 
    0 10px 20px rgba(0,0,0,0.08);
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}
.elevated-card:hover {
  transform: translateY(-4px);
  box-shadow: 
    0 4px 6px rgba(0,0,0,0.12), 
    0 8px 12px rgba(0,0,0,0.1), 
    0 16px 30px rgba(0,0,0,0.08);
}
```

**适用场景**：内容模块、案例卡片、产品展示

---

## 二、动效增强类（实现流畅交互与转场）

### 1. 文字打字机效果（适配开场 / 重点强调）

css

```
@keyframes typing {
  from { width: 0; }
  to { width: 100%; }
}
@keyframes blink {
  50% { border-color: transparent; }
}
.typewriter {
  overflow: hidden;
  white-space: nowrap;
  border-right: 2px solid #2c3e50;
  animation: typing 3s steps(30, end), blink 0.75s step-end infinite;
  font-size: 1.5rem;
}
```

**适用场景**：开场标题、代码演示页、核心观点呈现

### 2. 平滑入场动画（淡入 + 上滑）

css

```
@keyframes fadeUp {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
.fade-in-up {
  animation: fadeUp 0.8s ease forwards;
  opacity: 0;
}
/* 多元素依次入场 */
.fade-in-up:nth-child(1) { animation-delay: 0.1s; }
.fade-in-up:nth-child(2) { animation-delay: 0.3s; }
.fade-in-up:nth-child(3) { animation-delay: 0.5s; }
```

**适用场景**：列表项、数据模块、图文混排内容

### 3. 背景渐变流动效果（科技风背景）

css

```
@keyframes gradientFlow {
  0% { background-position: 0% 50%; }
  50% { background-position: 100% 50%; }
  100% { background-position: 0% 50%; }
}
.flow-bg {
  background: linear-gradient(-45deg, #ee7752, #e73c7e, #23a6d5, #23d5ab);
  background-size: 400% 400%;
  animation: gradientFlow 15s ease infinite;
  min-height: 100vh;
}
```

**适用场景**：封面页、过渡页、无内容背景页

### 4. 3D 卡片翻转效果（产品 / 对比模块）

css

```
.flip-card {
  perspective: 1000px;
  width: 300px;
  height: 400px;
}
.flip-card-inner {
  position: relative;
  width: 100%;
  height: 100%;
  transition: transform 0.8s;
  transform-style: preserve-3d;
}
.flip-card:hover .flip-card-inner {
  transform: rotateY(180deg);
}
.flip-card-front, .flip-card-back {
  position: absolute;
  width: 100%;
  height: 100%;
  backface-visibility: hidden;
  border-radius: 16px;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 20px;
}
.flip-card-back {
  background: #2c3e50;
  color: white;
  transform: rotateY(180deg);
}
```

**适用场景**：产品介绍、对比模块、互动问答页

---

## 三、布局排版类（实现自由高效排版）

### 1. Flex 居中布局（一键居中所有元素）

css

```
.flex-center {
  display: flex;
  align-items: center;
  justify-content: center;
  min-height: 100vh;
  flex-direction: column;
  gap: 20px; /* 元素间距 */
}
```

**适用场景**：封面页、单页核心观点、数据大屏居中展示

### 2. Grid 响应式卡片布局（多列内容排版）

css

```
.grid-container {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 24px;
  padding: 20px;
}
.grid-card {
  background: white;
  border-radius: 12px;
  padding: 20px;
  box-shadow: 0 4px 12px rgba(0,0,0,0.08);
}
```

**适用场景**：多案例展示、数据卡片、功能模块列表

### 3. 自定义主题变量（一键切换 PPT 风格）

css

```
:root {
  --primary-color: #007bff;
  --secondary-color: #2c3e50;
  --accent-color: #00d4ff;
  --bg-color: #f8f9fa;
  --text-color: #333;
  --border-radius: 12px;
  --shadow: 0 4px 12px rgba(0,0,0,0.08);
}
/* 深色主题切换 */
[data-theme="dark"] {
  --bg-color: #1a1a2e;
  --text-color: #f0f0f0;
  --primary-color: #00d4ff;
}
/* 应用变量 */
.theme-btn {
  background: var(--primary-color);
  color: white;
  border-radius: var(--border-radius);
  box-shadow: var(--shadow);
}
```

**适用场景**：一键切换科技蓝 / 商务灰 / 国潮红等主题风格

---

## 四、使用小贴士（适配 frontend-slides-editable）

1. 直接在生成的 HTML 文件的 `<style>` 标签中添加以上代码，或通过编辑器的 “自定义 CSS” 功能粘贴
2. 优先使用类名（如 `.glass-card`）绑定到元素，避免直接修改全局样式
3. 动效类代码建议控制动画时长在 0.5-1.5s 之间，避免过度花哨影响演示效果
4. 主题变量可提前定义好，后续修改配色只需调整 `:root` 中的变量值，无需逐页修改

---

需要我基于你之前的跨境电商 / 路演场景，定制一套包含封面、目录、数据页、结尾页的完整 CSS 代码模板吗？