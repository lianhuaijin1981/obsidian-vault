src/
├── main.ts                       # 项目入口、CLI 初始化、总调度器
├── QueryEngine.ts                 # LLM 推理中枢：CoT、工具调用、上下文、Token 预算
├── ToolSystem.ts                  # 工具系统总入口：注册、调度、权限校验
├── PermissionGate.ts              # 6级权限体系、沙箱、高危操作拦截、反注入
├── config/
│   ├── constants.ts               # 全局常量：Token上限、超时、路径黑名单
│   ├── model.ts                   # 内部模型代号：Opus/Sonnet/Haiku/Mythos
│   └── safety.ts                  # 安全规则：命令黑名单、敏感文件、网络限制
├── prompt/
│   ├── system/                    # 324条官方系统提示词本体
│   │   ├── core.ts                # 身份、行为约束、反过度工程
│   │   ├── tools.ts               # 工具调用规则
│   │   ├── safety.ts              # 安全与权限提示词
│   │   ├── agent.ts               # 子Agent角色定义
│   │   └── kairos.ts              # 常驻Agent系统提示
│   ├── skills/                    # 内置技能模板：/review /plan /simplify
│   └── templates/                 # 输出格式、代码风格、结构化回复模板
├── agent/
│   ├── PlanAgent.ts               # 任务规划：拆解步骤、依赖、优先级
│   ├── ExploreAgent.ts            # 代码库探索：架构、依赖、调用链
│   ├── ReviewAgent.ts             # 代码评审：正确性/安全/性能/规范
│   ├── TestAgent.ts               # 测试生成、运行、修复
│   └── BatchAgent.ts               # 批量并行任务调度
├── assistant/
│   ├── kairos/                    # KAIROS 主动常驻Agent核心
│   │   ├── daemon.ts               # 后台守护进程、潜行模式
│   │   ├── tick.ts                 # 5分钟心跳巡检机制
│   │   ├── auto-dream.ts           # 记忆整合、压缩、修剪
│   │   ├── scheduler.ts            # 定时任务、事件驱动、优先级队列
│   │   └── focus.ts                # 用户焦点感知、权限自适应
│   ├── memory.ts                   # MEMORY.md 读写、结构化、持久化
│   └── context.ts                  # 上下文压缩、历史管理、回滚
├── tools/
│   ├── FileTool.ts                 # 文件读/写/编辑、最小修改原则
│   ├── BashTool.ts                 # 终端命令执行、沙箱、超时控制
│   ├── GitTool.ts                  # Git 全流程、安全协议、PR 生成
│   ├── SearchTool.ts               # grep/glob 语义搜索
│   ├── WebTool.ts                  # 网页抓取、API 调用（需授权）
│   └── SecretScanTool.ts           # 密钥、凭证、敏感信息检测
├── commands/
│   ├── slash.ts                    # 所有斜杠命令实现：/plan /review /commit...
│   ├── model.ts                    # 模型切换、effort 深度控制
│   ├── permission.ts               # 权限等级切换、沙箱配置
│   └── kairos.ts                   # KAIROS 启动/停止/状态查看
├── context/
│   ├── compressor.ts               # 上下文智能压缩
│   ├── history.ts                  # 会话历史管理
│   └── token.ts                    # Token 计算、预算控制
├── memory/
│   ├── index.ts                    # 长期记忆索引
│   ├── persist.ts                  # 磁盘持久化
│   └── prune.ts                    # 记忆修剪、去重
└── utils/
    ├── logger.ts                   # 日志、审计、操作留痕
    ├── error.ts                    # 错误处理、重试、降级
    ├── path.ts                     # 路径安全校验、防目录穿越
    └── format.ts                   # 输出格式化、代码高亮


src/ 
├── main.tsx # 入口（4.6万行，QueryEngine 核心） 
├── QueryEngine.ts # LLM 调度、CoT、工具调用、上下文管理 
├── ToolSystem.ts # 40+ 工具系统（File/Bash/Git/Web） 
├── PermissionGate.ts # 6级权限、沙箱、安全校验 
├── assistant/ # KAIROS 主动常驻 Agent（核心） │ 
├── kairos/ # 心跳、Auto-Dream、后台任务 │ 
├── tick.ts # <tick> 5分钟巡检 │ 
└── auto-dream.ts # 记忆整合、修剪、持久化 
├── commands/ # 50+ 斜杠命令（/review /plan /test）
├── tools/ # 40+ 工具实现（file, bash, git, web, grep...） 
├── context/ # 上下文压缩、历史管理、MEMORY.md 
├── agent/ # 多Agent：Plan/Explore/Review/Test 
├── prompt/ # 324条系统提示词、角色、约束、规则 
├── memory/ # KAIROS 长期记忆、项目知识库 
└── utils/ # 日志、缓存、Token计算、错误处理