ArkClaw / ByteClaw 微服务拆分清单 - Obsidian双链版

--- 标签：#ArkClaw #ByteClaw #微服务拆分 #DDD领域驱动设计 #微服务架构 #私有化部署 关联笔记：[[ArkClaw ByteClaw HLD概要设计文档]] [[微服务]] [[DDD领域驱动设计]] [[ArkClaw]] [[ByteClaw]] ---

适用版本：[[ArkClaw]] 公有云版、[[ByteClaw]] 私有化版 拆分原则：[[DDD领域驱动设计]]、高内聚低耦合、独立部署、独立扩缩容、可灰度可回滚

# 一、网关与接入层服务

## api-gateway

**服务职责**：统一接入入口、路由转发、JWT 鉴权、限流熔断、日志染色、灰度流量管控 **核心能力**：动态路由、IP 黑白名单、请求限流、超时控制、请求日志、跨域处理 **依赖**：无（系统入口） **部署模式**：无状态、多副本、集群部署

# 二、公共基础服务

## uc-service（用户中心服务）

**职责**：用户管理、租户管理、组织架构、角色权限（RBAC）、登录认证、SSO 对接、OIDC 适配 **核心表**：user、tenant、role、permission、account、sso_config **依赖**：mysql、redis

## audit-service（审计日志服务）

**职责**：全系统操作日志、登录日志、敏感行为记录、内容安全审计、合规报表 **核心能力**：日志不可篡改、异步写入、检索、导出、脱敏 **依赖**：mysql、elasticsearch、kafka

## notify-service（通知服务）

**职责**：站内信、邮件、短信、飞书 / 企业微信机器人推送、公告管理 **依赖**：kafka、mysql、oss

## resource-service（资源服务）

**职责**：文件上传下载、对象存储管理、图片处理、大文件分片、预览与转码 **依赖**：oss/minio、redis

# 三、AI 智能体核心服务

## agent-service（智能体核心服务）

**职责**：[[AI智能体]]创建 / 配置 / 发布、对话管理、意图理解、多轮会话、流式输出（SSE） **核心能力**：Prompt 管理、上下文截断、会话记忆、意图识别、结果聚合 **依赖**：uc-service、model-service、memory-service、skill-service

## model-service（模型调度服务）

**职责**：大模型接入管理、多模型路由、负载均衡、key 池管理、熔断降级、成本统计 **支持模型**：通义千问、文心一言、[[Doubao-Seed-2.0]]、GPT、Claude、本地私有化模型 **依赖**：mysql、redis

## memory-service（记忆与向量服务）

**职责**：长时记忆、上下文存储、文档切片、向量入库、相似度检索、知识库管理 **依赖**：mysql、mongodb、milvus/faiss、redis

# 四、技能与执行引擎服务

## skill-service（技能管理服务）

**职责**：[[SkillHub技能市场]]、技能元数据、版本管理、上下架、审核、授权、调用统计 **核心能力**：技能编排、入参出参定义、依赖管理、标签分类 **依赖**：uc-service、sandbox-service、mysql

## sandbox-service（安全沙箱服务）

**职责**：技能代码隔离执行、函数计算（FaaS）、资源限制、网络隔离、风险扫描、超时控制 **核心能力**：代码沙箱、CPU / 内存限制、权限白名单、执行日志 **依赖**：redis、oss、kafka

# 五、任务与调度服务

## task-service（任务调度服务）

**职责**：即时任务、定时任务（Cron）、触发任务、DAG 工作流、执行日志、失败重试、任务终止 **核心能力**：分布式调度、幂等控制、优先级队列、超时控制 **依赖**：redis、kafka、mysql、agent-service、sandbox-service

## workflow-service（工作流编排服务）

**职责**：可视化流程编排、条件分支、并行执行、子流程、异常捕获、回滚机制 **依赖**：task-service、mysql、redis

# 六、企业管控与私有化增强服务（ByteClaw 专属）

## tenant-isolation-service（租户隔离服务）

**职责**：多租户资源隔离、配额管理、限流策略、数据隔离策略、License 管理 **部署说明**：仅[[ByteClaw]]私有化版部署

## security-policy-service（安全策略服务）

**职责**：敏感词拦截、Prompt 注入防御、水印策略、数据脱敏、操作审批流 **依赖**：uc-service、audit-service

## ops-service（运维管控服务）

**职责**：系统配置、服务监控、日志检索、升级包管理、离线更新、健康检查 **部署说明**：仅[[ByteClaw]]私有化版部署

# 七、开放平台服务

## openapi-service（开放平台服务）

**职责**：第三方应用授权、API 密钥管理、调用量统计、WebHook 管理、回调推送 **依赖**：uc-service、mysql、redis

## feishu-plugin-service（飞书插件服务）

**职责**：飞书生态适配、卡片消息、JSBridge 交互、免登授权、轻量化交互 **依赖**：api-gateway、notify-service、agent-service

# 八、微服务部署与依赖简表

|服务名称|核心数据库|中间件依赖|部署形态|
|---|---|---|---|
|api-gateway|无|redis、nacos|集群|
|uc-service|mysql|redis|集群|
|agent-service|mysql、mongodb|redis、kafka|集群|
|model-service|mysql|redis|集群|
|memory-service|mysql、milvus|redis|集群|
|skill-service|mysql|redis|集群|
|sandbox-service|mysql、oss|redis、kafka|弹性 FaaS|
|task-service|mysql|redis、kafka|集群|
|audit-service|mysql、es|kafka|集群|
|notify-service|mysql|kafka、oss|集群|
|openapi-service|mysql|redis|集群|
|tenant-isolation-service|mysql|redis|单实例|

# 九、服务拆分边界说明

- 读服务与写服务分离：配置类写操作独立，查询类可独立扩展
    
- AI 推理与业务逻辑分离：agent-service 只做调度，不做 heavy 计算
    
- 执行与管理平面分离：sandbox-service 完全隔离，不影响核心业务稳定性
    
- 公有云 / 私有化共用核心服务：差异点通过配置开关与 profile 控制（[[ArkClaw]] 与 [[ByteClaw]] 适配）
    
- 日志与审计独立服务：不侵入主业务，异步化，不阻塞主流程