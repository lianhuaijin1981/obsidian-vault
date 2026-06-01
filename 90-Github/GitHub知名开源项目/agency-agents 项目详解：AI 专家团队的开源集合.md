# agency-agents 项目详解：AI 专家团队的开源集合 🎭

## 一、这个项目是干什么的？

`agency-agents` 是一个**开源的专业化 AI 智能体库**，由社区打磨的 140+ 个垂直领域 AI 专家角色组成，覆盖工程、设计、营销、产品、学术等多个部门，核心价值是：

- 解决普通 AI 助手 “样样都懂但样样不精” 的痛点，每个 Agent 都有明确的身份、工作流程和交付规范。
- 可直接在 Claude Code、OpenClaw、Cursor 等主流 AI 编程工具中集成，一键组建跨职能 AI 团队，处理复杂任务（如产品开发、营销策划、学术写作等）。
- 它不是简单的提示词模板库，而是一套经过验证的、可直接复用的专业智能体集合，让你的 AI 助手瞬间变身 “多人团队”。

---

## 二、如何使用它？（以 Claude Code 为例，其他工具通用）

### 步骤 1：准备环境

- 确保你的设备已安装 `Git` 和 `Bash` 终端（Windows 用户需通过 WSL 运行）。
- 已安装目标 AI 工具（如 Claude Code、Cursor、OpenClaw 等）。

### 步骤 2：克隆项目到本地

bash

运行

```
git clone https://github.com/msitarzewski/agency-agents.git
cd agency-agents
```

### 步骤 3：一键安装（推荐）

项目提供自动化脚本，可直接安装到对应工具：

bash

运行

```
# 自动检测并安装到所有已支持的工具
./scripts/install.sh

# 或指定安装到特定工具（如 Claude Code）
./scripts/install.sh --tool claude-code
```

### 步骤 4：手动安装（可选）

以 Claude Code 为例，直接复制 Agent 文件到工具目录：

bash

运行

```
# 复制所有工程类 Agent 到 Claude Code 目录
cp -r engineering/*.md ~/.claude/agents/
```

### 步骤 5：在 AI 工具中激活 Agent

安装完成后，在对话中直接召唤即可：

text

```
"Hey Claude, activate Frontend Developer mode and help me build a React component."
```

---

## 三、支持的工具与额外说明

表格

|工具|安装方式|激活方式|
|---|---|---|
|Claude Code|直接复制文件到 `~/.claude/agents/` 或使用 `install.sh`|对话中直接说 “Activate [Agent Name]”|
|Cursor|先运行 `./scripts/convert.sh --tool cursor` 转换格式，再安装|在 Cursor 中选择对应 Agent 角色|
|OpenClaw|运行 `./scripts/install.sh --tool openclaw`|直接调用 Agent 指令|
|GitHub Copilot|复制文件到 `~/.github/agents/`|在 Copilot 中指定 Agent 角色|

---

## 四、核心优势与适用场景

1. **开箱即用**：无需复杂配置，复制文件或运行脚本即可集成，零门槛使用。
2. **专业分工明确**：每个 Agent 都有特定领域的专业能力，如 “前端开发工程师”“Reddit 社区运营”“财务分析师” 等，交付质量更可控。
3. **场景覆盖广**：支持产品开发、营销策划、学术写作、游戏开发、财务管理等多场景，个人开发者、创业团队均可使用。
4. **社区持续迭代**：项目由社区维护，Agent 角色持续更新，目前已扩展到 14 个部门、184+ 个角色。

---

## 五、常见问题与避坑指南

- **Q：Windows 系统可以用吗？**
    
    A：可以，但需通过 WSL（Windows Subsystem for Linux）运行脚本，或手动复制 Agent 文件到对应工具目录。
- **Q：安装后如何验证是否成功？**
    
    A：在 Claude Code 中输入 `list agents`，如果能看到复制的 Agent 名称，说明安装成功。
- **Q：可以自定义 Agent 角色吗？**
    
    A：可以，按照项目提供的模板格式，创建 Markdown 文件并放入对应部门目录，即可贡献或自定义新角色。

---

如果你告诉我你常用的 AI 工具（比如 Claude Code、Cursor 等），我可以给你一份对应工具的**极简安装步骤清单**，帮你更快上手。

必须是 Claude Code 吗？我现在是 VS Code 或者腾讯的 WorkBudding， 这可以用吗？

搜索 6 个关键词，参考 34 篇资料

完全可以！`agency-agents` 并不强制绑定 Claude Code，它的核心是纯文本格式的角色定义，支持 VS Code 和腾讯 WorkBuddy（WorkBudding）两种场景，下面给你拆解清楚具体用法。

---

## 一、VS Code 下的两种使用方式

VS Code 主要通过 **GitHub Copilot** 来集成这些 Agent，无需额外工具。

### 方式 1：作为 Copilot 自定义 Agent（推荐，需 VS Code 1.109+）

1. 准备 Agent 文件
    
    bash
    
    运行
    
    ```
    git clone https://github.com/msitarzewski/agency-agents.git
    cd agency-agents
    ```
    
2. 安装到 Copilot 目录
    
    bash
    
    运行
    
    ```
    # macOS/Linux
    mkdir -p ~/.github/agents/
    cp engineering/*.md ~/.github/agents/
    
    # Windows（PowerShell）
    mkdir $env:USERPROFILE\.github\agents
    copy engineering\*.md $env:USERPROFILE\.github\agents
    ```
    
3. 在 VS Code 中使用
    
    - 打开 Copilot Chat 面板（`Ctrl+Shift+I` / `Cmd+Shift+I`）
    - 点击顶部的 Agent 下拉框，即可看到你安装的角色（如 `Frontend Developer`）
    - 也可以直接在对话中指定：`@workspace 请以 Senior Backend Engineer 的角色帮我优化这段代码`
    

### 方式 2：直接作为提示词使用（兼容所有 VS Code 版本）

如果你的 VS Code 版本较低，无法使用自定义 Agent，直接复制 Agent 文件内容即可：

1. 打开 `agency-agents` 项目中的 `.md` 文件（比如 `engineering/backend-engineer.md`）
2. 把文件里的角色定义、工作流程、交付规范完整复制
3. 粘贴到 Copilot Chat 中，开头加上：`请你严格遵守以下角色设定和工作流程，作为 [角色名] 帮我完成任务：`
4. 后续对话中，AI 就会按照该 Agent 的专业设定执行任务

---

## 二、腾讯 WorkBuddy（WorkBudding）的使用方法

WorkBuddy 虽然没有原生支持该项目的一键安装，但可以通过 **自定义技能（Skill）** 的方式集成，完全适配其 “赛博打工人” 的设计。

### 步骤 1：获取 Agent 角色定义

1. 从 `agency-agents` 项目中，找到你需要的角色 `.md` 文件（比如 `marketing/reddit-growth-marketer.md`）
2. 提取核心内容：保留角色身份、核心使命、工作流程、交付规范，去掉和特定工具（如 Claude Code）相关的指令

### 步骤 2：导入为 WorkBuddy 自定义技能

1. 打开 WorkBuddy，进入右上角的「技能管理」
2. 点击「新增技能」，将提取好的 Agent 内容粘贴到「技能指令」中
3. 设置技能名称（如 `后端开发工程师`）、触发关键词（如 `开发、优化、架构设计`）
4. 保存后，在对话中直接说：`帮我用【后端开发工程师】的角色处理这个需求`，即可激活该 Agent

### 进阶玩法：批量转换角色

你可以直接让 WorkBuddy 帮你自动完成转换：

> 直接在 WorkBuddy 中输入：`帮我把 agency-agents 项目中的 [角色名，如 frontend-developer] 转换成 WorkBuddy 自定义技能并安装`
> 
> 它会自动解析文件、适配格式并完成导入。

---

## 三、关键注意事项

1. **工具差异**：Claude Code 有原生 Agent 目录支持，VS Code 和 WorkBuddy 没有统一的安装路径，所以核心是「复制角色定义 → 适配为提示词 / 技能」
2. **效果差异**：原生支持的工具（如 Claude Code）能自动切换 Agent，VS Code 和 WorkBuddy 需要手动指定角色，但专业能力不会打折扣
3. **角色复用**：所有 `.md` 文件都是通用的，同一个角色可以同时在 VS Code 和 WorkBuddy 中使用，不用重复编写

---

如果你告诉我你在 VS Code 里用的是 Copilot Chat 还是 CodeBuddy，或者你最想先试用哪个角色（比如前端开发 / 营销策划），我可以给你一份直接可复制的 VS Code 或 WorkBuddy 专用角色指令模板。