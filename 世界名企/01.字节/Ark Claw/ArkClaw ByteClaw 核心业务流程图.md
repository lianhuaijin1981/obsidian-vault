ArkClaw / ByteClaw 核心业务流程图 - Obsidian双链版

--- 标签：#ArkClaw #ByteClaw #核心业务流程 #Mermaid流程图 #私有化部署 #业务流程梳理 关联笔记：[[ArkClaw ByteClaw 微服务拆分清单]] [[ArkClaw ByteClaw HLD概要设计文档]] [[AI智能体]] [[SkillHub技能市场]] ---

本文档包含平台 4 大核心业务场景的 Mermaid 标准流程图（可直接复制渲染），覆盖智能体对话、SkillHub 技能生命周期、任务调度、私有化租户隔离四大核心场景，适配 Obsidian 检索与双链关联，流程图可直接复制到 Markdown、语雀、飞书文档等工具使用。

# 一、核心业务流程图总览

覆盖平台 4 大核心业务场景：智能体对话执行、SkillHub 技能生命周期、任务调度执行、私有化租户隔离，所有流程图均采用 Mermaid 标准语法，可直接复制渲染。

# 二、核心业务流程图（可直接复制渲染）

## 1. 智能体对话执行流程图（SSE 流式）

**说明**：核心主链路，实现用户与 AI 智能体的流式对话，包含意图识别、技能调用、上下文记忆等核心能力，关联 [[agent-service]]、[[model-service]]、[[memory-service]] 等微服务。

```mermaid

flowchart TD
    A[用户发起对话] -- Web/飞书插件 --> B[API网关]
    B -- 鉴权/限流 --> C[agent-service 智能体服务]
    C -- 会话管理 --> D[意图识别 IntentParser]
    D -- 解析用户指令 --> E{是否需要调用Skill?}
    E -- 是 --> F[skill-service 技能校验]
    F -- 权限/依赖校验 --> G[sandbox-service 安全执行]
    G -- 技能执行结果 --> H[结果聚合与格式化]
    E -- 否 --> I[model-service 模型调度]
    I -- 多模型路由/流式输出 --> J[memory-service 上下文存储]
    H & J -- 整合结果 --> K[SSE 流式推送]
    K -- 打字机效果 --> L[前端展示]
    L -- 用户继续提问/结束 --> A
    
```

**关键特性关联**：SSE 流式输出、意图识别、上下文记忆（[[memory-service]]）、多模型路由（[[model-service]]）、技能安全执行（[[sandbox-service]]）。

## 2. SkillHub 技能市场生命周期流程图

**说明**：覆盖技能从创建、调试、审核到上架、调用、更新的全流程，关联 [[skill-service]]、[[sandbox-service]]、[[audit-service]]，贴合前序微服务拆分逻辑。

```mermaid

flowchart TD
    A[开发者创建技能] -- 填写元信息/配置参数 --> B[skill-service 技能管理]
    B -- 生成技能模板 --> C[sandbox-service 沙箱调试]
    C -- 执行测试 --> D{调试通过?}
    D -- 否 --> E[修改代码/参数 重新调试]
    E -- 重新提交 --> C
    D -- 是 --> F[提交审核流程]
    F -- 提交至 --> G[audit-service 安全扫描/审核]
    G -- 审核校验 --> H{审核通过?}
    H -- 否 --> I[驳回 修改后重新提交]
    I -- 重新提交 --> F
    H -- 是 --> J[技能上架 SkillHub]
    J -- 用户安装/授权 --> K[task-service/agent-service 调用]
    K -- 调用统计 --> L[版本管理/更新]
    L -- 下架/迭代 --> M[技能归档/删除]
    
```

## 3. 任务调度与执行流程图

**说明**：覆盖即时、定时、触发型三种任务，关联 [[task-service]]、[[sandbox-service]]、[[notify-service]]，支持 DAG 工作流编排，保障任务幂等性与可追溯。

```mermaid

flowchart TD
    A[用户创建任务] -- 即时/定时/触发型 --> B[task-service 任务服务]
    B -- 持久化任务信息 --> C[MySQL 存储]
    B -- 调度分配 --> D[Redis 队列/优先级排序]
    D -- 任务类型判断 --> E{任务类型}
    E -- 即时任务 --> F[sandbox-service 执行]
    E -- 定时任务 --> G[Cron 表达式解析]
    E -- 触发任务 --> H[事件监听/API触发]
    G -- 到达执行时间 --> F
    H -- 触发条件满足 --> F
    F -- 技能/Agent 执行 --> I[执行结果记录]
    I -- 执行成功 --> J[notify-service 结果推送]
    I -- 执行失败 --> K[重试机制/手动终止]
    J -- 飞书/邮件/站内信 --> L[用户接收结果]
    K -- 重试次数耗尽 --> M[任务失败归档]
    
```

## 4. 私有化租户隔离与权限流程图（ByteClaw 专属）

**说明**：ByteClaw 私有化版核心流程，实现租户隔离、资源配额、权限管控，关联 [[tenant-isolation-service]]、[[uc-service]]、[[audit-service]]，符合合规要求。

```mermaid

flowchart TD
    A[租户登录] -- 飞书SSO/OIDC --> B[uc-service 身份认证]
    B -- 租户校验 --> C[tenant-isolation-service 隔离校验]
    C -- 租户类型判断 --> D{租户模式}
    D -- 公有云 ArkClaw --> E[逻辑隔离（tenant_id 区分）]
    D -- 私有化 ByteClaw --> F[物理隔离（独立库/集群）]
    E & F -- RBAC 权限校验 --> G[资源配额检查]
    G -- 配额充足 --> H[操作核心业务（Agent/Skill/Task）]
    G -- 配额不足 --> I[提示资源不足]
    H -- 操作记录 --> J[audit-service 审计日志]
    H -- 操作结果 --> K[返回租户用户]
    J -- 不可篡改日志 --> L[合规报表生成]
   
```

# 三、核心业务流程说明（文档可直接引用）

## 1. 智能体对话执行流程（关键特性）

- SSE 流式输出：服务端主动推送，前端实现打字机效果，提升用户交互体验，避免页面卡顿。
    
- 意图识别：拆解用户复杂指令，匹配对应技能或模型，关联 [[agent-service]] 核心能力。
    
- 上下文管理：由 [[memory-service]] 负责存储多轮会话记忆，支持向量检索，实现长时记忆功能。
    
- 多模型路由：[[model-service]] 根据任务类型、负载、成本，自动选择最优模型，支持熔断降级。
    

## 2. SkillHub 技能生命周期流程（关键特性）

- 安全沙箱：[[sandbox-service]] 实现技能代码隔离执行，防止恶意代码影响平台稳定性，保障核心服务安全。
    
- 审核机制：[[audit-service]] 负责技能安全扫描、内容检测，确保符合合规要求，避免违规内容。
    
- 版本管理：支持技能版本回滚、依赖管理，可根据用户反馈迭代优化技能功能。
    

## 3. 任务调度执行流程（关键特性）

- 分布式调度：基于 Redis 实现分布式锁，保证任务幂等性，避免重复执行。
    
- DAG 工作流：支持条件分支、并行执行、子流程嵌套，适配复杂业务场景。
    
- 失败重试：可配置重试次数与间隔，失败后自动触发通知，确保任务执行成功率。
    

## 4. 私有化租户隔离流程（ByteClaw 专属）

- 双模式隔离：公有云 ArkClaw 采用逻辑隔离（tenant_id 区分），私有化 ByteClaw 采用物理隔离（独立库/集群）。
    
- 资源管控：[[tenant-isolation-service]] 实现租户资源配额管理，限制 CPU、内存、Token 使用量。
    
- 合规审计：[[audit-service]] 记录所有操作，日志不可篡改，满足等保三级及企业合规要求。
    

# 四、流程交付物清单

- 智能体对话执行流程（含 SSE 流式输出）
    
- SkillHub 技能市场生命周期流程
    
- 任务调度与执行流程（即时/定时/触发型）
    
- 私有化租户隔离与权限流程
    

**使用说明**：所有 Mermaid 流程图可直接复制到 Obsidian、Markdown、语雀、飞书文档等工具，一键渲染；流程说明可直接引用到产品文档、技术文档中，适配 [[ArkClaw]] 公有云版与 [[ByteClaw]] 私有化版。