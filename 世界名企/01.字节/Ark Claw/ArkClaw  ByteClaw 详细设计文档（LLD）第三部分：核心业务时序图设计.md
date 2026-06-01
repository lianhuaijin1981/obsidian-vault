# ArkClaw / ByteClaw 详细设计文档（LLD）

## 第三部分：核心业务时序图设计

本文档基于前面的接口设计、数据库表结构，梳理 **3 大核心业务场景** 的时序流程，明确各微服务、数据库、中间件的交互逻辑，确保业务流程可落地、可追溯，贴合实际开发实现。所有时序图遵循 UML 规范，清晰标注各环节的输入输出、异常处理，与前文的接口、表结构完全对齐。

---

# 1. 核心时序图通用说明

## 1.1 参与角色（微服务 / 组件）

- 前端：Web 端 / 飞书插件，发起用户操作请求
- API 网关：统一入口，鉴权、限流、路由转发
- 各微服务：uc-service（用户）、agent-service（智能体）、skill-service（技能）、task-service（任务）、model-service（模型）、sandbox-service（沙箱）等
- 数据存储：MySQL、MongoDB、Milvus、Redis
- 中间件：Kafka（消息队列）、Nacos（服务注册发现）

## 1.2 时序规范

- 实线箭头：同步调用（等待返回结果）
- 虚线箭头：异步调用（不等待返回，通过回调 / 消息通知）
- 异常分支：标注错误场景及处理逻辑（如 Token 过期、技能执行失败）
- 数据交互：明确每个步骤的请求参数、返回数据，关联前文接口设计
- 存储操作：标注每个步骤对应的数据库 / 集合 / 表操作，关联前文表结构

---

# 2. 核心业务时序图设计

## 2.1 智能体流式对话时序图（核心场景）

### 场景说明

用户通过前端发起智能体对话请求，系统采用 SSE 流式返回响应，同步记录对话历史、计算 Token 消耗，更新智能体记忆向量，全程保障高可用、低延迟。

预览

查看代码

MySQLRedisMilvusMongoDBmodel-serviceagent-serviceAPI网关前端MySQLRedisMilvusMongoDBmodel-serviceagent-serviceAPI网关前端请求参数：agentId、sessionId、query、X-Tenant-Id、Authorizationalt[Token无效/限流触发]loop[流式返回]发起流式对话请求(GET /api/v1/agent/chat/stream)1. 校验Token有效性（Redis查询auth:token:{userId}）2. 校验租户权限、限流控制返回401/429错误转发请求（携带租户ID、用户ID）查询智能体配置（agent表、agent_prompt表）返回智能体信息（默认模型ID、系统提示词）检索智能体记忆向量（根据agentId、query）返回相关记忆内容组装Prompt（系统提示词+历史记忆+用户query）调用模型流式接口（携带Prompt、模型ID）查询模型配置（model_config表）返回模型endpoint、密钥（解密）调用第三方模型API（流式请求）逐段返回模型响应（SSE）转发流式响应推送SSE消息（逐字显示）写入对话历史（chat_history集合）写入对话消息（chat_message表）上报Token消耗更新模型调用记录（model_call_record表）、扣减配额（model_quota表）生成用户query向量，更新智能体记忆（agent_memory集合）更新会话上下文缓存（session:context:{sessionId}）模型调用完成（返回总Token消耗）流式响应结束（EOF）流式对话结束

```
sequenceDiagram
    participant 前端
    participant API网关
    participant agent-service
    participant model-service
    participant MongoDB
    participant Milvus
    participant Redis
    participant MySQL

    %% 1. 前置鉴权
    前端->>API网关: 发起流式对话请求(GET /api/v1/agent/chat/stream)
    note over 前端,API网关: 请求参数：agentId、sessionId、query、X-Tenant-Id、Authorization
    API网关->>API网关: 1. 校验Token有效性（Redis查询auth:token:{userId}）
    API网关->>API网关: 2. 校验租户权限、限流控制
    alt Token无效/限流触发
        API网关-->>前端: 返回401/429错误
        end
    API网关->>agent-service: 转发请求（携带租户ID、用户ID）

    %% 2. 智能体预处理
    agent-service->>MySQL: 查询智能体配置（agent表、agent_prompt表）
    MySQL-->>agent-service: 返回智能体信息（默认模型ID、系统提示词）
    agent-service->>Milvus: 检索智能体记忆向量（根据agentId、query）
    Milvus-->>agent-service: 返回相关记忆内容
    agent-service->>agent-service: 组装Prompt（系统提示词+历史记忆+用户query）

    %% 3. 模型调用（流式）
    agent-service->>model-service: 调用模型流式接口（携带Prompt、模型ID）
    model-service->>MySQL: 查询模型配置（model_config表）
    MySQL-->>model-service: 返回模型endpoint、密钥（解密）
    model-service->>model-service: 调用第三方模型API（流式请求）
    loop 流式返回
        model-service-->>agent-service: 逐段返回模型响应（SSE）
        agent-service-->>API网关: 转发流式响应
        API网关-->>前端: 推送SSE消息（逐字显示）
    end

    %% 4. 数据持久化
    agent-service->>MongoDB: 写入对话历史（chat_history集合）
    agent-service->>MySQL: 写入对话消息（chat_message表）
    agent-service->>model-service: 上报Token消耗
    model-service->>MySQL: 更新模型调用记录（model_call_record表）、扣减配额（model_quota表）
    agent-service->>Milvus: 生成用户query向量，更新智能体记忆（agent_memory集合）
    agent-service->>Redis: 更新会话上下文缓存（session:context:{sessionId}）

    %% 5. 流程结束
    model-service-->>agent-service: 模型调用完成（返回总Token消耗）
    agent-service-->>API网关: 流式响应结束（EOF）
    API网关-->>前端: 流式对话结束
```

MySQLRedisMilvusMongoDBmodel-serviceagent-serviceAPI网关前端MySQLRedisMilvusMongoDBmodel-serviceagent-serviceAPI网关前端请求参数：agentId、sessionId、query、X-Tenant-Id、Authorizationalt[Token无效/限流触发]loop[流式返回]发起流式对话请求(GET /api/v1/agent/chat/stream)1. 校验Token有效性（Redis查询auth:token:{userId}）2. 校验租户权限、限流控制返回401/429错误转发请求（携带租户ID、用户ID）查询智能体配置（agent表、agent_prompt表）返回智能体信息（默认模型ID、系统提示词）检索智能体记忆向量（根据agentId、query）返回相关记忆内容组装Prompt（系统提示词+历史记忆+用户query）调用模型流式接口（携带Prompt、模型ID）查询模型配置（model_config表）返回模型endpoint、密钥（解密）调用第三方模型API（流式请求）逐段返回模型响应（SSE）转发流式响应推送SSE消息（逐字显示）写入对话历史（chat_history集合）写入对话消息（chat_message表）上报Token消耗更新模型调用记录（model_call_record表）、扣减配额（model_quota表）生成用户query向量，更新智能体记忆（agent_memory集合）更新会话上下文缓存（session:context:{sessionId}）模型调用完成（返回总Token消耗）流式响应结束（EOF）流式对话结束

![](//lf-flow-web-cdn.doubao.com/obj/flow-doubao/doubao/chat/static/image/logo-icon-white-bg.2aa9f7fa.png)


### 关键说明

1. 流式对话核心依赖 SSE 协议，确保前端实时接收响应，提升用户体验；
2. 智能体记忆检索优先从 Milvus 获取，减少重复对话，提升响应相关性；
3. Token 消耗实时上报，同步扣减租户配额，避免超量使用；
4. 对话历史同时写入 MySQL（结构化消息）和 MongoDB（完整会话），兼顾查询效率与数据完整性。

## 2.2 技能调用（沙箱执行）时序图

### 场景说明

智能体 / 任务触发技能调用，系统通过沙箱执行技能代码，严格控制资源（CPU / 内存 / 超时），执行完成后返回结果，同步记录执行日志与审计信息。

预览

查看代码

audit-service调用方RedisMongoDBMySQLMinIO/OSSsandbox-serviceskill-service调用方(agent/task)audit-service调用方RedisMongoDBMySQLMinIO/OSSsandbox-serviceskill-service调用方(agent/task)请求参数：skillId、version、inputParams、tenantIdalt[技能未上架/版本禁用]alt[锁获取失败（并发限制）]请求参数：codeContent、inputParams、memory、timeoutalt[执行超时/资源超限/代码异常]调用技能执行接口（POST /api/v1/skill/exec）查询技能信息（skill表、skill_version表）返回技能配置（代码路径、运行环境、资源限制）返回403错误（技能不可用）下载技能代码包（根据code_path）返回代码包（zip格式）解析代码包，提取入口函数、依赖包获取分布式锁（lock:skill:{skillId}:{execId}）返回503错误（请稍后重试）发起沙箱执行请求（携带代码、参数、资源限制）1. 创建隔离容器（gVisor），配置资源限制2. 安装依赖包，初始化运行环境3. 执行代码，监控CPU/内存使用返回执行失败（错误信息）释放分布式锁返回执行失败结果返回执行结果（outputResult）释放分布式锁写入沙箱执行记录（sandbox_exec_record表）写入技能调试日志（skill_debug_log集合）更新技能安装统计（skill表installed_count）组装执行结果（格式化输出）返回技能执行成功结果上报技能执行审计日志写入操作审计表（audit_operation_log表）

```
sequenceDiagram
    participant 调用方(agent/task)
    participant skill-service
    participant sandbox-service
    participant MinIO/OSS
    participant MySQL
    participant MongoDB
    participant Redis

    %% 1. 技能调用发起
    调用方->>skill-service: 调用技能执行接口（POST /api/v1/skill/exec）
    note over 调用方,skill-service: 请求参数：skillId、version、inputParams、tenantId
    skill-service->>MySQL: 查询技能信息（skill表、skill_version表）
    MySQL-->>skill-service: 返回技能配置（代码路径、运行环境、资源限制）
    alt 技能未上架/版本禁用
        skill-service-->>调用方: 返回403错误（技能不可用）
        end

    %% 2. 技能代码获取
    skill-service->>MinIO/OSS: 下载技能代码包（根据code_path）
    MinIO/OSS-->>skill-service: 返回代码包（zip格式）
    skill-service->>skill-service: 解析代码包，提取入口函数、依赖包

    %% 3. 沙箱执行准备
    skill-service->>Redis: 获取分布式锁（lock:skill:{skillId}:{execId}）
    alt 锁获取失败（并发限制）
        skill-service-->>调用方: 返回503错误（请稍后重试）
        end
    skill-service->>sandbox-service: 发起沙箱执行请求（携带代码、参数、资源限制）
    note over skill-service,sandbox-service: 请求参数：codeContent、inputParams、memory、timeout

    %% 4. 沙箱安全执行
    sandbox-service->>sandbox-service: 1. 创建隔离容器（gVisor），配置资源限制
    sandbox-service->>sandbox-service: 2. 安装依赖包，初始化运行环境
    sandbox-service->>sandbox-service: 3. 执行代码，监控CPU/内存使用
    alt 执行超时/资源超限/代码异常
        sandbox-service-->>skill-service: 返回执行失败（错误信息）
        skill-service->>Redis: 释放分布式锁
        skill-service-->>调用方: 返回执行失败结果
        end
    sandbox-service-->>skill-service: 返回执行结果（outputResult）

    %% 5. 结果处理与日志记录
    skill-service->>Redis: 释放分布式锁
    skill-service->>MySQL: 写入沙箱执行记录（sandbox_exec_record表）
    skill-service->>MongoDB: 写入技能调试日志（skill_debug_log集合）
    skill-service->>MySQL: 更新技能安装统计（skill表installed_count）
    skill-service->>skill-service: 组装执行结果（格式化输出）
    skill-service-->>调用方: 返回技能执行成功结果

    %% 6. 审计日志上报
    skill-service->>audit-service: 上报技能执行审计日志
    audit-service->>MySQL: 写入操作审计表（audit_operation_log表）
```

audit-service调用方RedisMongoDBMySQLMinIO/OSSsandbox-serviceskill-service调用方(agent/task)audit-service调用方RedisMongoDBMySQLMinIO/OSSsandbox-serviceskill-service调用方(agent/task)请求参数：skillId、version、inputParams、tenantIdalt[技能未上架/版本禁用]alt[锁获取失败（并发限制）]请求参数：codeContent、inputParams、memory、timeoutalt[执行超时/资源超限/代码异常]调用技能执行接口（POST /api/v1/skill/exec）查询技能信息（skill表、skill_version表）返回技能配置（代码路径、运行环境、资源限制）返回403错误（技能不可用）下载技能代码包（根据code_path）返回代码包（zip格式）解析代码包，提取入口函数、依赖包获取分布式锁（lock:skill:{skillId}:{execId}）返回503错误（请稍后重试）发起沙箱执行请求（携带代码、参数、资源限制）1. 创建隔离容器（gVisor），配置资源限制2. 安装依赖包，初始化运行环境3. 执行代码，监控CPU/内存使用返回执行失败（错误信息）释放分布式锁返回执行失败结果返回执行结果（outputResult）释放分布式锁写入沙箱执行记录（sandbox_exec_record表）写入技能调试日志（skill_debug_log集合）更新技能安装统计（skill表installed_count）组装执行结果（格式化输出）返回技能执行成功结果上报技能执行审计日志写入操作审计表（audit_operation_log表）

![](//lf-flow-web-cdn.doubao.com/obj/flow-doubao/doubao/chat/static/image/logo-icon-white-bg.2aa9f7fa.png)



### 关键说明

1. 技能执行采用沙箱隔离（gVisor），严格限制 CPU、内存、超时时间，防止恶意代码逃逸；
2. 分布式锁用于控制技能并发执行数量，避免资源耗尽；
3. 技能代码存储在 MinIO/OSS，执行时动态下载，保障代码可更新、可管理；
4. 执行日志同时写入 MySQL（结构化记录）和 MongoDB（详细日志），便于排查问题。

## 2.3 定时任务执行（DAG 流程）时序图

### 场景说明

用户创建定时任务（Cron 表达式），任务调度引擎按时触发执行，按 DAG 节点顺序执行各步骤（智能体调用 / 技能调用），同步记录执行状态、日志，支持重试、终止操作。

# 定时任务 DAG 执行流程（纯文字时序版）

## 1. 任务触发

1. 任务调度引擎（Scheduler）根据 Cron 表达式到达执行时间
2. 调用 task-service 触发任务执行
3. task-service 从 MySQL 查询任务配置：task 表、关联智能体、DAG 节点结构、重试策略

## 2. 任务实例初始化

1. 在 MySQL 创建 task_instance 记录，状态 = 待执行
2. 根据 DAG 配置，批量初始化 task_dag_node 节点记录
3. 所有节点初始状态 = 待执行

## 3. DAG 节点调度执行

按节点依赖顺序，依次执行每个节点：

1. task-service 标记当前节点状态 = 执行中
2. 根据节点类型分发执行：
    
    - 若为【智能体节点】
        
        - 调用 agent-service 执行对话 / 推理
        - agent-service 调用 model-service 获取模型结果
        - 返回结果给 task-service
        
    - 若为【技能节点】
        
        - 调用 skill-service 执行技能
        - skill-service 调用 sandbox-service 进行安全沙箱执行
        - 执行完成后返回结果
        
    - 若为【条件节点】
        
        - 根据上一节点输出结果判断分支走向
        
    
3. 执行结果处理：
    
    - 成功：更新节点状态 = 成功，记录输出结果
    - 失败：判断是否还有重试次数
        
        - 有重试：等待间隔后重新执行当前节点
        - 无重试：标记节点失败，同时标记整个任务实例为失败，终止 DAG
        
    

## 4. 任务整体完成

1. 所有 DAG 节点执行成功后
2. 更新 task_instance 状态 = 成功，记录结束时间与耗时
3. 向 MongoDB 写入完整任务执行日志
4. 向 Kafka 发送任务完成消息
5. 向 audit-service 上报操作审计日志
6. 向用户发送任务执行结果通知

## 5. 异常终止流程

- 任意节点重试耗尽仍失败
- 立即中断后续所有节点
- 任务实例标记为失败
- 记录错误信息并写入审计日志
- 发送失败通知

### 关键说明

1. 任务执行采用 DAG 流程，支持多节点顺序 / 分支执行，灵活适配复杂业务场景；
2. 每个节点执行状态实时更新，支持重试机制，提升任务执行成功率；
3. 任务执行结果通过 Kafka 发送消息，支持后续扩展（如数据导出、二次处理）；
4. 任务指标上报至 Prometheus，便于监控任务执行状态、排查异常。

---

## 3. 时序图设计规范总结

1. 所有时序图均贴合前文的接口设计、数据库表结构，确保每个步骤的交互有对应的接口、表操作支撑；
2. 异常场景全覆盖（鉴权失败、限流、执行超时、重试失败等），明确异常处理逻辑，保障系统稳定性；
3. 微服务交互遵循 “单一职责”，不跨服务直接操作数据库，均通过接口调用实现；
4. 数据持久化操作同步进行，确保业务数据可追溯、可审计；
5. 时序图流程与实际开发实现完全对齐，可直接作为开发人员的编码依据。