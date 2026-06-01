可以的！这个 `ai-website-cloner-template` 完全能在 VS Code 里用，而且有两种主流方式，给你说清楚👇

---

### 一、核心前提说明

这个项目不是 VS Code 扩展，而是一个**为 AI 编码工具定制的「模板项目 + 工作流」**，所以它的 “安装” 方式和普通插件不一样，核心是把项目拉到本地，再搭配 VS Code 里的 AI 编码工具使用。

---

### 二、VS Code 里的两种使用方案

#### 方案 1：搭配 Claude Code（命令行版，最贴合原视频用法）

1. **VS Code 里打开终端，拉取模板**
    
    打开 VS Code，新建一个文件夹，然后在终端里执行：
    
    bash
    
    运行
    
    ```
    git clone https://github.com/JCodesMore/ai-website-cloner-template.git my-clone-project
    cd my-clone-project
    npm install  # 安装项目依赖
    ```
    
2. **在 VS Code 终端启动 Claude Code**
    
    bash
    
    运行
    
    ```
    claude --chrome  # 开启Chrome截图支持，克隆效果更好
    ```
    
3. **在 Claude Code 里执行克隆指令**
    
    在交互界面输入：
    
    text
    
    ```
    /clone-website 目标网站URL
    ```
    
    工具会自动生成 Next.js 代码，直接保存在你 VS Code 打开的项目文件夹里，你可以实时看到文件变化。

#### 方案 2：搭配 VS Code 里的 AI 编码扩展（如 Cursor 扩展 / Continue.dev）

1. 先按上面的步骤，把 `ai-website-cloner-template` 拉到本地，用 VS Code 打开整个项目文件夹。
2. 打开你常用的 AI 编码扩展（比如 VS Code 里的 Cursor 扩展、Continue.dev）。
3. 在扩展的聊天框里输入模板自带的克隆指令：
    
    text
    
    ```
    /clone-website 目标网站URL
    ```
    
    项目里的预设提示词会自动引导 AI 完成截图、拆解、代码生成，效果和原视频里的用法一致。

---

### 三、关键补充说明

- 这个模板的核心是**给 AI 编码工具提供一套标准化的工作流**，本身不需要在 VS Code 里 “安装插件”，只要把项目拉到本地，VS Code 打开文件夹就能直接用。
- 如果你想体验原视频里最丝滑的效果，推荐用 VS Code + Claude Code CLI，或者直接用基于 VS Code 改造的 Cursor 编辑器（它原生支持这个模板的指令）。
- 依赖安装失败、Chrome 截图权限问题，是国内用户最容易踩的坑，我可以给你整理一份避坑清单。

---

需要我给你一份 VS Code 里完整的操作步骤（包括国内网络环境下 Claude Code 的配置方法）吗？