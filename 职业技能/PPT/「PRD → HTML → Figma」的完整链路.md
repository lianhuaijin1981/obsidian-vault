我把这套「PRD → HTML → Figma」的完整链路，从工具、步骤、指令模板到避坑点，一次性给你讲透，照着就能跑通。

---

## 一、这套方法的核心逻辑

它本质是把「设计稿→代码」反过来，变成「代码→设计稿」：

1. 先用 AI 把你的 PRD / 需求，直接生成可预览的 HTML 原型
2. 再把 HTML 一键导入 Figma，变成可编辑的矢量设计稿
3. 全程不用手动拖组件，5 分钟就能出一套高保真原型

---

## 二、你需要准备的工具清单

表格

|工具|作用|访问方式|收费|
|:--|:--|:--|:--|
|**Claude Code / Claude 3 Opus**|生成 HTML 原型代码|官网 claude.ai，或 Claude Code 客户端|免费版可生成简单原型，复杂原型需 Opus/Code|
|**Figma**|最终设计稿编辑|[figma.com](https://link.wtturl.cn/?target=https%3A%2F%2Ffigma.com&scene=im&aid=497858&lang=zh "autolink")|免费版足够用|
|**html.to.design 插件**|把 HTML 导入 Figma|Figma 插件市场直接安装|免费版支持 5 个页面，付费版 $9 / 月起|
|**MCP 工具（可选）**|自动推送 HTML 到 Figma，无需手动操作|需配置 Claude Code 的 MCP 服务器|免费开源|

---

## 三、Step-by-Step 完整打通流程

### Step 1：用 Claude 生成 HTML 原型（核心第一步）

这一步是成败关键，你要把「PRD+UI 规范」喂给 AI，让它生成符合要求的 HTML。

#### 1. 给 Claude 的指令模板（直接复制用）

plaintext

```
你现在是资深UI工程师，根据我提供的PRD和UI设计规范，帮我生成一套高保真的移动端HTML原型，要求：
1.  所有页面写在同一个HTML文件里，用section标签区分，可直接在浏览器打开预览
2.  严格遵守以下UI规范：
    - 尺寸：375×812px（iPhone 14）
    - 主色：#1677ff，辅助色：#f0f5ff，中性色：#333/#666/#999
    - 字体：系统无衬线字体，标题18-20px，正文14-16px，按钮16px
    - 组件：用Tailwind CSS实现，按钮、输入框、列表等组件还原真实样式
3.  我要的页面：登录页、首页、个人中心、订单列表，共4个页面
4.  每个页面要包含：完整的交互逻辑（按钮hover、输入框聚焦）、占位文字、模拟数据
5.  代码要结构清晰，注释标明每个页面的开始和结束
6.  最终输出：完整的HTML文件代码，不用额外依赖，可直接运行
```

#### 2. 输出示例（Claude 会给你这样的代码）

html

预览

```
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>我的App原型</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        @media (min-width: 375px) {
            .phone-frame { width: 375px; height: 812px; }
        }
    </style>
</head>
<body class="bg-gray-100 flex flex-col items-center justify-center min-h-screen p-4 gap-8">
    <!-- 登录页 -->
    <section class="phone-frame bg-white rounded-xl shadow-lg p-6 flex flex-col">
        <h1 class="text-2xl font-bold text-center text-gray-800 mt-20">欢迎登录</h1>
        <div class="mt-10 space-y-4">
            <input type="text" placeholder="请输入手机号" class="w-full p-3 border rounded-lg focus:border-blue-500 outline-none">
            <input type="password" placeholder="请输入密码" class="w-full p-3 border rounded-lg focus:border-blue-500 outline-none">
            <button class="w-full bg-blue-500 text-white py-3 rounded-lg mt-6">登录</button>
        </div>
    </section>

    <!-- 首页 -->
    <section class="phone-frame bg-white rounded-xl shadow-lg p-6 flex flex-col">
        <h1 class="text-xl font-bold text-gray-800">首页</h1>
        <div class="grid grid-cols-2 gap-4 mt-6">
            <div class="bg-blue-50 p-4 rounded-lg">功能1</div>
            <div class="bg-blue-50 p-4 rounded-lg">功能2</div>
        </div>
    </section>
</body>
</html>
```

#### 3. 验证代码

- 把 Claude 给的代码复制到本地，保存为 `prototype.html`
- 用浏览器打开，确认所有页面都能正常显示、样式正确

---

### Step 2：把 HTML 导入 Figma（两种方式，按需选）

#### 方式 A：html.to.design 插件（推荐，还原度最高）

1. 打开 Figma → 新建文件 → 点击左侧「插件」→ 搜索「html.to.design」安装
2. 打开插件 → 选择「Import HTML」
3. 上传你本地的 `prototype.html` 文件，或直接把代码粘贴进去
4. 插件会自动解析 HTML，把每个 section 转换成独立的 Figma Frame
5. 导入完成后，你就能直接编辑里面的文字、颜色、组件，和正常设计稿一样

#### 方式 B：MCP 自动推送（适合频繁迭代，全程自动化）

适合用 Claude Code 客户端的用户，配置好 MCP 后，Claude 生成的 HTML 会自动推送到你的 Figma 文件里，不用手动上传：

1. 安装 Claude Code 客户端，配置 MCP 服务器（按官方文档操作）
2. 在 Claude Code 里关联你的 Figma 账号
3. 生成 HTML 时，Claude 会自动调用 MCP，把页面推送到你指定的 Figma 文件中
4. 每次修改代码，Figma 里的设计稿会自动更新，适合快速迭代

---

### Step 3：在 Figma 里精细化调整

导入后的设计稿，你可以直接做这些优化：

- 调整组件间距、字体大小，让它更符合设计规范
- 替换占位图片、图标，换成真实素材
- 给按钮、输入框加上交互状态（hover、点击）
- 统一全局样式，比如把主色改成你品牌的标准色

---

## 四、避坑指南（这些问题一定要注意）

1. **HTML 要写规范，否则导入会乱**
    
    - 每个页面用独立的 section 包裹，加明确的 class
    - 不要用复杂的 JS 交互，插件只解析静态 HTML 和 CSS
    - 尺寸严格按 375×812px 写，否则导入后会变形
    
2. **UI 规范要提前定义清楚**
    
    - 直接告诉 Claude 主色、字体、间距，避免生成的样式五花八门
    - 不要让 AI 自由发挥，否则导入后要花大量时间改样式
    
3. **免费版限制**
    
    - html.to.design 免费版最多导入 5 个页面，多的话要付费
    - 复杂的 Tailwind 样式、阴影效果，导入后可能会丢失，尽量用简单样式
    
4. **不是所有组件都能完美还原**
    
    - 复杂的表格、自定义组件，导入后可能会变成图片，无法编辑
    - 简单的文字、按钮、列表还原度最高，复杂组件建议导入后再手动调整
    

---

## 五、进阶玩法：从 PRD 直接生成 Figma 稿

你甚至可以直接把 PRD 丢给 Claude，让它一步到位：

plaintext

```
我给你一份产品PRD，请你根据PRD里的所有页面需求，生成一套移动端HTML原型，再告诉我怎么导入Figma。
PRD内容：[把你的PRD粘贴在这里]
UI规范：[主色、字体、尺寸等]
```

Claude 会先理解你的需求，生成 HTML，再给你写好导入步骤，你照着操作就行。

---

## 一句话总结

这套方法的核心是「用 AI 生成标准化 HTML，再用插件转换成 Figma 稿」，把传统设计的「手动拖组件」变成「代码一键生成」，适合快速出原型、验证需求。

要不要我帮你写一份「适配 html.to.design 的 Claude 指令模板」，你直接把 PRD 粘进去，就能生成 100% 可导入 Figma 的 HTML？