# ArkClaw / ByteClaw 详细设计文档（LLD）

## 第五部分 数据库详细设计

## 5.1 设计概述

本数据库设计面向 **ArkClaw（ByteClaw）智能体操作系统**，采用 **MySQL + MongoDB + Redis** 混合存储架构，完全贴合平台 SkillHub、原子能力、智能体编排、DAG 任务调度、多租户隔离等核心场景。

- MySQL：存储结构化元数据（智能体、技能、插件、DAG 流程、任务实例、租户权限）
- MongoDB：存储非结构化数据（执行上下文、技能入参出参、日志快照、Prompt 版本）
- Redis：缓存热点配置、分布式锁、流控计数、任务调度延迟队列

所有表、字段、约束均体现 **ArkClaw / ByteClaw 体系命名与业务语义**。

---

## 5.2 MySQL 数据表设计

### 5.2.1 租户信息表

**arkclaw_tenant**

平台级多租户基础表，用于隔离不同业务域（政务 / 工业 / 企业）。

表格

|字段|类型|约束|说明|
|---|---|---|---|
|id|bigint|PK|主键|
|tenant_code|varchar(64)|UK|租户唯一标识|
|tenant_name|varchar(255)|NOT NULL|租户名称|
|domain|varchar(64)|INDEX|业务域：gov/industry/enterprise|
|status|tinyint|NOT NULL|0 禁用 1 启用|
|max_agent|int|DEFAULT 50|最大智能体数量|
|max_skill|int|DEFAULT 200|最大原子技能数量|
|create_time|datetime|NOW()|创建时间|
|update_time|datetime|NOW()|更新时间|

---

### 5.2.2 智能体信息表

**arkclaw_agent**

ArkClaw 智能体核心元数据，对应 AA/BA 设计中的智能体实例。

表格

|字段|类型|约束|说明|
|---|---|---|---|
|id|bigint|PK|主键|
|tenant_id|bigint|INDEX|租户 ID|
|agent_code|varchar(64)|UK|智能体唯一编码|
|agent_name|varchar(255)|NOT NULL|智能体名称|
|agent_desc|text|NULL|描述|
|model_config|json|NULL|大模型配置（model/token/temp）|
|memory_strategy|tinyint|DEFAULT 0|记忆策略：0 无 1 短期 2 长期 2 向量库|
|status|tinyint|NOT NULL|0 下线 1 上线 2 调试|
|create_user|varchar(64)|NOT NULL|创建人|
|create_time|datetime|NOW()|创建时间|
|update_time|datetime|NOW()|更新时间|

---

### 5.2.3 技能（原子能力）表

**arkclaw_skill**

SkillHub 原子能力元数据，ArkClaw 最小执行单元。

表格

|字段|类型|约束|说明|
|---|---|---|---|
|id|bigint|PK|主键|
|tenant_id|bigint|INDEX|租户 ID|
|skill_code|varchar(64)|UK|技能编码|
|skill_name|varchar(255)|NOT NULL|技能名称|
|skill_type|tinyint|NOT NULL|1 内置 2HTTP 3SQL 4AI 能力 5 插件|
|input_schema|json|NULL|入参 JSON Schema|
|output_schema|json|NULL|出参 JSON Schema|
|exec_config|json|NULL|执行配置（超时 / 重试 / 流控）|
|is_public|tinyint|DEFAULT 0|是否公共技能|
|status|tinyint|DEFAULT 1|0 禁用 1 启用|
|create_time|datetime|NOW()|创建时间|

---

### 5.2.4 智能体 - 技能绑定表

**arkclaw_agent_skill_rel**

实现 SkillHub 与智能体的多对多绑定，支持动态编排。

表格

|字段|类型|约束|说明|
|---|---|---|---|
|id|bigint|PK|主键|
|agent_id|bigint|INDEX|智能体 ID|
|skill_id|bigint|INDEX|技能 ID|
|priority|int|DEFAULT 100|调用优先级|
|bind_time|datetime|NOW()|绑定时间|

---

### 5.2.5 DAG 流程定义表

**arkclaw_dag_def**

ArkClaw 智能体编排流程，对应 TO-BE 业务流程的可视化 DAG。

表格

|字段|类型|约束|说明|
|---|---|---|---|
|id|bigint|PK|主键|
|tenant_id|bigint|INDEX|租户 ID|
|dag_code|varchar(64)|UK|DAG 唯一编码|
|dag_name|varchar(255)|NOT NULL|DAG 名称|
|agent_id|bigint|INDEX|所属智能体|
|dag_graph|json|NOT NULL|完整 DAG 拓扑（节点 / 边 / 依赖）|
|cron_expr|varchar(64)|NULL|定时调度表达式|
|max_retry|tinyint|DEFAULT 3|最大重试次数|
|timeout|int|DEFAULT 600|整体超时秒数|
|status|tinyint|DEFAULT 1|0 禁用 1 启用|
|create_time|datetime|NOW()|创建时间|

---

### 5.2.6 DAG 节点定义表

**arkclaw_dag_node_def**

DAG 内部节点定义，对应技能 / 条件 / 分支节点。

表格

|字段|类型|约束|说明|
|---|---|---|---|
|id|bigint|PK|主键|
|dag_id|bigint|INDEX|DAG ID|
|node_code|varchar(64)|NOT NULL|节点编码|
|node_name|varchar(255)|NOT NULL|节点名称|
|node_type|tinyint|NOT NULL|1 技能 2 条件 3 并行 4 子流程|
|ref_skill_id|bigint|NULL|关联技能 ID|
|condition_expr|text|NULL|条件表达式|
|depend_node_codes|varchar(1024)|NULL|依赖节点|
|node_config|json|NULL|节点执行参数|

---

### 5.2.7 DAG 任务实例表

**arkclaw_dag_instance**

ArkClaw 调度执行实例，记录一次完整 DAG 运行生命周期。

表格

|字段|类型|约束|说明|
|---|---|---|---|
|id|bigint|PK|主键|
|dag_id|bigint|INDEX|DAG 定义 ID|
|instance_no|varchar(64)|UK|全局唯一实例号|
|tenant_id|bigint|INDEX|租户 ID|
|status|tinyint|NOT NULL|0 待执行 1 执行中 2 成功 3 失败 4 终止|
|trigger_type|tinyint|NOT NULL|1 定时 2 手动 3API 4 重试|
|start_time|datetime|NULL|开始时间|
|end_time|datetime|NULL|结束时间|
|cost_ms|bigint|NULL|耗时毫秒|
|error_msg|varchar(1024)|NULL|简要错误|
|create_time|datetime|NOW()|创建时间|

---

### 5.2.8 DAG 节点执行实例表

**arkclaw_dag_node_instance**

DAG 每个节点的单次执行记录，支撑可观测与回溯。

表格

|字段|类型|约束|说明|
|---|---|---|---|
|id|bigint|PK|主键|
|instance_id|bigint|INDEX|DAG 实例 ID|
|node_id|bigint|INDEX|节点定义 ID|
|status|tinyint|NOT NULL|0 待执行 1 执行中 2 成功 3 失败|
|retry_count|tinyint|DEFAULT 0|已重试次数|
|input_params|text|NULL|节点入参|
|output_result|text|NULL|节点出参|
|error_detail|text|NULL|错误堆栈|
|start_time|datetime|NULL|开始时间|
|end_time|datetime|NULL|结束时间|

---

### 5.2.9 执行日志摘要表

**arkclaw_exec_log**

轻量级审计日志，用于平台运营与问题排查。

表格

|字段|类型|约束|说明|
|---|---|---|---|
|id|bigint|PK|主键|
|tenant_id|bigint|INDEX|租户 ID|
|instance_id|bigint|INDEX|DAG 实例 ID|
|node_id|bigint|INDEX|节点 ID|
|log_level|varchar(16)|NOT NULL|INFO/WARN/ERROR|
|content|varchar(1024)|NOT NULL|日志内容|
|create_time|datetime|NOW()|时间|

---

## 5.3 MongoDB 集合设计

### 5.3.1 技能执行上下文快照

**arkclaw_skill_context_snap**

存储完整入参、出参、上下文、插件返回原始报文。

表格

|字段|类型|说明|
|---|---|---|
|_id|ObjectId|主键|
|tenantId|String|租户 ID|
|instanceId|String|DAG 实例号|
|nodeId|Long|节点实例 ID|
|skillId|Long|技能 ID|
|context|Object|全局上下文|
|inputRaw|Object|原始入参|
|outputRaw|Object|原始出参|
|errorStack|String|异常堆栈|
|createTime|Date|时间|

索引：`{ instanceId: 1 }`、`{ nodeId: 1 }`

---

### 5.3.2 DAG 拓扑快照

**arkclaw_dag_snapshot**

执行时对 DAG 结构做快照，防止配置变更导致无法回溯。

表格

|字段|类型|说明|
|---|---|---|
|_id|ObjectId|主键|
|dagId|Long|DAG 定义 ID|
|instanceId|String|实例号|
|dagSnapshot|Object|完整 DAG JSON|
|version|Integer|快照版本|
|createTime|Date|快照时间|

---

### 5.3.3 Prompt 模板历史

**arkclaw_prompt_history**

智能体 Prompt 版本管理，支持回滚与对比。

表格

|字段|类型|说明|
|---|---|---|
|_id|ObjectId|主键|
|agentId|Long|智能体 ID|
|promptContent|String|完整内容|
|version|Integer|版本号|
|operator|String|操作人|
|createTime|Date|时间|

---

## 5.4 Redis Key 设计（ArkClaw 运行时）

- `arkclaw:lock:dag:{instanceId}` 分布式锁
- `arkclaw:cache:skill:{skillId}` 技能元数据缓存
- `arkclaw:limit:tenant:{tenantId}` 租户 QPS 流控
- `arkclaw:delay:task` 任务延迟调度队列
- `arkclaw:agent:memory:{agentId}` 短期记忆

---

## 5.5 核心约束与设计规范

1. **多租户强制隔离**
    
    所有核心表必须带 `tenant_id`，全局唯一键包含租户维度，避免跨域污染。
    
2. **幂等设计**
    
    `instance_no` 全局唯一，支持重试、重入、重复调度安全。
    
3. **ArkClaw 体系统一命名**
    
    前缀统一 `arkclaw_`，语义严格对齐 SkillHub / Agent / DAG 三大核心对象。
    
4. **无物理外键**
    
    关联关系在应用层维护，提升分布式场景下的写入性能与扩容能力。
    
5. **历史数据归档策略**
    
    `*_instance` 与 `*_log` 表按日分区，超过 90 天自动归档至对象存储。
    
## 5.6 分布式事务与状态一致性表设计

### 5.6.1 分布式事务日志表

**arkclaw_distribute_txn_log**

用于保障跨服务（Agent-Skill-Sandbox）调用的最终一致性，基于可靠消息 + SAGA 模式。

表格

|字段名|类型|约束|说明|
|---|---|---|---|
|id|bigint|PK|主键|
|txn_no|varchar(64)|UK|全局事务编号|
|instance_id|bigint|INDEX|DAG 实例 ID|
|node_id|bigint|INDEX|节点实例 ID|
|txn_status|tinyint|NOT NULL|事务状态：1 - 待处理 2 - 处理中 3 - 已完成 4 - 处理失败 5 - 已回滚|
|biz_type|tinyint|NOT NULL|业务类型：1 - 技能调用 2 - 状态更新 3 - 消息发送 4 - 审计上报|
|content|json|NULL|事务内容（请求参数、响应结果）|
|retry_times|tinyint|DEFAULT 0|已重试次数|
|max_retry|tinyint|DEFAULT 3|最大重试次数|
|next_retry_time|datetime|NULL|下次重试时间|
|create_time|datetime|NOW()|创建时间|
|update_time|datetime|NOW()|更新时间|

---

### 5.6.2 任务状态流转记录表

**arkclaw_state_flow_record**

记录 DAG 实例与节点的完整状态变迁，用于可观测、审计与问题回溯。

表格

|字段名|类型|约束|说明|
|---|---|---|---|
|id|bigint|PK|主键|
|biz_id|bigint|INDEX|业务 ID（实例 ID / 节点 ID）|
|biz_type|tinyint|NOT NULL|1-DAG 实例 2 - 节点实例|
|from_state|tinyint|NOT NULL|变更前状态|
|to_state|tinyint|NOT NULL|变更后状态|
|operator|varchar(64)|NULL|操作人 / 系统标识|
|reason|varchar(512)|NULL|状态变更原因|
|create_time|datetime|NOW()|记录时间|

---

## 5.7 权限与资源管控表设计

### 5.7.1 角色权限表

**arkclaw_role_perm**

平台层 RBAC 权限模型，支撑多租户下的智能体、技能、DAG 资源权限隔离。

表格

|字段名|类型|约束|说明|
|---|---|---|---|
|id|bigint|PK|主键|
|tenant_id|bigint|INDEX|租户 ID|
|role_code|varchar(64)|NOT NULL|角色编码：ADMIN/DEVELOPER/OPERATOR/VIEWER|
|resource_type|varchar(64)|NOT NULL|资源类型：AGENT/SKILL/DAG/FLOW/PUBLISH|
|resource_id|bigint|INDEX|资源 ID|
|perm_action|varchar(32)|NOT NULL|权限动作：READ/EDIT/DELETE/EXECUTE/PUBLISH|
|create_time|datetime|NOW()|创建时间|

---

### 5.7.2 资源配额表

**arkclaw_quota_config**

租户级资源配额控制，限制 ArkClaw 平台侧的并发、调用量、资源占用。

表格

|字段名|类型|约束|说明|
|---|---|---|---|
|id|bigint|PK|主键|
|tenant_id|bigint|INDEX|租户 ID|
|quota_type|varchar(64)|NOT NULL|配额类型：concurrency/daily_call/skill_count/agent_count/disk_size|
|quota_total|int|NOT NULL|总配额|
|quota_used|int|DEFAULT 0|已使用|
|update_time|datetime|NOW()|更新时间|

---

## 5.8 插件与扩展能力表设计

### 5.8.1 插件元数据表

**arkclaw_plugin_info**

ArkClaw 插件化扩展体系，支持第三方工具、函数库、外部能力接入。

表格

|字段名|类型|约束|说明|
|---|---|---|---|
|id|bigint|PK|主键|
|tenant_id|bigint|INDEX|租户 ID|
|plugin_code|varchar(64)|UK|插件唯一编码|
|plugin_name|varchar(255)|NOT NULL|插件名称|
|plugin_type|tinyint|NOT NULL|1 - 内置插件 2-JavaScript 插件 3-WebAssembly 4 - 外部 HTTP 服务|
|exec_endpoint|varchar(1024)|NULL|执行入口（路径 / URL）|
|signature|varchar(512)|NULL|插件签名，用于校验完整性|
|status|tinyint|DEFAULT 1|0 - 禁用 1 - 启用 2 - 待审核|
|create_time|datetime|NOW()|创建时间|

---

### 5.8.2 插件调用日志表

**arkclaw_plugin_call_log**

记录插件调用历史，用于计费、审计、安全审计。

表格

|字段名|类型|约束|说明|
|---|---|---|---|
|id|bigint|PK|主键|
|plugin_id|bigint|INDEX|插件 ID|
|instance_id|bigint|INDEX|DAG 实例 ID|
|call_status|tinyint|NOT NULL|0 - 失败 1 - 成功|
|cost_ms|bigint|NULL|耗时|
|error_msg|varchar(1024)|NULL|错误信息|
|create_time|datetime|NOW()|调用时间|

---

## 5.9 索引设计总览（生产级）

### 5.9.1 MySQL 核心索引规范

1. 所有租户表强制：`idx_tenant_id`
2. 所有实例表强制唯一键：`uk_instance_no`
3. 状态查询高频索引：`idx_status`、`idx_create_time`
4. 关联查询复合索引：`idx_instance_node`、`idx_dag_node`

### 5.9.2 MongoDB 索引规范

1. 按实例查询：`{ instanceId: 1 }`
2. 按时间范围查询：`{ createTime: -1 }`
3. 租户隔离索引：`{ tenantId: 1 }`

### 5.9.3 分表分库策略

1. 日志类表按 **天 / 月** 分区
2. 大表按 `tenant_id % 16` 水平分片
3. 热数据保留 90 天，冷数据归档至对象存储

---

## 5.10 数据库设计约束与规范

1. **统一前缀**
    
    所有表 / 集合以 `arkclaw_` 开头，严格区分平台域与业务域。
    
2. **多租户强隔离**
    
    任何查询必须携带 `tenant_id`，禁止跨租户数据访问。
    
3. **状态机统一**
    
    0 - 初始 / 禁用 1 - 启用 / 执行中 2 - 成功 / 完成 3 - 失败 / 异常 4 - 回滚 / 终止。
    
4. **无物理外键**
    
    关联关系在应用层维护，提升分布式事务与扩容能力。
    
5. **幂等性保障**
    
    所有执行实例使用全局唯一 `instance_no`，防重、防重复执行。
    
6. **软删除原则**
    
    不执行物理 DELETE，通过`is_deleted`或`status`标记删除。