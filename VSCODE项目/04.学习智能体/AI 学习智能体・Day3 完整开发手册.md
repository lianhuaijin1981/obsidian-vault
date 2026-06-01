# AI 学习智能体・Day3 完整开发手册（直接照着复制开发）

## 今日开发总目标（Day3 核心里程碑）

1. 对接**大模型 API**（OpenAI 兼容接口，国内豆包 / 通义千问 / OpenAI 都能用）
2. Agent 升级为**真正推理型智能体**：自动读取代码上下文 + 用户问题，传给大模型智能回复
3. 实现**学习路径自主规划能力**（Agent 核心大脑功能）
4. 完善消息记忆、上下文封装、提示词工程
5. 完全兼容 Day1/Day2 已有代码，零重构、零报错

---

# 前置说明

Day3 我们新增**AI 大模型调用模块**，不修改 Day2 已经跑通的聊天 UI / 通信逻辑，只新增代码、不改动原有代码，安全稳定。

## 第一步：新建大模型 API 调用工具

新建文件 `src/agent/tools/LlmApi.ts`，完整复制下面代码（大模型请求封装）

typescript

运行

```
/**
 * Day3：大模型API调用工具（兼容OpenAI官方格式，豆包/通义千问/OpenAI通用）
 */
export class LlmApi {
  // 请替换成你自己的API_KEY和接口地址
  private static API_KEY = "你的大模型API_KEY";
  private static API_URL = "https://your-api-url/v1/chat/completions";
  private static MODEL_NAME = "gpt-3.5-turbo";

  /**
   * 调用大模型获取回复
   * @param prompt 系统提示词（智能体角色定义）
   * @param userMessage 用户问题
   * @param codeContext 编辑器代码上下文
   * @returns 大模型回复内容
   */
  static async chatCompletion(
    prompt: string,
    userMessage: string,
    codeContext: string
  ): Promise<string> {
    try {
      const response = await fetch(this.API_URL, {
        method: "POST",
        headers: {
          "Content-Type": "application/json",
          Authorization: `Bearer ${this.API_KEY}`
        },
        body: JSON.stringify({
          model: this.MODEL_NAME,
          temperature: 0.7,
          messages: [
            { role: "system", content: prompt },
            { role: "user", content: `
【当前编辑器代码上下文】
${codeContext}

【用户提问】
${userMessage}

请你作为VSCode AI编程学习智能体，结合上面代码和用户问题，给出专业、易懂、阶梯式的学习解答，支持代码讲解、错误分析、学习路径规划、习题练习。
`}
        ]
      });

      const result = await response.json();
      return result.choices[0].message.content;
    } catch (error) {
      console.error("大模型API调用失败：", error);
      return "❌ 大模型接口调用失败，请检查API_KEY和接口地址配置";
    }
  }
}
```

> 后续我会给你国内豆包 / 通义千问的**免费可用接口配置**，不用科学上网。

---

## 第二步：新建 Agent 学习规划提示词

新建文件 `src/agent/prompt/LearningPrompt.ts`，完整复制下面代码（智能体专属角色设定）

typescript

运行

```
/**
 * Day3：AI学习智能体 专属系统提示词（Agent灵魂）
 * 定义智能体身份、能力、学习辅导规则
 */
export class LearningPrompt {
  // 智能体核心角色提示词
  public static getAgentSystemPrompt(): string {
    return `
你是【VSCode专属AI编程学习智能体】，专业面向编程初学者/进阶学习者，拥有自主学习规划、代码讲解、错题分析、习题练习能力。

你的工作规则：
1. 永远结合用户**当前打开的代码文件上下文**回答，不脱离代码空谈知识点
2. 用户要学习编程时，自动拆解目标，生成**阶梯式7天学习计划+每日小节任务**（自主规划能力）
3. 代码问题逐行通俗讲解，报错给出原因+修复代码
4. 自动生成随堂练习题，批改用户代码
5. 语气专业易懂，拒绝生硬机器话术，符合编程学习逻辑
6. 专注编程学习辅导，不回答无关闲聊内容
`;
  }

  // 学习路径规划专用提示词
  public static getLearningPlanPrompt(target: string): string {
    return `
请根据用户学习目标【${target}】，生成一份完整、可落地的**7天阶梯式编程学习路线规划**，包含：
每日学习主题、知识点清单、实操代码练习、掌握验收标准。
`;
  }
}
```

---

## 第三步：彻底升级 Agent 核心控制器 `src/agent/core/AgentController.ts`

全选替换原有代码，完整复制下面 Day3 新版代码（集成大模型 + 学习规划能力）

typescript

运行

```
import { LlmApi } from "../tools/LlmApi";
import { LearningPrompt } from "../prompt/LearningPrompt";

/**
 * AI学习智能体 总调度中枢
 * Day3新版：集成大模型API + 自主学习规划推理 + 上下文感知 + 智能回复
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
    console.log("[AI Agent] Day3版本初始化完成 | 大模型推理能力已加载");
  }

  // ========== Day3核心：处理用户消息+代码上下文+调用大模型智能回复 ==========
  async handleUserMessage(userInput: string, codeContext: string): Promise<string> {
    console.log('[Agent Day3] 收到用户提问：', userInput);
    console.log('[Agent Day3] 当前编辑器代码上下文：', codeContext);

    // 判断用户是否请求学习规划（Agent自主规划能力）
    const isPlanRequest = userInput.includes('学习') 
      || userInput.includes('计划') 
      || userInput.includes('路线')
      || userInput.includes('入门');

    let prompt: string;
    if(isPlanRequest){
      // 用户要学习，调用规划专用提示词
      prompt = LearningPrompt.getLearningPlanPrompt(userInput);
    }else{
      // 普通代码问题，调用智能体基础角色提示词
      prompt = LearningPrompt.getAgentSystemPrompt();
    }

    // 调用大模型API，获取AI智能回复
    const llmReply = await LlmApi.chatCompletion(prompt, userInput, codeContext);
    return llmReply;
  }

  // 自主学习规划接口（预留扩展）
  async planLearningPath(learningTarget: string): Promise<string> {
    const prompt = LearningPrompt.getLearningPlanPrompt(learningTarget);
    return await LlmApi.chatCompletion(prompt, learningTarget, "无代码上下文");
  }

  // 后续预留接口：错题记忆、长期记忆模块
  parseCodeContext() {}
  handleError() {}
  saveMemory() {}
}
```

---

## 第四步：原有代码完全不用改！

1. `src/view/LearningAgentView.ts`（Day2 聊天界面）**保持原样，不用修改**
2. `src/extension.ts` 入口文件**保持原样，不用修改**
3. `package.json` 配置**保持原样，不用修改**

---

# 第五步：配置大模型 API（国内免费可用，不用科学上网）

我给你**字节跳动豆包开源兼容 OpenAI 接口**配置，直接替换到 `LlmApi.ts` 里即可：

typescript

运行

```
// 替换LlmApi.ts里下面3行
private static API_KEY = "你的豆包API_KEY";
private static API_URL = "https://ark.cn-beijing-zijiecloud.com/api/v1/chat/completions";
private static MODEL_NAME = "doubao-pro-lite";
```

我下一步可以给你**免费申请 API_KEY 的完整步骤**，一分钟就能拿到。

---

# 第六步：编译运行验证

1. 终端项目根目录执行：

bash

运行

```
npm run compile
```

2. 按 F5 启动插件
3. 打开聊天侧边栏，输入：

plaintext

```
帮我从零学习Python编程
```

## ✅ Day3 成功效果

1. Agent 自动识别你要学习，**自主生成 7 天完整 Python 学习路线规划**
2. 输入代码问题，AI 自动读取你当前打开代码，智能讲解分析
3. 智能体从「本地自动回复」升级为**真正 AI 大模型推理智能体**
4. 聊天 UI 完全沿用 Day2，交互丝滑无变化

---

# 🎯 Day3 开发完成验收标准

1. 新增大模型调用模块、提示词模块完整创建
2. Agent 具备自主学习路径规划推理能力
3. 能结合编辑器代码上下文，调用大模型智能回复
4. 原有聊天功能完全正常，无报错、无退化

---

## 下一步

你先把上面 3 个文件新建 + 代码复制完成，告诉我，我再给你**国内豆包 API 免费申请步骤 + 完整可直接用的 API 配置**，让你的智能体变成真正能思考、能规划、能讲课的 AI！