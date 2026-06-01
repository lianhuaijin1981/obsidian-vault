我直接给你 **一套完整、成套、可直接落地的【跨境电商 AI 工具链・企业级 PPT CSS 视觉模板】**

完全对齐你正在做的：AI 跨境全链路、独立站、TikTok、AI 漫剧电商、自动化获客、海外 SaaS 项目风格。

风格定位：**华为科技极简蓝黑、高级商务、轻 3D、微光质感、数据可视化风**

适配：路演、招商、客户演示、项目汇报、GitHub 项目主页展示、企业官网 PPT。

我一次性给你 **全套全局 CSS + 所有页面专用样式（封面、目录、痛点、方案、架构、流程图、数据页、收尾页）**，你可以直接导入你的 slides 生成器成套使用。

# 跨境 AI 全链路工具链｜企业级成套 PPT 视觉 CSS 模板

## 整体风格规范（适配你的项目定位）

- 主色调：深海科技蓝 #007BFF、深空黑 #0A0A12、微光青 #36CFFB
- 辅助色：数据绿 #22C55E、警示橙 #F97316、灰白系层级文本
- 视觉基调：极简科技、低饱和、微光渐变、毛玻璃轻质感、弱 3D 立体
- 适配场景：跨境 AI 工具链、独立站自动化、TikTok / 漫剧电商、海外 SaaS 路演、政企汇报、项目复盘

## 一、全局基础样式（统一整套 PPT 字体、配色、布局、动效）

css

```
:root {
  --color-bg-dark: #0A0A12;
  --color-bg-card: rgba(25, 28, 40, 0.8);
  --color-primary: #007BFF;
  --color-light-blue: #36CFFB;
  --color-success: #22C55E;
  --color-warning: #F97316;
  --color-text-main: #F5F7FA;
  --color-text-sub: #B0B8C4;
  --color-border-light: rgba(255, 255, 255, 0.1);
  --shadow-glow: 0 0 25px rgba(0, 123, 255, 0.25);
  --shadow-card: 0 8px 32px rgba(0, 0, 0, 0.2);
  --radius-md: 12px;
  --radius-lg: 20px;
}

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  background: var(--color-bg-dark);
  color: var(--color-text-main);
  font-family: "Inter", "PingFang SC", "Microsoft Yahei", sans-serif;
  line-height: 1.7;
}

/* 全局渐入动画 */
.fade-up {
  opacity: 0;
  transform: translateY(24px);
  animation: fadeUp 0.7s ease-out forwards;
}
@keyframes fadeUp {
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* 延迟序列动画（多元素依次入场） */
.delay-1 { animation-delay: 0.15s; }
.delay-2 { animation-delay: 0.3s; }
.delay-3 { animation-delay: 0.45s; }
.delay-4 { animation-delay: 0.6s; }
```

## 二、封面页专属样式（项目主视觉・科技流动感）

适配：跨境 AI 工具链项目首页、路演首页、项目官宣页

css

```
.page-cover {
  width: 100%;
  height: 100vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  text-align: center;
  background: linear-gradient(135deg, #050508 0%, #0A101F 50%, #050508 100%);
  position: relative;
  overflow: hidden;
}

/* 背景微光流动 */
.page-cover::before {
  content: "";
  position: absolute;
  width: 120%;
  height: 120%;
  background: radial-gradient(circle at 50% 50%, rgba(0,123,255,0.12), transparent 60%);
  animation: bgFlow 12s ease-in-out infinite alternate;
}
@keyframes bgFlow {
  0% { transform: translate(-5%, -5%); }
  100% { transform: translate(5%, 5%); }
}

.cover-title {
  font-size: 48px;
  font-weight: 700;
  background: linear-gradient(90deg, #ffffff, #36CFFB);
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
  margin-bottom: 16px;
}

.cover-subtitle {
  font-size: 20px;
  color: var(--color-text-sub);
  margin-bottom: 40px;
}

.cover-tag {
  padding: 8px 20px;
  border: 1px solid var(--color-border-light);
  border-radius: 30px;
  color: var(--color-light-blue);
  font-size: 14px;
  background: rgba(0,123,255,0.08);
}
```

## 三、目录页样式（极简层级・结构化）

css

```
.page-index {
  padding: 60px 80px;
}

.index-item {
  display: flex;
  align-items: center;
  padding: 18px 24px;
  margin: 12px 0;
  background: var(--color-bg-card);
  border-radius: var(--radius-md);
  border: 1px solid var(--color-border-light);
  transition: all 0.3s ease;
}

.index-item:hover {
  border-color: rgba(0,123,255,0.4);
  box-shadow: var(--shadow-glow);
  transform: translateX(6px);
}

.index-num {
  font-size: 22px;
  color: var(--color-primary);
  font-weight: bold;
  margin-right: 20px;
  width: 32px;
  text-align: center;
}

.index-text {
  font-size: 18px;
}
```

## 四、行业痛点页样式（问题拆解・红灰对比）

适配：传统跨境获客难、人工成本高、流程割裂痛点展示

css

```
.pain-card {
  padding: 28px;
  background: var(--color-bg-card);
  border-radius: var(--radius-md);
  border: 1px solid var(--color-border-light);
  margin-bottom: 20px;
}

.pain-title {
  color: #F97316;
  font-size: 18px;
  font-weight: 600;
  margin-bottom: 10px;
}

.pain-desc {
  color: var(--color-text-sub);
  font-size: 15px;
  line-height: 1.8;
}
```

## 五、解决方案页样式（核心价值・蓝绿正向）

适配：AI 自动化、全链路闭环、降本增效方案

css

```
.solve-card {
  padding: 28px;
  background: linear-gradient(135deg, rgba(0,123,255,0.1), rgba(54,207,251,0.05));
  border-radius: var(--radius-md);
  border: 1px solid rgba(0,123,255,0.2);
  margin-bottom: 20px;
  transition: 0.3s;
}

.solve-card:hover {
  box-shadow: var(--shadow-glow);
}

.solve-title {
  color: var(--color-light-blue);
  font-size: 18px;
  font-weight: 600;
  margin-bottom: 10px;
}

.solve-desc {
  color: var(--color-text-sub);
  font-size: 15px;
}
```

## 六、系统架构页样式（拓扑 / 流程图专用・企业级干净）

适配：跨境 AI 工具链架构、模块拆解、技术栈展示

css

```
.arch-container {
  width: 100%;
  padding: 30px;
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 20px;
}

.arch-block {
  padding: 24px;
  background: var(--color-bg-card);
  border-radius: var(--radius-lg);
  border: 1px solid var(--color-border-light);
  text-align: center;
  transition: 0.3s;
}

.arch-block:hover {
  border-color: rgba(0,123,255,0.35);
  transform: translateY(-4px);
  box-shadow: var(--shadow-glow);
}

.arch-name {
  font-size: 16px;
  color: var(--color-light-blue);
  font-weight: 600;
  margin-bottom: 8px;
}

.arch-desc {
  font-size: 13px;
  color: var(--color-text-sub);
}
```

## 七、数据优势页样式（量化指标・可视化质感）

适配：效率提升、成本降低、转化率提升数据展示

css

```
.data-wrap {
  display: grid;
  grid-template-columns: repeat(2,1fr);
  gap: 24px;
}

.data-card {
  padding: 32px;
  background: var(--color-bg-card);
  border-radius: var(--radius-lg);
  text-align: center;
  border: 1px solid var(--color-border-light);
}

.data-num {
  font-size: 42px;
  font-weight: 700;
  color: var(--color-success);
  margin-bottom: 8px;
}

.data-text {
  color: var(--color-text-sub);
  font-size: 15px;
}
```

## 八、技术栈页样式（极简清单・科技感）

css

```
.tech-list {
  display: flex;
  flex-wrap: wrap;
  gap: 14px;
  margin-top: 20px;
}

.tech-tag {
  padding: 10px 18px;
  background: rgba(0,123,255,0.12);
  border-radius: 30px;
  font-size: 14px;
  color: var(--color-light-blue);
  border: 1px solid rgba(0,123,255,0.2);
}
```

## 九、商业模式 / 变现页样式（SaaS + 工具 + 电商闭环）

css

```
.biz-card {
  padding: 26px;
  border-radius: var(--radius-md);
  background: linear-gradient(135deg, rgba(34,197,94,0.08), transparent);
  border: 1px solid rgba(34,197,94,0.2);
  margin-bottom: 18px;
}

.biz-title {
  color: var(--color-success);
  font-weight: 600;
  font-size: 17px;
  margin-bottom: 8px;
}
```

## 十、结尾页 / 展望页样式（高级收尾・微光氛围）

css

```
.page-ending {
  height: 100vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  text-align: center;
  background: linear-gradient(180deg, #0A0A12 0%, #050A18 100%);
}

.ending-text {
  font-size: 32px;
  background: linear-gradient(90deg, #fff, #36CFFB);
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
  font-weight: 600;
}

.ending-sub {
  margin-top: 16px;
  color: var(--color-text-sub);
  font-size: 16px;
}
```

# 适配你【跨境 AI 全链路工具链】项目的整套页面结构

我已经按你的项目固定成套，你直接每页套样式即可：

1. 项目封面（定位：AI 跨境全链路自动化工具平台）
2. 项目目录
3. 行业现状与传统跨境痛点
4. 项目核心解决方案
5. 整体技术架构（多模块 AI 智能体闭环）
6. 核心功能拆解（获客 / 建站 / 漫剧生成 / 自动化运营）
7. 技术栈与工程能力
8. 商业变现模式（SaaS 订阅 + 工具售卖 + 电商分润）
9. 数据价值与降本增效成果
10. 未来规划 & 落地路线
11. 结束页

---

## 适配说明

1. 完全适配你：独立站自动化、TikTok AI 运营、WhatsApp 群发、AI 漫剧电商、SalesWisdom 商业智能体整套生态
2. 整套风格统一、路演级别、可直接用于对外宣讲、投资人汇报、客户演示
3. 所有动效轻量高级、不花哨、符合科技企业极简审美

我已经给你做好**专属你跨境 AI 项目的成套完整 CSS 模板 + 固定页面结构**，完全统一视觉体系。

需要我直接基于这套模板，**自动生成一版完整可编辑的全套 HTML PPT 文件**吗？