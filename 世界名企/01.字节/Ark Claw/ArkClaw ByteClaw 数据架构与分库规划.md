# ArkClaw / ByteClaw 数据架构与分库规划

**文档版本**：V1.0

**规划原则**：异构存储、读写分离、冷热分离、水平分库、租户隔离、数据安全

**存储选型**：MySQL（核心业务）、MongoDB（日志 / 富文本）、Milvus（向量）、Redis（缓存 / 锁）、OSS（文件）

---

## 一、总体数据架构分层

采用 **分层存储 + 多源异构** 架构，按数据特性与访问模式拆分：

表格

|分层|核心数据库|适用场景|访问模式|备份策略|
|---|---|---|---|---|
|**核心业务层**|MySQL（主库）|租户、用户、权限、智能体配置、任务元数据|强事务、高可用、读写分离|主从同步 + 每日全量|
|**日志与会话层**|MongoDB|对话历史、执行日志、DAG 流程、富文本结果|海量写入、高频查询、非结构化|滚动归档、按月分片|
|**向量与记忆层**|Milvus/FAISS|长时记忆、文档向量、相似度检索|高维向量、近似最近邻检索|向量快照 + 数据同步|
|**缓存与调度层**|Redis|分布式锁、限流、会话、定时任务、热点缓存|低延迟、高并发、原子操作|持久化（RDB+AOF）|
|**文件与依赖层**|OSS/MinIO|技能代码包、模型文件、上传文件、资源|对象存储、断点续传、生命周期管理|跨区域复制 + 版本控制|
|**检索层**|Elasticsearch|日志检索、技能搜索、历史记录|全文检索、聚合分析|滚动索引、副本机制|

---

## 二、MySQL 分库分表规划（核心）

### 2.1 分库策略

按 **业务域 + 租户隔离** 垂直分库，共分 6 个核心库：

表格

|数据库名称|业务域|核心表|部署模式|
|---|---|---|---|
|**db_uc**|用户与租户中心|user、tenant、role、permission、account、sso_config|一主两从（ArkClaw）/ 独立主从（ByteClaw）|
|**db_agent**|智能体核心|agent、agent_model、agent_prompt、session、chat_history|读写分离|
|**db_skill**|技能管理|skill、skill_version、skill_auth、skill_tag、market|读写分离|
|**db_task**|任务调度|task、task_instance、task_log、workflow_dag|读写分离 + 按时间分表|
|**db_model**|模型管理|model、model_strategy、model_call_record、quota|读写分离|
|**db_system**|系统配置|sys_config、audit_oplog、notification、license|一主一从|

### 2.2 分表策略

针对海量表采用 **水平分表（分库分表）**，核心规则如下：

#### 2.2.1 按租户分库（逻辑隔离）

- **ArkClaw（公有云）**：所有库表增加 `tenant_id` 字段，通过中间件（Sharding-JDBC）实现逻辑隔离。
- **ByteClaw（私有化）**：单租户独立库 / 独立 Schema，物理隔离。

#### 2.2.2 按时间分表（冷热分离）

表格

|表名|分表规则|存储周期|冷热数据策略|
|---|---|---|---|
|**task_log**|按月份分表 `task_log_202604`|180 天（热）+ 归档（冷）|热数据存 MySQL，冷数据转 MongoDB/ES|
|**chat_history**|按季度分表|90 天（热）+ 归档|热数据存 MySQL，冷数据转 MongoDB|
|**audit_oplog**|按月份分表|365 天（热）+ 归档|热数据存 MySQL，冷数据转 ES|

#### 2.2.3 按 ID 哈希分表（均衡分布）

表格

|表名|分表数量|分片键|适用场景|
|---|---|---|---|
|**skill_version**|16 张表|`skill_id` 哈希|技能版本量大，查询频繁|
|**task_instance**|8 张表|`task_id` 哈希|任务实例高并发|
|**model_call_record**|32 张表|`record_id` 哈希|模型调用日志海量|

### 2.3 核心表结构设计（示例）

#### db_uc.user（用户表）

sql

```
CREATE TABLE `user` (
  `id` bigint NOT NULL AUTO_INCREMENT COMMENT '用户ID',
  `tenant_id` varchar(32) NOT NULL COMMENT '租户ID',
  `username` varchar(64) NOT NULL COMMENT '用户名',
  `password` varchar(255) NOT NULL COMMENT '加密密码',
  `email` varchar(128) DEFAULT NULL COMMENT '邮箱',
  `phone` varchar(20) DEFAULT NULL COMMENT '手机号',
  `status` tinyint NOT NULL DEFAULT 1 COMMENT '状态：1-正常，0-禁用',
  `role_id` bigint NOT NULL COMMENT '角色ID',
  `created_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `updated_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `creator` bigint DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `idx_tenant_id` (`tenant_id`),
  KEY `idx_role_id` (`role_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='用户表';
```

#### db_agent.agent（智能体表）

sql

```
CREATE TABLE `agent` (
  `id` bigint NOT NULL AUTO_INCREMENT COMMENT '智能体ID',
  `tenant_id` varchar(32) NOT NULL COMMENT '租户ID',
  `agent_name` varchar(128) NOT NULL COMMENT '智能体名称',
  `agent_desc` text COMMENT '智能体描述',
  `icon` varchar(255) DEFAULT NULL COMMENT '图标',
  `status` tinyint NOT NULL DEFAULT 1 COMMENT '状态：1-正常，0-禁用',
  `default_model_id` bigint DEFAULT NULL COMMENT '默认模型ID',
  `created_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `updated_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `creator` bigint NOT NULL COMMENT '创建人',
  PRIMARY KEY (`id`),
  KEY `idx_tenant_id` (`tenant_id`),
  KEY `idx_default_model_id` (`default_model_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='智能体表';
```

---

## 三、MongoDB 数据架构规划

### 3.1 库与集合设计

表格

|数据库|集合名称|存储内容|索引设计|
|---|---|---|---|
|**arkclaw_logs**|**chat_history**|对话历史（含 SSE 流式数据）|{tenant_id: 1, agent_id: 1, session_id: 1, created_at: -1}|
|**arkclaw_logs**|**task_execution_log**|任务执行日志（含 DAG 步骤）|{tenant_id: 1, task_id: 1, instance_id: 1}|
|**arkclaw_logs**|**workflow_state**|工作流状态快照|{tenant_id: 1, workflow_id: 1, instance_id: 1}|

### 3.2 数据生命周期管理

- **自动过期**：通过 TTL 索引设置 `created_at` 过期时间（默认 90 天）。
- **数据归档**：过期前 7 天触发异步归档，保留至 MinIO（Parquet 格式）。
- **分片策略**：按 `tenant_id` 分片，保证多租户数据隔离。

---

## 四、Milvus 向量数据库规划

### 4.1 集合设计

表格

|集合名称|向量字段|标量字段|分片数|存储用途|
|---|---|---|---|---|
|**agent_memory**|`embedding` (1536 维)|`tenant_id`, `agent_id`, `doc_id`, `meta`, `created_at`|8|智能体长时记忆向量|
|**skill_knowledge**|`embedding` (1536 维)|`skill_id`, `version`, `tag`, `content`|4|技能知识库向量|
|**user_preference**|`embedding` (1536 维)|`user_id`, `tenant_id`, `scene`|2|用户偏好向量|

### 4.2 索引策略

- **向量索引**：HNSW（高召回）/ IVF_FLAT（高性能），根据查询频率选择。
- **标量索引**：对 `tenant_id`、`agent_id` 构建 B-Tree 索引，加速过滤。
- **一致性**：使用强一致性模式（Strong），保证数据实时可见。

---

## 五、Redis 数据架构规划

### 5.1 数据库划分

表格

|DB|用途|数据结构|过期策略|
|---|---|---|---|
|0|分布式锁、限流|SET (NX/EX)|主动过期|
|1|会话缓存、Token|Hash/String|会话过期|
|2|任务调度、定时任务|ZSet (Cron)|主动删除|
|3|热点数据缓存（技能 / 智能体）|String/Hash|主动过期|
|4|限流计数器|String (INCR)|滑动窗口过期|

### 5.2 高可用架构

- **ArkClaw**：Redis Cluster 集群（3 主 3 从），分片数 16384。
- **ByteClaw**：主从复制 + 哨兵模式，保障单租户高可用。

---

## 六、OSS/MinIO 数据存储规划

### 6.1 存储桶（Bucket）设计

表格

|Bucket|路径规则|存储内容|生命周期|
|---|---|---|---|
|**skill-packages**|`{tenant_id}/{skill_id}/{version}/code.zip`|技能代码包、依赖包|永久存储|
|**model-files**|`{tenant_id}/{model_id}/weights.pth`|私有化模型权重文件|永久存储|
|**user-uploads**|`{tenant_id}/{user_id}/{time}/file.png`|用户上传文件、图片|保留 180 天|
|**task-exports**|`{tenant_id}/{task_id}/result.csv`|任务导出结果|保留 30 天|

### 6.2 访问控制

- **统一鉴权**：通过 OSS 临时签名 URL（STS），避免长期密钥泄露。
- **权限隔离**：按租户配置 Bucket 策略，禁止跨租户访问。

---

## 七、数据安全与合规规划

### 7.1 数据加密

- **传输加密**：全链路 TLS 1.3 加密。
- **存储加密**：MySQL 透明数据加密（TDE）、敏感字段（如手机号、邮箱） AES-256 加密。
- **向量加密**：Milvus 向量数据落地加密，密钥由 KMS 管理。

### 7.2 数据脱敏

- **展示层**：手机号脱敏为 `138****1234`，邮箱脱敏为 `user****@example.com`。
- **日志层**：审计日志脱敏个人隐私信息。

### 7.3 数据备份与恢复

表格

|数据库|备份频率|备份方式|恢复点目标（RPO）|恢复时间目标（RTO）|
|---|---|---|---|---|
|MySQL|每日全量 + 增量日志|冷备 + 增量恢复|15 分钟|1 小时|
|MongoDB|每日全量 + 增量|副本集快照|30 分钟|2 小时|
|Milvus|每周全量|向量快照|1 天|4 小时|
|OSS|实时复制|跨区域复制（CRR）|0 分钟|15 分钟|

---

## 八、分库分表实施要点

1. **中间件选型**：使用 Sharding-JDBC 实现分库分表，无侵入式。
2. **SQL 规范**：禁止跨分片查询，所有查询必须包含分片键（tenant_id/task_id）。
3. **监控告警**：监控各分片节点 QPS、延迟、存储空间，阈值自动告警。
4. **扩容策略**：支持在线扩容，无需停机；通过增加分片数水平扩展。
5. **灰度发布**：新表结构先在小租户灰度验证，再全量上线。

---

## 九、交付物清单

1. **MySQL 分库分表清单**（含分表规则、分片键、存储周期）
2. **MongoDB 集合设计文档**（含索引、TTL 策略）
3. **Milvus 向量库架构图**（含集合、索引、分片）
4. **Redis 数据库划分与用途说明**
5. **OSS 存储桶与访问策略**
6. **数据备份与恢复方案**
7. **数据安全与合规方案**