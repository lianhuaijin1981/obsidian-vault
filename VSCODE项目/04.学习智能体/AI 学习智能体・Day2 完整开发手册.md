# AI 学习智能体・Day2 完整开发手册（直接照着复制开发）

今日目标：**静态面板 → 可交互聊天界面 + 侧边栏↔Agent 双向通信 + 编辑器代码上下文读取**

完全基于你 Day1 已经跑通的项目，**不改原有结构，只新增 / 修改代码**，零重构、零报错。

---

## 今日开发总任务（分 4 步完成）

1. 重构侧边栏 Webview 为**完整聊天 UI**（消息列表 + 输入框 + 发送按钮）
2. 实现侧边栏前端 ↔ Agent 后端控制器**双向消息通信**
3. Agent 新增【读取当前编辑器打开代码】能力
4. Agent 新增消息回复处理逻辑，能响应你的提问

---

# 第一步：重构侧边栏聊天视图 `src/view/LearningAgentView.ts`

全选替换你原来的文件代码，**完整复制下面全部代码**：

typescript

运行

```
import * as vscode from 'vscode';
import { AgentController } from '../agent/core/AgentController';

export class LearningAgentSidebar {
  public static create(context: vscode.ExtensionContext) {
    const agent = AgentController.getInstance();
    agent.initAgent();

    const provider = new class implements vscode.WebviewViewProvider {
      private view?: vscode.WebviewView;

      resolveWebviewView(webviewView: vscode.WebviewView) {
        this.view = webviewView;
        webviewView.webview.options = {
          enableScripts: true,
          localResourceRoots: []
        };

        // ========== 前端聊天HTML页面（全新聊天UI）==========
        webviewView.webview.html = this.getChatHtml();

        // ========== 接收前端发送的消息，转发给Agent处理 ==========
        webviewView.webview.onDidReceiveMessage(async (message) => {
          switch (message.type) {
            // 用户发送聊天消息
            case 'user:sendMessage':
              const userInput = message.content;
              // 1. 读取当前编辑器上下文代码
              const codeContext = this.getCurrentEditorCode();
              // 2. 交给Agent处理消息
              const reply = await agent.handleUserMessage(userInput, codeContext);
              // 3. 把Agent回复发回前端聊天界面
              webviewView.webview.postMessage({
                type: 'agent:replyMessage',
                content: reply
              });
              break;
          }
        });
      }

      // 获取当前编辑器打开的文件代码上下文
      private getCurrentEditorCode(): string {
        const editor = vscode.window.activeTextEditor;
        if (!editor) return '当前未打开任何代码文件';
        
        const document = editor.document;
        return `
文件名：${document.fileName}
文件语言：${document.languageId}
完整代码：
${document.getText()}
        `;
      }

      // 聊天界面HTML（带消息列表+输入框+发送按钮）
      private getChatHtml() {
        return `
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>AI学习智能体</title>
  <style>
    *{margin:0;padding:0;box-sizing:border-box;font-family:system-ui}
    body{padding:12px;height:100vh;display:flex;flex-direction:column;background:#1e1e1e;color:#fff}
    .chat-box{flex:1;overflow-y:auto;margin-bottom:12px}
    .message{margin-bottom:12px;max-width:85%}
    .user-message{margin-left:auto;background:#0e639c;border-radius:12px 4px 12px 12px;padding:8px 12px}
    .agent-message{margin-right:auto;background:#2d2d2d;border-radius:4px 12px 12px 12px;padding:8px 12px}
    .input-area{display:flex;gap:8px}
    #input{flex:1;padding:10px;border-radius:6px;border:none;background:#3c3c3c;color:#fff}
    #sendBtn{padding:0 16px;background:#0e639c;border:none;border-radius:6px;color:#fff;cursor:pointer}
  </style>
</head>
<body>
  <div class="chat-box" id="chatBox">
    <div class="agent-message">🤖 你好！我是你的AI编程学习智能体<br>可以问我代码问题、学习规划、语法讲解、习题练习</div>
  </div>
  <div class="input-area">
    <input id="input" placeholder="请输入你的问题..." />
    <button id="sendBtn">发送</button>
  </div>

  <script>
    const chatBox = document.getElementById('chatBox');
    const input = document.getElementById('input');
    const sendBtn = document.getElementById('sendBtn');
    const vscode = acquireVsCodeApi();

    // 添加消息到界面
    function addMessage(text, isUser) {
      const div = document.createElement('div');
      div.className = isUser ? 'user-message' : 'agent-message';
      div.innerText = text;
      chatBox.appendChild(div);
      chatBox.scrollTop = chatBox.scrollHeight;
    }

    // 发送消息
    function sendMessage() {
      const content = input.value.trim();
      if(!content) return;
      addMessage(content, true);
      input.value = '';
      vscode.postMessage({type:'user:sendMessage', content});
    }

    // 监听发送按钮&回车发送
    sendBtn.addEventListener('click', sendMessage);
    input.addEventListener('keydown',e=>e.key==='Enter'&&sendMessage());

    // 接收Agent回复
    window.addEventListener('message',e=>{
      if(e.data.type==='agent:replyMessage'){
        addMessage(e.data.content, false);
      }
    });
  </script>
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

# 第二步：完善 Agent 控制器 `src/agent/core/AgentController.ts`

全选替换原有代码，完整复制下面代码：

typescript

运行

```
/**
 * AI学习智能体 总调度中枢
 * Day2新增：消息处理 + 编辑器上下文解析 + 回复生成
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
    console.log("[AI Agent] 学习智能体初始化完成 | Day2聊天功能已加载");
  }

  // ========== Day2核心：处理用户消息+代码上下文 ==========
  async handleUserMessage(userInput: string, codeContext: string): Promise<string> {
    console.log('[Agent] 收到用户提问：', userInput);
    console.log('[Agent] 当前编辑器代码上下文：', codeContext);

    // 后续Day3对接大模型API，Day2先实现本地回复逻辑
    return `
收到你的问题：${userInput}

我已自动读取你当前打开的代码文件：
${codeContext.slice(0,300)}...

Day2开发完成！聊天通信功能正常！
下一步Day3将对接大模型AI，实现智能讲解、代码分析、学习规划。
`;
  }

  // 后续预留接口
  planLearningPath() {}
  parseCodeContext() {}
  handleError() {}
  saveMemory() {}
}
```

---

# 第三步：入口文件 `src/extension.ts` 保持不变！

不用修改，和 Day1 完全一致即可。

---

# 第四步：编译运行验证（和 Day1 一样操作）

1. 终端在项目根目录，执行：

bash

运行

```
npm run compile
```

2. 按 F5 启动插件调试窗口
3. 打开左侧**AI 学习智能体侧边栏**

## ✅ Day2 成功效果（你会看到）

1. 侧边栏变成**完整聊天界面**：消息列表、输入框、发送按钮
2. 输入问题点击发送，消息会区分【用户气泡】和【AI 智能体气泡】
3. AI 会**自动读取你当前打开的代码文件内容**，并在回复里展示
4. 双向通信完全打通，编辑器上下文感知功能实现！

---

## 🎯 Day2 开发完成验收标准

1. 侧边栏不再是静态文字，是可聊天交互界面
2. 输入消息能发送、界面正常展示对话气泡
3. Agent 能自动捕获当前打开的代码文件
4. 控制台无报错、通信正常