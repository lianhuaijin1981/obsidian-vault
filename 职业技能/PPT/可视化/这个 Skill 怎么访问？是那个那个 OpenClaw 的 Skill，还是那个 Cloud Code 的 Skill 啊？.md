### 🔍 先给你结论

这个**网站克隆 Skill 不属于 OpenClaw，而是专门给 Claude Code 等 AI 编码工具用的模板项目**，叫 `ai-website-cloner-template`。

---

### 📌 它和 OpenClaw 的区别

表格

|项目|定位|核心用途|
|:--|:--|:--|
|`ai-website-cloner-template`|面向 Claude Code / Cursor / Windsurf 等 AI 编码工具的**模板项目**|把任意网站逆向拆解成 Next.js 代码，是「AI 编程辅助模板」|
|OpenClaw|多场景 AI 智能体框架，通过 Skill 扩展能力|覆盖办公、运维、数据处理等通用场景，Skill 是其生态插件|

---

### 🚀 访问 / 使用方式（以 Claude Code 为例）

1. **克隆项目到本地**
    
    bash
    
    运行
    
    ```
    git clone https://github.com/JCodesMore/ai-website-cloner-template.git my-clone-project
    cd my-clone-project
    npm install
    ```
    
2. **启动 Claude Code**
    
    在项目目录下执行：
    
    bash
    
    运行
    
    ```
    claude
    ```
    
3. **执行克隆指令**
    
    在 Claude Code 交互界面中，输入：
    
    text
    
    ```
    /clone-website 目标网址
    ```
    
    工具会自动完成截图分析、组件拆解、代码生成，最终输出可运行的 Next.js 项目。
    

---

### 💡 补充说明

- 它的核心是**一套为 AI 编码工具定制的「提示词 + 工作流模板」**，不是 OpenClaw 生态里的 Skill，也不需要在 ClawHub 安装。
- 除了 Claude Code，它也支持 Codex CLI、Cursor、Windsurf 等主流 AI 编码工具，项目内有对应工具的适配规则文件。

需要我给你一份完整的操作避坑指南（比如国内网络访问 Claude Code、依赖安装失败的解决办法）吗？