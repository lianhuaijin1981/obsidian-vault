OpenClaw 是基于 **TypeScript + Node.js 22+** 的自托管 AI Agent 框架，核心是 **Gateway + Agent Runtime + Skills + Memory** 四层架构，严格遵循 **ReAct 范式**，实现**思考 - 行动 - 观察 - 记忆**闭环。下面按**入口→Gateway→Agent→工具→记忆→安全**逐模块拆解代码与底层原理。

---

### 一、项目入口与启动流程（`src/main.ts`）

#### 1. 入口代码（核心片段）

typescript

运行

```
// src/main.ts
import { Gateway } from './gateway';
import { Config } from './config';
import { Logger } from './utils/logger';

async function main() {
  // 1. 加载配置（环境变量+配置文件）
  const config = await Config.load();
  Logger.info(`OpenClaw v${config.version} starting...`);

  // 2. 初始化Gateway（控制平面核心）
  const gateway = new Gateway(config);
  await gateway.start(); // 启动WebSocket服务 ws://127.0.0.1:18789

  // 3. 加载Channel适配器（Telegram/WhatsApp/Discord等）
  await gateway.loadChannels();

  // 4. 启动Agent运行时
  await gateway.startAgentRuntime();

  Logger.info('OpenClaw ready 🦞');
}

main().catch(Logger.error);
```

#### 2. 底层原理

- **技术栈**：TypeScript ESM + Node.js 22+ + pnpm monorepo + tsdown 打包
- **启动逻辑**：配置加载 → Gateway 初始化 → 通道接入 → Agent 启动 → 进入事件循环
- **设计思想**：**控制面与数据面分离**，Gateway 是中心 Hub，所有通道 / 工具 / Agent 都是 “辐条”

---

### 二、Gateway 控制平面（`src/gateway/`）：消息路由与调度核心

#### 1. 核心类 `Gateway`（`src/gateway/gateway.ts`）

typescript

运行

```
// src/gateway/gateway.ts
export class Gateway {
  private wsServer: WebSocketServer;
  private channels: Map<string, ChannelAdapter>;
  private agentRuntime: AgentRuntime;
  private memory: MemorySystem;
  private queue: TaskQueue;

  constructor(config: Config) {
    // 初始化WebSocket服务（默认18789端口）
    this.wsServer = new WebSocketServer({ port: config.port });
    // 初始化任务队列（FIFO+优先级调度）
    this.queue = new TaskQueue({ concurrency: config.concurrency });
    // 初始化记忆系统
    this.memory = new MemorySystem(config.memory);
    // 初始化Agent运行时
    this.agentRuntime = new AgentRuntime(config.agent, this.memory);
  }

  async start() {
    // WebSocket连接处理
    this.wsServer.on('connection', (ws) => {
      ws.on('message', async (data) => {
        const message = JSON.parse(data.toString());
        // 消息标准化：统一所有平台消息格式
        const normalized = await this.normalizeMessage(message);
        // 入队调度
        this.queue.add(async () => {
          await this.routeMessage(normalized);
        });
      });
    });
  }

  // 消息路由：决定交给哪个Agent/技能处理
  private async routeMessage(msg: NormalizedMessage) {
    // 1. 会话解析：确定sessionId（用户+通道+设备）
    const session = await this.memory.resolveSession(msg);
    // 2. 交给Agent处理
    const response = await this.agentRuntime.processMessage(session, msg);
    // 3. 回写通道
    await this.sendToChannel(msg.channelId, response);
    // 4. 持久化记忆
    await this.memory.persist(session, msg, response);
  }
}
```

#### 2. 底层机制

- **消息标准化**：所有平台（Telegram/WhatsApp/Discord）消息统一为 `NormalizedMessage` 结构（`id/channelId/sessionId/text/attachments/metadata`），屏蔽平台差异
- **任务队列**：基于 `p-limit` 实现并发控制，支持**优先级调度 + 重试 + 超时**，避免系统过载
- **会话隔离**：按 `sessionId` 严格隔离上下文，实现多用户 / 多通道并行
- **通信协议**：WebSocket 双向通信，支持**流式响应 + 心跳 + 重连**，低延迟实时交互

---

### 三、Agent Runtime（`src/agent/`）：决策与推理引擎（Pi Agent Core）

#### 1. 核心循环 `agentLoop`（`src/agent/agent.ts`）

typescript

运行

```
// src/agent/agent.ts
export class AgentRuntime {
  private modelResolver: ModelResolver;
  private promptBuilder: PromptBuilder;
  private toolExecutor: ToolExecutor;

  async processMessage(session: Session, msg: NormalizedMessage): Promise<Response> {
    let finalResponse: Response;
    // ReAct循环：思考→行动→观察→记忆，直到完成任务
    while (true) {
      // 阶段1：上下文组装（核心：动态Prompt+记忆检索）
      const context = await this.buildContext(session, msg);
      // 阶段2：模型调用（流式+智能路由）
      const llmResponse = await this.modelResolver.invoke(context);
      // 阶段3：解析响应（判断是纯文本还是工具调用）
      const parsed = this.parseResponse(llmResponse);
      // 阶段4：执行工具（如果需要）
      if (parsed.toolCalls) {
        const toolResults = await this.toolExecutor.execute(parsed.toolCalls);
        // 工具结果加入上下文，继续循环
        msg = this.mergeToolResults(msg, toolResults);
        continue;
      }
      // 纯文本响应：结束循环
      finalResponse = parsed.textResponse;
      break;
    }
    return finalResponse;
  }
}
```

#### 2. 关键子模块拆解

##### 2.1 上下文组装（`PromptBuilder`）

typescript

运行

```
// src/agent/prompt-builder.ts
async buildContext(session: Session, msg: NormalizedMessage): Promise<Context> {
  // 1. 加载短期记忆（最近10轮对话）
  const shortTerm = await this.memory.getShortTerm(session.id);
  // 2. 语义检索长期记忆（基于问题embedding）
  const longTerm = await this.memory.searchSemantic(session.id, msg.text);
  // 3. 动态系统提示：融合Agent配置+可用工具+用户偏好
  const systemPrompt = await this.generateSystemPrompt(session, longTerm);
  // 4. 上下文窗口防护：Token优化（重要性+时效性加权）
  const optimized = this.optimizeContext(systemPrompt, shortTerm, msg);
  return optimized;
}

// 上下文优化算法（核心公式）
optimizeContext(system: string, history: Message[], query: Message): Context {
  // RetainedContext = argmax[α·Importance(C)+β·Recency(C)]，约束Token≤Wmax
  const tokens = this.tokenizer.count(system + history.join('') + query.text);
  if (tokens > this.maxTokens) {
    // 优先保留系统提示→最新消息→重要历史→压缩冗余
    return this.compressContext(system, history, query);
  }
  return { system, history, query };
}
```

**原理**：**三级记忆 + 上下文窗口防护**，用 ** 重要性 (α)+ 时效性 (β)** 加权选择保留内容，避免溢出

##### 2.2 模型解析与智能路由（`ModelResolver`）

typescript

运行

```
// src/agent/model-resolver.ts
class ModelResolver {
  private models: Map<string, LLMProvider>; // OpenAI/Claude/Gemini/本地模型
  async invoke(context: Context): Promise<LLMResponse> {
    // 1. 任务分析：复杂度/类型/Token预算
    const task = this.analyzeTask(context);
    // 2. 模型匹配：按能力/成本/延迟筛选候选
    const candidates = this.matchModels(task);
    // 3. 动态分级：简单任务用低成本模型，复杂用强模型
    const model = this.selectBestModel(candidates, task);
    // 4. 流式调用+容错：五级渐进式容错
    return await this.invokeWithRetry(model, context);
  }

  // 五级容错（核心）
  private async invokeWithRetry(model: LLMProvider, ctx: Context) {
    try {
      return await model.stream(ctx);
    } catch (e) {
      // 1. 压缩上下文 2. 截断冗余 3. 切API Key 4. 关复杂推理 5. 切备用模型
      return await this.fallbackChain(model, ctx, e);
    }
  }
}
```

**原理**：**任务感知路由 + 五级渐进容错**，保障高可用与成本最优

##### 2.3 工具调用与并行执行（`ToolExecutor`）

typescript

运行

```
// src/agent/tool-executor.ts
async execute(toolCalls: ToolCall[]): Promise<ToolResult[]> {
  // 1. 构建DAG：分析工具依赖，无依赖则并行
  const dag = this.buildDAG(toolCalls);
  // 2. 并行执行（借鉴LLMCompiler）
  const results = await Promise.all(
    dag.roots.map(async (node) => this.executeToolNode(node))
  );
  // 3. 结果聚合
  return this.aggregateResults(results);
}

// 工具沙箱执行（核心安全机制）
private async executeToolNode(node: ToolNode): Promise<ToolResult> {
  // 所有工具在独立Docker沙箱中运行，与宿主隔离
  const sandbox = await Sandbox.create(node.tool.type);
  try {
    return await sandbox.run(node.tool, node.params);
  } finally {
    await sandbox.destroy(); // 执行后销毁沙箱
  }
}
```

**原理**：**DAG 并行调度 + Docker 沙箱隔离**，既提升效率又保障安全

---

### 四、Skills 技能系统（`src/skills/`）：执行单元

#### 1. 技能结构与加载

typescript

运行

```
// src/skills/skill-manager.ts
class SkillManager {
  private skills: Map<string, Skill>;
  async loadSkills() {
    // 加载三类技能：内置→项目→工作区，冲突时“最后写入胜出”
    const paths = [
      './skills/bundled', // 内置技能（75+：shell/文件/浏览器/API）
      './.agents/skills', // 项目技能
      './skills' // 工作区技能（用户自定义）
    ];
    for (const path of paths) {
      const skills = await this.loadSkillFolder(path);
      skills.forEach(skill => this.skills.set(skill.id, skill));
    }
  }

  // 技能资格验证（安全检查）
  private validateSkill(skill: Skill): boolean {
    // 检查：启用状态→允许列表→依赖（二进制/环境/配置）→OS兼容
    return skill.enabled &&
      this.isAllowed(skill) &&
      this.checkDependencies(skill.requires) &&
      this.checkOS(skill.os);
  }
}
```

**原理**：**三层技能优先级 + 资格验证**，灵活扩展且安全可控

---

### 五、Memory 记忆系统（`src/memory/`）：三级存储架构

#### 1. 三级记忆实现

typescript

运行

```
// src/memory/memory-system.ts
class MemorySystem {
  // 短期：内存（上下文窗口）
  private shortTerm: Map<string, Message[]>;
  // 中期：JSONL文件（会话历史，增量存储）
  private mediumTerm: MediumTermStorage;
  // 长期：SQLite+sqlite-vec（向量数据库，语义检索）
  private longTerm: LongTermVectorDB;

  // 语义检索（核心）
  async searchSemantic(sessionId: string, query: string): Promise<Memory[]> {
    // 1. 生成查询embedding
    const embedding = await this.embeddingModel.encode(query);
    // 2. 向量相似度搜索（余弦距离）
    return await this.longTerm.search(sessionId, embedding, { topK: 5 });
  }

  // 持久化：三级同步
  async persist(session: Session, input: Message, output: Response) {
    // 1. 更新短期记忆
    this.shortTerm.get(session.id)?.push(input, output);
    // 2. 追加到中期（JSONL）
    await this.mediumTerm.append(session.id, { input, output });
    // 3. 生成向量并写入长期
    const embedding = await this.embeddingModel.encode(output.text);
    await this.longTerm.insert(session.id, output.text, embedding);
  }
}
```

**原理**：**三级混合存储**：短期（内存，低延迟）→中期（文件，完整历史）→长期（向量库，语义检索），兼顾速度与能力

---

### 六、安全与沙箱（`src/sandbox/`）：执行隔离

#### 1. 沙箱核心代码

typescript

运行

```
// src/sandbox/sandbox.ts
export class Sandbox {
  static async create(type: 'node'|'python'|'generic'): Promise<Sandbox> {
    // 拉取专用Docker镜像（node-sandbox/python-sandbox/generic-sandbox）
    const image = `openclaw/sandbox-${type}:latest`;
    await Docker.pull(image);
    // 创建容器：网络禁用+权限最小化+资源限制
    const container = await Docker.createContainer({
      image,
      network: 'none', // 禁用网络（可配置）
      user: 'nobody', // 非root用户
      memory: '512m', // 内存限制
      cpus: 1, // CPU限制
      readonly: true // 只读文件系统
    });
    return new Sandbox(container);
  }

  async run(tool: string, params: any): Promise<ToolResult> {
    // 在容器内执行工具代码，捕获输出/错误/退出码
    const { stdout, stderr, exitCode } = await this.container.exec(
      `node /app/skill.js ${JSON.stringify(params)}`
    );
    return { success: exitCode === 0, stdout, stderr };
  }
}
```

**原理**：**Docker 容器级隔离**，禁用网络、最小权限、资源限制，彻底防止恶意代码逃逸

---

### 七、核心技术原理总览

1. **架构范式**：**Hub-and-Spoke + ReAct 闭环**，控制面（Gateway）与数据面（Agent/Skills）分离
2. **记忆机制**：**三级存储 + 向量检索 + 上下文防护**，解决长时记忆与上下文溢出问题
3. **推理调度**：**任务感知模型路由 + DAG 并行工具调用 + 五级容错**，高效可靠
4. **安全设计**：**Docker 沙箱 + 技能验证 + 会话隔离**，本地优先、数据可控
5. **扩展性**：**插件化技能 + 多通道适配 + 多模型支持**，生态丰富

---

### 八、代码执行全流程（一句话总结）

消息→通道适配器→Gateway 标准化→会话解析→Agent 上下文组装（记忆检索 + 动态 Prompt）→模型路由调用→解析响应→工具 DAG 并行执行（沙箱）→结果聚合→回写通道→三级记忆持久化→完成。

需要我把以上内容整理成一份可直接对照源码的**逐文件逐函数关键代码清单**，并标注每个模块的核心原理与断点调试建议吗？