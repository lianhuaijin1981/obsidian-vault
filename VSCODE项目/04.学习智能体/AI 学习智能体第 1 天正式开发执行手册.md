# VSCode 第四个项目：AI 学习智能体・**第 1 天正式开发执行手册**

全部在对话内完成，不创建文档、不跳转编辑器，直接照着一步步敲代码即可。

今日目标：**项目初始化 + 脚手架搭建 + 目录结构规范 + Agent 基础骨架搭建 + 侧边栏面板注册**

---

## 今日开发总任务（Day1 全天任务）

1. 新建独立项目仓库（第四个项目，与前三个完全分开）
2. 初始化 VSCode Extension 官方脚手架
3. 搭建标准 Agent 五层架构目录结构
4. 注册侧边栏 AI 学习智能体视图面板
5. 配置 TypeScript、依赖、tsconfig
6. 完成插件入口激活、基础运行测试
7. 编写 Agent 核心调度器骨架代码（空实现，预留后续功能）

今日**不写 AI 聊天、不写大模型对接、不写记忆系统**，只把工程骨架彻底搭稳。

---

# 一、Day1 第一步：新建项目文件夹 & 初始化脚手架

打开终端，依次执行：

bash

运行

```
# 新建第四个项目文件夹
mkdir vscode-ai-learning-agent
cd vscode-ai-learning-agent

# 初始化官方yeoman脚手架
npm install -g yo generator-code
yo code
```

脚手架选择：

plaintext

```
New Extension (TypeScript)
项目名：vscode-ai-learning-agent
标识符：ai-learning-agent
描述：VSCode AI编程学习智能体
初始化git：No
安装依赖：Yes
```

等待依赖安装完成。

---

# 二、Day1 第二步：重新整理标准 Agent 项目目录结构

打开生成的项目，**按下面结构重建文件夹**（直接复制结构即可）

plaintext

```
vscode-ai-learning-agent/
├── src/
│   ├── agent/                # Agent智能体核心全部代码
│   │   ├── core/             # Agent调度中枢
│   │   │   └── AgentController.ts    # 智能体总控制器（今日完成骨架）
│   │   ├── planner/          # 学习规划推理模块（预留）
│   │   ├── memory/           # 短期+长期记忆模块（预留）
│   │   ├── tools/            # 工具调用：代码读取/报错解析（预留）
│   │   └── prompt/           # Agent学习专属提示词（预留）
│   ├── view/                 # VSCode侧边栏、Webview聊天面板
│   │   └── LearningAgentView.ts # 侧边栏视图入口（今日完成）
│   ├── context/              # 编辑器上下文读取（预留）
│   ├── extension.ts          # 插件主入口（官方原文件，修改配置）
│   └── utils/                # 工具函数
├── package.json              # 插件配置、激活事件、视图注册（今日重点修改）
├── tsconfig.json
└── README.md
```

---

# 三、Day1 第三步：修改 package.json（核心配置，直接复制替换）

打开 `package.json`，替换**激活事件、贡献点、侧边栏视图配置**：

json

```
{
  "name": "ai-learning-agent",
  "displayName": "AI Learning Agent",
  "description": "VSCode原生AI编程学习智能体：自主规划学习路径、代码讲解、习题练习、错题记忆复盘",
  "version": "0.0.1",
  "engines": {
    "vscode": "^1.85.0"
  },
  "categories": [
    "Other"
  ],
  "activationEvents": [
    "onView:ai-learning-agent.sidebar"
  ],
  "main": "./out/extension.js",
  "contributes": {
    "viewsContainers": {
      "activitybar": [
        {
          "id": "ai-learning-agent",
          "title": "AI学习智能体",
          "icon": "$(robot)"
        }
      ]
    },
    "views": {
      "ai-learning-agent": [
        {
          "id": "ai-learning-agent.sidebar",
          "name": "学习智能体面板",
          "type": "webview"
        }
      ]
    }
  },
  "scripts": {
    "vscode:prepublish": "npm run compile",
    "compile": "tsc -p ./",
    "watch": "tsc -watch -p ./"
  },
  "devDependencies": {
    "@types/vscode": "^1.85.0",
    "@types/node": "16.x",
    "typescript": "^5.0.0"
  }
}
```

作用：注册左侧活动栏机器人图标 → 专属侧边栏 Webview 面板。

---

# 四、Day1 第四步：编写 AgentController.ts（智能体中枢骨架）

新建文件 `src/agent/core/AgentController.ts`

写入**最简 Agent 单例骨架**（今日只写架构，不实现逻辑）：

typescript

运行

```
/**
 * AI学习智能体 总调度中枢
 * 五层Agent架构：交互→调度→推理→工具→记忆
 * Day1：完成骨架结构，后续逐步填充功能
 */
export class AgentController {
  // 单例模式：全局唯一智能体
  private static instance: AgentController;

  private constructor() {}

  static getInstance(): AgentController {
    if (!AgentController.instance) {
      AgentController.instance = new AgentController();
    }
    return AgentController.instance;
  }

  // 智能体初始化
  initAgent() {
    console.log("[AI Agent] 学习智能体初始化完成");
  }

  // 后续预留接口：学习规划、上下文感知、习题批改、记忆管理
  planLearningPath() {}
  parseCodeContext() {}
  handleError() {}
  saveMemory() {}
}
```

---

# 五、Day1 第五步：编写侧边栏视图 LearningAgentView.ts

新建 `src/view/LearningAgentView.ts`

typescript

运行

```
import * as vscode from 'vscode';
import { AgentController } from '../agent/core/AgentController';

export class LearningAgentSidebar {
  public static create(context: vscode.ExtensionContext) {
    // 注册侧边栏Webview视图提供者
    const provider = new class implements vscode.WebviewViewProvider {
      private view?: vscode.WebviewView;

      resolveWebviewView(webviewView: vscode.WebviewView) {
        this.view = webviewView;
        webviewView.webview.options = {
          enableScripts: true
        };

        // 初始化智能体
        AgentController.getInstance().initAgent();

        // 侧边栏初始页面
        webviewView.webview.html = `
          <html>
            <body style="padding:10px">
              <h3>🤖 AI编程学习智能体</h3>
              <p>项目开发中 | Day1 骨架搭建完成</p>
              <p>后续功能：学习规划、代码讲解、习题、错题复盘</p>
            </body>
          </html>
        `;
      }
    };

    context.subscriptions.push(
      vscode.window.registerWebviewViewProvider('ai-learning-agent.sidebar', provider)
    );
  }
}
```

---

# 六、Day1 第六步：修改入口 extension.ts

打开 `src/extension.ts`，替换全部代码：

typescript

运行

```
import * as vscode from 'vscode';
import { LearningAgentSidebar } from './view/LearningAgentView';

export function activate(context: vscode.ExtensionContext) {
  // 注册AI学习智能体侧边栏
  LearningAgentSidebar.create(context);
  vscode.window.showInformationMessage('AI学习智能体插件已启动');
}

export function deactivate() {}
```

---

# 七、Day1 第七步：编译 & 运行测试

终端执行：

bash

运行

```
npm install
npm run compile
```

编译无报错后：

按 `F5` 启动 VSCode 扩展开发宿主窗口

→ 左侧活动栏出现**机器人图标**

→ 点开侧边栏，显示：AI 编程学习智能体开发中页面

## ✅ Day1 开发完成验收标准（全部满足即今日完工）

1. 独立第四个项目仓库，与前三个项目完全分离
2. 完整 Agent 五层架构目录结构搭建完毕
3. Agent 智能体单例控制器骨架完成
4. 左侧侧边栏 AI 学习智能体面板注册成功、可打开
5. TypeScript 编译 0 报错、F5 可正常运行启动
6. 插件激活正常，控制台打印智能体初始化日志

---

# 明日（Day2）开发预告

Day2 将继续开发：

1. 完善 Webview 聊天 UI 界面
2. 实现编辑器**当前文件代码读取上下文**
3. 编写 Agent 基础意图识别逻辑
4. 搭建消息收发通信机制

需要我直接把**Day2 完整开发任务 + 对应代码**现在发给你吗？