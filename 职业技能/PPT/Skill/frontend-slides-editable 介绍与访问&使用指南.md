# frontend-slides-editable 介绍与访问 / 使用指南

`frontend-slides-editable` 是一款基于 `frontend-slides` 衍生的、专为 AI 编程编辑器打造的 **HTML 全屏演示生成 Skill（技能扩展）**，核心亮点是生成的 PPT 在浏览器里支持直接可视化拖拽编辑，对小白用户非常友好。

---

## 一、核心特点

表格

|特性|说明|
|:--|:--|
|可拖拽编辑|生成的单文件 HTML PPT，无需重新跑模型，在浏览器里就能直接修改文字、调整排版|
|高表现力动效|继承了 `frontend-slides` 的视觉上限，支持复杂动效、多风格排版|
|单文件交付|输出为独立 HTML 文件，无需额外依赖，直接打开就能用|
|兼容主流编辑器|支持 Cursor、Claude Code 等支持 Skill 协议的 AI 编程工具|

---

## 二、与原版 `frontend-slides` 的关键区别

`frontend-slides-editable = 原版 frontend-slides + 内置浏览器可视化编辑器`

- 原版生成的 HTML 只能展示，无法在浏览器里直接修改，调整需要重新跑模型
- 可编辑版在生成的 PPT 里内置了运行时编辑器，鼠标拖拽、点击就能改内容，修改后可直接保存 / 导出

---

## 三、访问 / 使用方法（以 Cursor 为例，Claude Code 通用）

### 1. 安装 Skill

1. 打开 Cursor，进入对话界面
2. 输入指令安装：
    
    text
    
    ```
    install skill archlizheng/frontend-slides-editable
    ```
    
3. 等待工具完成安装（会自动拉取 GitHub 仓库的 Skill 定义）

### 2. 触发使用（提示词模板）

直接在对话里发送以下格式的指令，就能生成可编辑的 HTML PPT：

text

```
使用frontend-slides-editable，将以下内容生成单文件可编辑HTML演示：
【你的PPT大纲/内容】
标题：大模型时代核心名词全景解析
风格：科技蓝调，简约现代
页数：10页
```

你也可以在提示词里指定**风格、页数、配色、动效**，工具会直接生成可编辑的 HTML 文件。

### 3. 编辑与使用

1. 工具生成 HTML 文件后，直接用浏览器打开
2. 进入编辑模式（通常是点击页面上的编辑按钮），就可以拖拽元素、修改文字、调整排版
3. 编辑完成后，可直接保存修改后的 HTML，或导出为 PDF / 图片

---

## 四、补充信息

- 项目开源地址：[https://github.com/archlizheng/frontend-slides-editable](https://link.wtturl.cn/?target=https%3A%2F%2Fgithub.com%2Farchlizheng%2Ffrontend-slides-editable&scene=im&aid=497858&lang=zh "autolink")
- 适用场景：高审美汇报 PPT、路演演示、技术分享课件，尤其适合想做高动效但不想写复杂 CSS 的用户
- 注意：它是一个 **AI 编辑器的 Skill 扩展**，不是独立的在线网站，需要在支持 Skill 协议的工具里安装使用

---

如果你还没有用 Cursor 这类工具，我可以帮你整理一份「Cursor 安装 + Skill 配置 + 第一条 PPT 生成」的完整步骤，要不要？