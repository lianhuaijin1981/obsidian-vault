# 一句话讲懂 Tailwind CSS

**Tailwind 是一个「原子化 CSS 工具类框架」**，不用你手写写大量 CSS 样式，直接用预设好的**简写类名**就能写页面。

## 一、最通俗对比

### 传统写法（原生 CSS）

1. 自己写 CSS：

css

```
.box {
  width: 300px;
  background: #f3f4f6;
  padding: 24px;
  border-radius: 12px;
  text-align: center;
}
```

2. HTML 调用：

html

预览

```
<div class="box">内容</div>
```

缺点：**重复写样式、类名乱起名、维护麻烦**。

### Tailwind 写法

**不用写一行 CSS**，直接在标签上堆砌工具类：

html

预览

```
<div class="w-[300px] bg-gray-100 p-6 rounded-xl text-center">
  内容
</div>
```

效果和上面完全一样。

## 二、核心特点

1. **原子化**
    
    每个类只干一件事：

- `text-xl`：字体加大
- `bg-gray-100`：背景浅灰
- `p-6`：内边距
- `rounded-xl`：大圆角

2. **不用切换文件**
    
    HTML 里直接写完样式，**不用切到 CSS 文件**，开发速度翻倍。
    
3. **自带设计系统**
    
    内置统一配色、字号、间距、阴影，**天然高级不丑**，不用自己调色、调尺寸。
    
4. **适配响应式**
    
    手机 / 平板 / 大屏一句搞定：`md:text-2xl` 屏幕≥768px 自动变大字。
    

## 三、回到你刚才的 HTML PPT

我给你的那份 PPT 模板：

- 引入了 `tailwindcss.com` 在线 CDN
- 所有 `text-5xl`、`mb-6`、`bg-primary`、`rounded-lg` 全是 Tailwind 类

**好处对你做 PPT 非常合适**：

1. 不用手写大量 CSS，改布局、改样式超快
2. 自带栅格、留白、配色体系，天然符合 GitHub 爆火 PPT 的**高级版式逻辑**
3. 一套类名可以沉淀成你自己的 PPT 设计规范

## 四、和你 PPT Skill 升级的关系

你要做的**个人标准化 HTML PPT 模板**，最佳技术选型就是：

> **原生 HTML + Tailwind CSS + 少量原生 JS**

- 单文件可直接浏览器打开
- 版式、间距、配色统一规范
- 可无限复制页面、复用布局
- 后续做 AI 生成 PPT 也能按这套 Tailwind 规则生成，完全对齐设计体系

需要我给你整理一份**做 PPT 必备的 Tailwind 常用类速查表**（字号、边距、配色、栅格、居中、圆角），以后写 HTML PPT 直接复制用吗？

好

# HTML PPT 专用 Tailwind 速查手册（精简够用版）

## 一、文本字号（PPT 专用层级）

plaintext

```
text-xs    超小注释
text-sm    小字说明
text-base  正文标准
text-lg    正文大号
text-xl    小标题
text-2xl   二级标题
text-3xl   主标题
text-4xl   封面大标题
text-5xl   封面超大字
```

## 二、字体风格

plaintext

```
font-sans   无衬线 清爽商务
font-serif  衬线   杂志高级感（PPT封面/金句必用）
font-bold   加粗
font-normal 常规
italic      斜体
```

## 三、颜色（黑白灰 + 主色，不花哨）

### 文字色

plaintext

```
text-gray-900  纯黑 正式正文
text-gray-700  深灰 标准正文
text-gray-500  中灰 辅助说明
text-gray-400  浅灰 页脚/备注
```

### 背景色

plaintext

```
bg-white       纯白
bg-gray-50     极浅灰底
bg-gray-100    浅灰卡片底
bg-gray-800    深色背景 封面用
bg-gray-900    纯黑背景
```

## 四、边距 留白（PPT 灵魂）

### 内边距

plaintext

```
p-2 p-4 p-6 p-8
px-6  左右内边距
py-8  上下内边距
```

### 外边距

plaintext

```
mt-4  上间距
mb-6  下间距（标题下面留白常用）
mr-4  右间距
space-y-6  子元素垂直统一间距
```

## 五、布局 居中 排版

plaintext

```
text-center     文字居中
flex            弹性布局
items-center    垂直居中
justify-center  水平居中
grid            栅格布局
grid-cols-2     自动两栏等分
grid-cols-3     自动三栏等分
```

## 六、圆角 阴影 卡片

plaintext

```
rounded       小圆角
rounded-lg    中等圆角
rounded-xl    大圆角 高级感
shadow        普通阴影
shadow-lg     立体阴影
```

## 七、边框 分割线

plaintext

```
border-b      下边框 做标题分割线
border-gray-200 浅灰分割线
```

## 八、响应式（大屏自动放大）

`md:` 代表屏幕≥768px 自动生效

plaintext

```
md:text-5xl   大屏标题变大
md:px-12      大屏左右边距加宽
```

## 九、PPT 直接套用万能组合

### 1. 封面大标题

html

预览

```
<h1 class="text-5xl md:text-7xl font-serif font-bold text-gray-900">
标题文字
</h1>
```

### 2. 页面主标题

html

预览

```
<h2 class="text-3xl font-serif mb-8 border-b pb-4 border-gray-200">
章节标题
</h2>
```

### 3. 标准正文段落

html

预览

```
<p class="text-gray-700 leading-relaxed">
正文内容……
</p>
```

### 4. 两栏等分布局

html

预览

```
<div class="grid grid-cols-2 gap-6">
  <div>左栏内容</div>
  <div>右栏内容</div>
</div>
```

---

我帮你把规则固化好了：

以后你所有 HTML PPT 只准用这套字号、配色、留白，**统一设计语言**，直接对标 GitHub 爆火 PPT 项目质感。

要不要我再给你：**无 CDN、完全本地离线版** 单文件 PPT（把 Tailwind 内置进去，不用联网也能打开）？