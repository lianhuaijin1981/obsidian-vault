# ArkClaw / ByteClaw 详细设计文档（LLD）

## 第二部分：数据库表结构详细设计

本文档基于 **MySQL 8.0**、**MongoDB**、**Milvus** 构建，遵循 **第三范式** 与 **分库分表规划**，完整支撑微服务数据持久化与租户隔离。

---

# 1. MySQL 数据库分库规划

## 1.1 核心数据库列表

表格

|数据库名称|业务域|编码|存储引擎|说明|
|---|---|---|---|---|
|**db_uc**|用户与租户中心|utf8mb4|InnoDB|用户、租户、权限、SSO|
|**db_agent**|智能体核心|utf8mb4|InnoDB|智能体、会话、提示词|
|**db_skill**|技能管理|utf8mb4|InnoDB|技能、版本、市场、授权|
|**db_task**|任务调度|utf8mb4|InnoDB|任务、实例、DAG、日志|
|**db_model**|模型管理|utf8mb4|InnoDB|模型、密钥、配额、调用记录|
|**db_system**|系统配置|utf8mb4|InnoDB|系统配置、审计、通知、License|

---

# 2. 核心表结构详细设计（含 SQL）

## 2.1 用户与租户中心（db_uc）

### 2.1.1 租户表（tenant）

sql

```
CREATE TABLE `tenant` (
  `id` bigint NOT NULL AUTO_INCREMENT COMMENT '租户ID',
  `tenant_id` varchar(32) NOT NULL COMMENT '租户唯一标识',
  `tenant_name` varchar(128) NOT NULL COMMENT '租户名称',
  `tenant_code` varchar(64) NOT NULL COMMENT '租户编码',
  `domain` varchar(255) DEFAULT NULL COMMENT '租户域名',
  `status` tinyint NOT NULL DEFAULT 1 COMMENT '状态：1-正常 0-禁用',
  `expire_time` datetime DEFAULT NULL COMMENT '过期时间',
  `max_agent` int DEFAULT NULL COMMENT '最大智能体数',
  `max_task` int DEFAULT NULL COMMENT '最大任务数',
  `max_token` bigint DEFAULT NULL COMMENT '日调用Token上限',
  `isolation` tinyint NOT NULL DEFAULT 0 COMMENT '隔离模式：0-逻辑 1-物理',
  `created_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `updated_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `creator` bigint DEFAULT NULL COMMENT '创建人',
  PRIMARY KEY (`id`),
  UNIQUE KEY `uk_tenant_id` (`tenant_id`),
  UNIQUE KEY `uk_tenant_code` (`tenant_code`),
  KEY `idx_status` (`status`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='租户表';
```

### 2.1.2 用户表（user）

sql

```
CREATE TABLE `user` (
  `id` bigint NOT NULL AUTO_INCREMENT COMMENT '用户ID',
  `tenant_id` varchar(32) NOT NULL COMMENT '租户ID',
  `username` varchar(64) NOT NULL COMMENT '用户名',
  `password` varchar(255) NOT NULL COMMENT '加密密码',
  `email` varchar(128) DEFAULT NULL COMMENT '邮箱',
  `phone` varchar(20) DEFAULT NULL COMMENT '手机号',
  `status` tinyint NOT NULL DEFAULT 1 COMMENT '状态：1-正常 0-禁用',
  `role_id` bigint NOT NULL COMMENT '角色ID',
  `avatar` varchar(255) DEFAULT NULL COMMENT '头像',
  `last_login_time` datetime DEFAULT NULL COMMENT '最后登录时间',
  `last_login_ip` varchar(64) DEFAULT NULL COMMENT '最后登录IP',
  `created_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `updated_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `creator` bigint DEFAULT NULL COMMENT '创建人',
  PRIMARY KEY (`id`),
  UNIQUE KEY `uk_tenant_user` (`tenant_id`,`username`),
  KEY `idx_tenant_id` (`tenant_id`),
  KEY `idx_role_id` (`role_id`),
  KEY `idx_status` (`status`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='用户表';
```

### 2.1.3 角色表（role）

sql

```
CREATE TABLE `role` (
  `id` bigint NOT NULL AUTO_INCREMENT COMMENT '角色ID',
  `tenant_id` varchar(32) NOT NULL COMMENT '租户ID',
  `role_name` varchar(64) NOT NULL COMMENT '角色名称',
  `role_code` varchar(64) NOT NULL COMMENT '角色编码',
  `description` varchar(255) DEFAULT NULL COMMENT '描述',
  `created_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `updated_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `creator` bigint DEFAULT NULL COMMENT '创建人',
  PRIMARY KEY (`id`),
  UNIQUE KEY `uk_tenant_role` (`tenant_id`,`role_code`),
  KEY `idx_tenant_id` (`tenant_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='角色表';
```

### 2.1.4 权限表（permission）

sql

```
CREATE TABLE `permission` (
  `id` bigint NOT NULL AUTO_INCREMENT COMMENT '权限ID',
  `tenant_id` varchar(32) NOT NULL COMMENT '租户ID',
  `permission_name` varchar(64) NOT NULL COMMENT '权限名称',
  `permission_code` varchar(128) NOT NULL COMMENT '权限编码',
  `resource` varchar(128) NOT NULL COMMENT '资源路径',
  `action` varchar(32) NOT NULL COMMENT '操作类型',
  `created_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `updated_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`),
  UNIQUE KEY `uk_tenant_perm` (`tenant_id`,`permission_code`),
  KEY `idx_tenant_id` (`tenant_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='权限表';
```

### 2.1.5 角色权限关联表（role_permission）

sql

```
CREATE TABLE `role_permission` (
  `id` bigint NOT NULL AUTO_INCREMENT COMMENT 'ID',
  `tenant_id` varchar(32) NOT NULL COMMENT '租户ID',
  `role_id` bigint NOT NULL COMMENT '角色ID',
  `permission_id` bigint NOT NULL COMMENT '权限ID',
  `created_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`),
  UNIQUE KEY `uk_role_perm` (`tenant_id`,`role_id`,`permission_id`),
  KEY `fk_role_id` (`role_id`),
  KEY `fk_permission_id` (`permission_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='角色权限关联表';
```

---

## 2.2 智能体核心（db_agent）

### 2.2.1 智能体表（agent）

sql

```
CREATE TABLE `agent` (
  `id` bigint NOT NULL AUTO_INCREMENT COMMENT '智能体ID',
  `tenant_id` varchar(32) NOT NULL COMMENT '租户ID',
  `agent_name` varchar(128) NOT NULL COMMENT '智能体名称',
  `agent_desc` text COMMENT '智能体描述',
  `icon` varchar(255) DEFAULT NULL COMMENT '图标',
  `status` tinyint NOT NULL DEFAULT 1 COMMENT '状态：1-正常 0-禁用',
  `default_model_id` bigint DEFAULT NULL COMMENT '默认模型ID',
  `temperature` decimal(3,2) DEFAULT 0.7 COMMENT '温度系数',
  `max_tokens` int DEFAULT 2048 COMMENT '最大Token',
  `top_p` decimal(3,2) DEFAULT 1.0 COMMENT 'TopP',
  `presence_penalty` decimal(3,2) DEFAULT 0.0 COMMENT '存在惩罚',
  `frequency_penalty` decimal(3,2) DEFAULT 0.0 COMMENT '频率惩罚',
  `created_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `updated_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `creator` bigint NOT NULL COMMENT '创建人',
  PRIMARY KEY (`id`),
  KEY `idx_tenant_id` (`tenant_id`),
  KEY `idx_default_model_id` (`default_model_id`),
  KEY `idx_status` (`status`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='智能体表';
```

### 2.2.2 智能体提示词配置表（agent_prompt）

sql

```
CREATE TABLE `agent_prompt` (
  `id` bigint NOT NULL AUTO_INCREMENT COMMENT 'ID',
  `tenant_id` varchar(32) NOT NULL COMMENT '租户ID',
  `agent_id` bigint NOT NULL COMMENT '智能体ID',
  `system_prompt` text NOT NULL COMMENT '系统提示词',
  `prompt_template` text COMMENT '提示词模板',
  `version` varchar(32) NOT NULL DEFAULT 'v1.0' COMMENT '版本',
  `is_default` tinyint NOT NULL DEFAULT 1 COMMENT '是否默认',
  `created_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `updated_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`),
  KEY `idx_agent_id` (`agent_id`),
  KEY `idx_version` (`version`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='智能体提示词配置表';
```

### 2.2.3 会话表（session）

sql

```
CREATE TABLE `session` (
  `id` bigint NOT NULL AUTO_INCREMENT COMMENT 'ID',
  `tenant_id` varchar(32) NOT NULL COMMENT '租户ID',
  `session_id` varchar(64) NOT NULL COMMENT '会话ID',
  `agent_id` bigint NOT NULL COMMENT '智能体ID',
  `user_id` bigint NOT NULL COMMENT '用户ID',
  `title` varchar(255) NOT NULL COMMENT '会话标题',
  `status` tinyint NOT NULL DEFAULT 1 COMMENT '状态：1-正常 0-结束',
  `created_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `updated_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `end_time` datetime DEFAULT NULL COMMENT '结束时间',
  PRIMARY KEY (`id`),
  UNIQUE KEY `uk_session_id` (`session_id`),
  KEY `idx_agent_id` (`agent_id`),
  KEY `idx_user_id` (`user_id`),
  KEY `idx_status` (`status`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='会话表';
```

### 2.2.4 对话消息表（chat_message）

sql

```
CREATE TABLE `chat_message` (
  `id` bigint NOT NULL AUTO_INCREMENT COMMENT 'ID',
  `tenant_id` varchar(32) NOT NULL COMMENT '租户ID',
  `session_id` varchar(64) NOT NULL COMMENT '会话ID',
  `agent_id` bigint NOT NULL COMMENT '智能体ID',
  `user_id` bigint NOT NULL COMMENT '用户ID',
  `role` varchar(32) NOT NULL COMMENT '角色：user/assistant/system',
  `content` text NOT NULL COMMENT '消息内容',
  `content_type` varchar(32) NOT NULL DEFAULT 'text' COMMENT '内容类型：text/markdown/image',
  `token_usage` int DEFAULT NULL COMMENT 'Token消耗',
  `model_id` bigint DEFAULT NULL COMMENT '使用的模型ID',
  `created_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`),
  KEY `idx_session_id` (`session_id`),
  KEY `idx_role` (`role`),
  KEY `idx_created_at` (`created_at`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='对话消息表';
```

---

## 2.3 技能管理（db_skill）

### 2.3.1 技能表（skill）

sql

```
CREATE TABLE `skill` (
  `id` bigint NOT NULL AUTO_INCREMENT COMMENT '技能ID',
  `tenant_id` varchar(32) NOT NULL COMMENT '租户ID',
  `skill_name` varchar(128) NOT NULL COMMENT '技能名称',
  `skill_code` varchar(64) NOT NULL COMMENT '技能编码',
  `description` text COMMENT '技能描述',
  `category` varchar(64) DEFAULT NULL COMMENT '技能分类',
  `tags` varchar(255) DEFAULT NULL COMMENT '标签，逗号分隔',
  `status` tinyint NOT NULL DEFAULT 0 COMMENT '状态：0-草稿 1-待审核 2-已上架 3-已下架',
  `current_version` varchar(32) DEFAULT NULL COMMENT '当前版本',
  `installed_count` int NOT NULL DEFAULT 0 COMMENT '安装次数',
  `created_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `updated_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `creator` bigint NOT NULL COMMENT '创建人',
  PRIMARY KEY (`id`),
  UNIQUE KEY `uk_tenant_skill` (`tenant_id`,`skill_code`),
  KEY `idx_status` (`status`),
  KEY `idx_category` (`category`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='技能表';
```

### 2.3.2 技能版本表（skill_version）

sql

```
CREATE TABLE `skill_version` (
  `id` bigint NOT NULL AUTO_INCREMENT COMMENT 'ID',
  `tenant_id` varchar(32) NOT NULL COMMENT '租户ID',
  `skill_id` bigint NOT NULL COMMENT '技能ID',
  `version` varchar(32) NOT NULL COMMENT '版本号',
  `code_path` varchar(255) NOT NULL COMMENT '代码包路径',
  `entry_file` varchar(128) NOT NULL COMMENT '入口文件',
  `entry_function` varchar(128) NOT NULL COMMENT '入口函数',
  `runtime_env` varchar(64) NOT NULL DEFAULT 'python3.9' COMMENT '运行环境',
  `dependencies` text COMMENT '依赖包，JSON格式',
  `resources` text COMMENT '资源文件，JSON格式',
  `input_schema` text NOT NULL COMMENT '输入参数Schema，JSON',
  `output_schema` text NOT NULL COMMENT '输出参数Schema，JSON',
  `description` text COMMENT '版本描述',
  `status` tinyint NOT NULL DEFAULT 1 COMMENT '状态：1-正常 0-禁用',
  `created_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `updated_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `creator` bigint NOT NULL COMMENT '创建人',
  PRIMARY KEY (`id`),
  UNIQUE KEY `uk_skill_version` (`skill_id`,`version`),
  KEY `idx_status` (`status`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='技能版本表';
```

### 2.3.3 技能安装表（skill_install）

sql

```
CREATE TABLE `skill_install` (
  `id` bigint NOT NULL AUTO_INCREMENT COMMENT 'ID',
  `tenant_id` varchar(32) NOT NULL COMMENT '租户ID',
  `skill_id` bigint NOT NULL COMMENT '技能ID',
  `version_id` bigint NOT NULL COMMENT '版本ID',
  `agent_id` bigint DEFAULT NULL COMMENT '安装到的智能体ID',
  `config` text COMMENT '配置参数，JSON',
  `status` tinyint NOT NULL DEFAULT 1 COMMENT '状态：1-正常 0-禁用',
  `created_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `updated_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`),
  UNIQUE KEY `uk_tenant_skill_agent` (`tenant_id`,`skill_id`,`agent_id`),
  KEY `idx_agent_id` (`agent_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='技能安装表';
```

---


## 2.4 任务调度（db_task）

### 2.4.1 任务表（task）

sql

```
CREATE TABLE `task` (
  `id` bigint NOT NULL AUTO_INCREMENT COMMENT '任务ID',
  `tenant_id` varchar(32) NOT NULL COMMENT '租户ID',
  `task_name` varchar(128) NOT NULL COMMENT '任务名称',
  `task_code` varchar(64) NOT NULL COMMENT '任务编码',
  `agent_id` bigint NOT NULL COMMENT '关联智能体ID',
  `trigger_type` tinyint NOT NULL COMMENT '触发类型：0-即时 1-定时 2-事件',
  `cron_expression` varchar(64) DEFAULT NULL COMMENT 'Cron表达式',
  `event_topic` varchar(128) DEFAULT NULL COMMENT '事件主题',
  `input_params` text COMMENT '输入参数，JSON',
  `status` tinyint NOT NULL DEFAULT 1 COMMENT '状态：1-正常 0-暂停',
  `priority` tinyint NOT NULL DEFAULT 3 COMMENT '优先级：1-高 2-中 3-低',
  `retry_count` int NOT NULL DEFAULT 3 COMMENT '重试次数',
  `retry_interval` int NOT NULL DEFAULT 10 COMMENT '重试间隔(秒)',
  `created_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `updated_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `creator` bigint NOT NULL COMMENT '创建人',
  PRIMARY KEY (`id`),
  UNIQUE KEY `uk_tenant_task` (`tenant_id`,`task_code`),
  KEY `idx_agent_id` (`agent_id`),
  KEY `idx_trigger_type` (`trigger_type`),
  KEY `idx_status` (`status`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='任务配置表';
```

### 2.4.2 任务实例表（task_instance）

sql

```
CREATE TABLE `task_instance` (
  `id` bigint NOT NULL AUTO_INCREMENT COMMENT '实例ID',
  `tenant_id` varchar(32) NOT NULL COMMENT '租户ID',
  `task_id` bigint NOT NULL COMMENT '任务ID',
  `instance_id` varchar(64) NOT NULL COMMENT '全局唯一实例ID',
  `trigger_way` tinyint NOT NULL COMMENT '触发方式：0-自动 1-手动',
  `status` tinyint NOT NULL COMMENT '状态：0-待执行 1-执行中 2-成功 3-失败 4-终止',
  `start_time` datetime DEFAULT NULL COMMENT '开始时间',
  `end_time` datetime DEFAULT NULL COMMENT '结束时间',
  `cost_ms` bigint DEFAULT NULL COMMENT '耗时(毫秒)',
  `retry_times` int NOT NULL DEFAULT 0 COMMENT '已重试次数',
  `error_msg` text DEFAULT NULL COMMENT '错误信息',
  `created_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`),
  UNIQUE KEY `uk_instance_id` (`instance_id`),
  KEY `idx_task_id` (`task_id`),
  KEY `idx_status` (`status`),
  KEY `idx_created_at` (`created_at`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='任务实例执行表';
```

### 2.4.3 任务 DAG 流程表（task_dag）

sql

```
CREATE TABLE `task_dag` (
  `id` bigint NOT NULL AUTO_INCREMENT COMMENT 'ID',
  `tenant_id` varchar(32) NOT NULL COMMENT '租户ID',
  `instance_id` varchar(64) NOT NULL COMMENT '任务实例ID',
  `node_id` varchar(64) NOT NULL COMMENT '节点ID',
  `node_name` varchar(128) NOT NULL COMMENT '节点名称',
  `node_type` varchar(32) NOT NULL COMMENT '节点类型：skill/agent/condition',
  `prev_node_ids` varchar(255) DEFAULT NULL COMMENT '前驱节点，逗号分隔',
  `status` tinyint NOT NULL DEFAULT 0 COMMENT '节点状态',
  `start_time` datetime DEFAULT NULL,
  `end_time` datetime DEFAULT NULL,
  `result` text DEFAULT NULL COMMENT '节点输出结果',
  PRIMARY KEY (`id`),
  KEY `idx_instance_id` (`instance_id`),
  KEY `idx_node_id` (`node_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='任务DAG流程节点表';
```

---

## 2.5 模型管理（db_model）

### 2.5.1 模型配置表（model_config）

sql

```
CREATE TABLE `model_config` (
  `id` bigint NOT NULL AUTO_INCREMENT COMMENT '模型ID',
  `tenant_id` varchar(32) NOT NULL COMMENT '租户ID',
  `model_name` varchar(128) NOT NULL COMMENT '模型名称',
  `model_type` varchar(32) NOT NULL COMMENT '模型类型：chat/embedding/tts',
  `provider` varchar(64) NOT NULL COMMENT '厂商：doubao/ali/baidu/openai',
  `endpoint` varchar(255) DEFAULT NULL COMMENT '接口地址',
  `api_key` varchar(255) DEFAULT NULL COMMENT '密钥',
  `secret_key` varchar(255) DEFAULT NULL COMMENT '密钥',
  `max_tokens` int DEFAULT 4096 COMMENT '最大token',
  `weight` int NOT NULL DEFAULT 10 COMMENT '权重，用于负载均衡',
  `status` tinyint NOT NULL DEFAULT 1 COMMENT '状态：1-启用 0-禁用',
  `created_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `updated_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`),
  KEY `idx_tenant_id` (`tenant_id`),
  KEY `idx_model_type` (`model_type`),
  KEY `idx_status` (`status`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='大模型配置表';
```

### 2.5.2 模型调用记录表（model_call_record）

sql

```
CREATE TABLE `model_call_record` (
  `id` bigint NOT NULL AUTO_INCREMENT COMMENT 'ID',
  `tenant_id` varchar(32) NOT NULL COMMENT '租户ID',
  `model_id` bigint NOT NULL COMMENT '模型ID',
  `agent_id` bigint DEFAULT NULL COMMENT '智能体ID',
  `session_id` varchar(64) DEFAULT NULL COMMENT '会话ID',
  `user_id` bigint DEFAULT NULL COMMENT '用户ID',
  `prompt_tokens` int NOT NULL DEFAULT 0 COMMENT '提示token',
  `completion_tokens` int NOT NULL DEFAULT 0 COMMENT '回复token',
  `total_tokens` int NOT NULL DEFAULT 0 COMMENT '总token',
  `call_source` varchar(32) NOT NULL COMMENT '调用来源：chat/skill/task',
  `status` tinyint NOT NULL COMMENT '0-失败 1-成功',
  `error_msg` text DEFAULT NULL,
  `call_time` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`),
  KEY `idx_model_id` (`model_id`),
  KEY `idx_tenant_id` (`tenant_id`),
  KEY `idx_call_time` (`call_time`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='模型调用日志表';
```

---

## 2.6 系统与审计（db_system）

### 2.6.1 操作审计表（audit_operation_log）

sql

```
CREATE TABLE `audit_operation_log` (
  `id` bigint NOT NULL AUTO_INCREMENT COMMENT 'ID',
  `tenant_id` varchar(32) NOT NULL COMMENT '租户ID',
  `user_id` bigint DEFAULT NULL COMMENT '用户ID',
  `module` varchar(64) NOT NULL COMMENT '模块：agent/skill/task/user',
  `operation` varchar(64) NOT NULL COMMENT '操作：create/update/delete/exec',
  `resource_id` varchar(64) DEFAULT NULL COMMENT '资源ID',
  `client_ip` varchar(64) DEFAULT NULL COMMENT 'IP',
  `user_agent` text DEFAULT NULL COMMENT 'UA',
  `request_id` varchar(64) DEFAULT NULL COMMENT '请求ID',
  `status` tinyint NOT NULL COMMENT '0-失败 1-成功',
  `remark` text DEFAULT NULL COMMENT '备注',
  `created_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`),
  KEY `idx_tenant_id` (`tenant_id`),
  KEY `idx_user_id` (`user_id`),
  KEY `idx_module` (`module`),
  KEY `idx_created_at` (`created_at`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='操作审计日志';
```

### 2.6.2 登录日志表（audit_login_log）

sql

```
CREATE TABLE `audit_login_log` (
  `id` bigint NOT NULL AUTO_INCREMENT COMMENT 'ID',
  `tenant_id` varchar(32) NOT NULL COMMENT '租户ID',
  `user_id` bigint NOT NULL COMMENT '用户ID',
  `login_type` varchar(32) DEFAULT 'password' COMMENT '登录方式',
  `client_ip` varchar(64) DEFAULT NULL COMMENT 'IP',
  `user_agent` text DEFAULT NULL,
  `status` tinyint NOT NULL COMMENT '0-失败 1-成功',
  `fail_reason` varchar(255) DEFAULT NULL,
  `login_time` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`),
  KEY `idx_user_id` (`user_id`),
  KEY `idx_login_time` (`login_time`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='登录日志表';
```

### 2.6.3 系统配置表（sys_config）

sql

```
CREATE TABLE `sys_config` (
  `id` bigint NOT NULL AUTO_INCREMENT COMMENT 'ID',
  `tenant_id` varchar(32) NOT NULL COMMENT '租户ID',
  `config_key` varchar(128) NOT NULL COMMENT '配置键',
  `config_value` text DEFAULT NULL COMMENT '配置值',
  `description` varchar(255) DEFAULT NULL COMMENT '说明',
  `created_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `updated_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`),
  UNIQUE KEY `uk_tenant_key` (`tenant_id`,`config_key`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='系统全局配置表';
```

---

## 3. MongoDB 集合设计（arkclaw_logs）

### 3.1 chat_history（对话历史）

json

```
{
  "_id": "ObjectId",
  "tenantId": "string",
  "sessionId": "string",
  "agentId": NumberLong,
  "userId": NumberLong,
  "messages": [
    {
      "role": "user/assistant",
      "content": "string",
      "contentType": "text/markdown",
      "createdAt": "ISODate"
    }
  ],
  "tokenUsage": {
    "prompt": NumberInt,
    "completion": NumberInt,
    "total": NumberInt
  },
  "createdAt": "ISODate",
  "updatedAt": "ISODate"
}
```

### 3.2 task_execution_log（任务执行日志）

json

```
{
  "_id": "ObjectId",
  "tenantId": "string",
  "instanceId": "string",
  "nodeId": "string",
  "logLevel": "info/error/debug",
  "content": "string",
  "createdAt": "ISODate"
}
```

---

## 4. Milvus 集合设计（向量库）

### 4.1 agent_memory（智能体记忆向量库）

- 集合名：`agent_memory`
- 维度：1536
- 字段：
    
    - `embedding` (FLOAT_VECTOR, 1536)
    - `tenantId` (VARCHAR)
    - `agentId` (INT64)
    - `memoryId` (VARCHAR)
    - `content` (VARCHAR)
    - `createdAt` (INT64)
    
- 索引：HNSW

### 4.2 skill_knowledge（技能知识库）

- 集合名：`skill_knowledge`
- 维度：1536
- 字段：
    
    - `embedding` (FLOAT_VECTOR, 1536)
    - `skillId` (INT64)
    - `version` (VARCHAR)
    - `content` (VARCHAR)
    
- 索引：IVF_FLAT

---

# 5. Redis Key 规范设计

- 登录令牌：`auth:token:{userId}`
- 分布式锁：`lock:{biz}:{id}`
- 限流计数器：`limit:ip:{ip}:{seconds}`
- 任务调度队列：`task:queue:{priority}`
- 热点缓存：`cache:agent:{agentId}`
- 会话上下文：`session:context:{sessionId}`

---

# 6. 表结构设计规范总结

1. 所有表强制携带 `tenant_id`，用于多租户逻辑隔离
2. 所有表统一包含 `created_at`、`updated_at`
3. 大文本、JSON 结构、日志类数据统一放入 MongoDB
4. 高频写入、高并发查询表按时间 / ID 水平分表
5. 敏感字段加密存储，日志脱敏
6. 索引只建业务必需，避免过度索引

---

接下来我将继续输出 **LLD 第三部分：核心业务时序图设计**（包含对话时序、技能调用时序、任务执行时序），继续不中断输出。

好

# ArkClaw / ByteClaw 详细设计文档（LLD）

## 第二部分：数据库表结构详细设计（续）

---

## 2.4 任务调度（db_task）（续）

### 2.4.3 任务实例表（task_instance）

sql

```
CREATE TABLE `task_instance` (
  `id` bigint NOT NULL AUTO_INCREMENT COMMENT '实例ID',
  `tenant_id` varchar(32) NOT NULL COMMENT '租户ID',
  `task_id` bigint NOT NULL COMMENT '任务ID',
  `instance_id` varchar(64) NOT NULL COMMENT '全局唯一实例ID',
  `trigger_way` tinyint NOT NULL COMMENT '触发方式：0-自动 1-手动',
  `status` tinyint NOT NULL COMMENT '状态：0-待执行 1-执行中 2-成功 3-失败 4-终止',
  `start_time` datetime DEFAULT NULL COMMENT '开始时间',
  `end_time` datetime DEFAULT NULL COMMENT '结束时间',
  `cost_ms` bigint DEFAULT NULL COMMENT '耗时(毫秒)',
  `retry_times` int NOT NULL DEFAULT 0 COMMENT '已重试次数',
  `error_msg` text DEFAULT NULL COMMENT '错误信息',
  `created_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`),
  UNIQUE KEY `uk_instance_id` (`instance_id`),
  KEY `idx_task_id` (`task_id`),
  KEY `idx_status` (`status`),
  KEY `idx_created_at` (`created_at`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='任务实例执行表';
```

### 2.4.4 任务 DAG 节点表（task_dag_node）

sql

```
CREATE TABLE `task_dag_node` (
  `id` bigint NOT NULL AUTO_INCREMENT COMMENT '节点ID',
  `tenant_id` varchar(32) NOT NULL COMMENT '租户ID',
  `instance_id` varchar(64) NOT NULL COMMENT '任务实例ID',
  `node_id` varchar(64) NOT NULL COMMENT '节点唯一标识',
  `node_name` varchar(128) NOT NULL COMMENT '节点名称',
  `node_type` varchar(32) NOT NULL COMMENT '节点类型：skill/agent/condition',
  `prev_node_ids` varchar(255) DEFAULT NULL COMMENT '前驱节点，逗号分隔',
  `status` tinyint NOT NULL DEFAULT 0 COMMENT '状态：0-待执行 1-执行中 2-成功 3-失败',
  `input_params` text DEFAULT NULL COMMENT '输入参数JSON',
  `output_result` text DEFAULT NULL COMMENT '输出结果JSON',
  `start_time` datetime DEFAULT NULL,
  `end_time` datetime DEFAULT NULL,
  `cost_ms` bigint DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `idx_instance_id` (`instance_id`),
  KEY `idx_node_id` (`node_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='任务DAG流程节点表';
```

### 2.4.5 任务执行日志表（task_exec_log）

sql

```
CREATE TABLE `task_exec_log` (
  `id` bigint NOT NULL AUTO_INCREMENT COMMENT '日志ID',
  `tenant_id` varchar(32) NOT NULL COMMENT '租户ID',
  `instance_id` varchar(64) NOT NULL COMMENT '任务实例ID',
  `node_id` varchar(64) DEFAULT NULL COMMENT 'DAG节点ID（可选）',
  `log_level` varchar(32) NOT NULL COMMENT '日志级别：info/error/debug',
  `content` text NOT NULL COMMENT '日志内容',
  `created_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`),
  KEY `idx_instance_id` (`instance_id`),
  KEY `idx_created_at` (`created_at`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='任务执行日志表';
```

---

## 2.5 模型管理（db_model）

### 2.5.1 模型配置表（model_config）

sql

```
CREATE TABLE `model_config` (
  `id` bigint NOT NULL AUTO_INCREMENT COMMENT '模型ID',
  `tenant_id` varchar(32) NOT NULL COMMENT '租户ID',
  `model_name` varchar(128) NOT NULL COMMENT '模型名称',
  `model_type` varchar(32) NOT NULL COMMENT '模型类型：chat/embedding/tts',
  `provider` varchar(64) NOT NULL COMMENT '厂商：doubao/ali/baidu/openai',
  `endpoint` varchar(255) DEFAULT NULL COMMENT '接口地址',
  `api_key` varchar(255) DEFAULT NULL COMMENT 'API密钥（加密存储）',
  `secret_key` varchar(255) DEFAULT NULL COMMENT '密钥（加密存储）',
  `max_tokens` int DEFAULT 4096 COMMENT '最大Token数',
  `weight` int NOT NULL DEFAULT 10 COMMENT '负载均衡权重',
  `timeout` int NOT NULL DEFAULT 30000 COMMENT '超时时间(毫秒)',
  `status` tinyint NOT NULL DEFAULT 1 COMMENT '状态：1-启用 0-禁用',
  `created_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `updated_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`),
  KEY `idx_tenant_id` (`tenant_id`),
  KEY `idx_model_type` (`model_type`),
  KEY `idx_status` (`status`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='大模型配置表';
```

### 2.5.2 模型调用记录表（model_call_record）

sql

```
CREATE TABLE `model_call_record` (
  `id` bigint NOT NULL AUTO_INCREMENT COMMENT '记录ID',
  `tenant_id` varchar(32) NOT NULL COMMENT '租户ID',
  `model_id` bigint NOT NULL COMMENT '模型ID',
  `agent_id` bigint DEFAULT NULL COMMENT '智能体ID（可选）',
  `task_id` bigint DEFAULT NULL COMMENT '任务ID（可选）',
  `session_id` varchar(64) DEFAULT NULL COMMENT '会话ID（可选）',
  `user_id` bigint DEFAULT NULL COMMENT '用户ID',
  `prompt_tokens` int NOT NULL DEFAULT 0 COMMENT '提示Token数',
  `completion_tokens` int NOT NULL DEFAULT 0 COMMENT '回复Token数',
  `total_tokens` int NOT NULL DEFAULT 0 COMMENT '总Token数',
  `call_source` varchar(32) NOT NULL COMMENT '调用来源：chat/skill/task',
  `status` tinyint NOT NULL COMMENT '状态：0-失败 1-成功',
  `error_msg` text DEFAULT NULL COMMENT '错误信息',
  `call_time` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`),
  KEY `idx_model_id` (`model_id`),
  KEY `idx_tenant_id` (`tenant_id`),
  KEY `idx_call_time` (`call_time`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='模型调用记录表';
```

### 2.5.3 模型配额表（model_quota）

sql

```
CREATE TABLE `model_quota` (
  `id` bigint NOT NULL AUTO_INCREMENT COMMENT '配额ID',
  `tenant_id` varchar(32) NOT NULL COMMENT '租户ID',
  `model_id` bigint NOT NULL COMMENT '模型ID',
  `daily_quota` bigint NOT NULL DEFAULT 1000000 COMMENT '日Token配额',
  `used_quota` bigint NOT NULL DEFAULT 0 COMMENT '已使用配额',
  `reset_time` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '配额重置时间',
  `created_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `updated_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`),
  UNIQUE KEY `uk_tenant_model` (`tenant_id`,`model_id`),
  KEY `idx_model_id` (`model_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='模型Token配额表';
```

---

## 2.6 沙箱与技能（db_skill + db_sandbox）

### 2.6.1 技能表（skill）

sql

```
CREATE TABLE `skill` (
  `id` bigint NOT NULL AUTO_INCREMENT COMMENT '技能ID',
  `tenant_id` varchar(32) NOT NULL COMMENT '租户ID',
  `skill_name` varchar(128) NOT NULL COMMENT '技能名称',
  `skill_code` varchar(64) NOT NULL COMMENT '技能编码',
  `category` varchar(64) DEFAULT NULL COMMENT '技能分类',
  `tags` varchar(255) DEFAULT NULL COMMENT '标签，逗号分隔',
  `description` text DEFAULT NULL COMMENT '技能描述',
  `status` tinyint NOT NULL DEFAULT 0 COMMENT '状态：0-草稿 1-待审核 2-已上架 3-已下架',
  `installed_count` int NOT NULL DEFAULT 0 COMMENT '安装次数',
  `created_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `updated_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `creator` bigint NOT NULL COMMENT '创建人ID',
  PRIMARY KEY (`id`),
  UNIQUE KEY `uk_tenant_skill` (`tenant_id`,`skill_code`),
  KEY `idx_status` (`status`),
  KEY `idx_category` (`category`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='技能主表';
```

### 2.6.2 技能版本表（skill_version）

sql

```
CREATE TABLE `skill_version` (
  `id` bigint NOT NULL AUTO_INCREMENT COMMENT '版本ID',
  `tenant_id` varchar(32) NOT NULL COMMENT '租户ID',
  `skill_id` bigint NOT NULL COMMENT '技能ID',
  `version` varchar(32) NOT NULL COMMENT '版本号：v1.0.0',
  `code_path` varchar(255) NOT NULL COMMENT '代码包路径（OSS/MinIO）',
  `entry_file` varchar(128) NOT NULL COMMENT '入口文件',
  `entry_function` varchar(128) NOT NULL COMMENT '入口函数',
  `runtime_env` varchar(64) NOT NULL DEFAULT 'python3.9' COMMENT '运行环境',
  `dependencies` text DEFAULT NULL COMMENT '依赖包，JSON格式',
  `memory_limit` int NOT NULL DEFAULT 512 COMMENT '内存限制(MB)',
  `timeout` int NOT NULL DEFAULT 30 COMMENT '超时时间(秒)',
  `status` tinyint NOT NULL DEFAULT 1 COMMENT '状态：1-启用 0-禁用',
  `is_default` tinyint NOT NULL DEFAULT 0 COMMENT '是否默认版本',
  `created_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `updated_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`),
  UNIQUE KEY `uk_skill_version` (`skill_id`,`version`),
  KEY `idx_tenant_id` (`tenant_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='技能版本表';
```

### 2.6.3 沙箱执行记录表（sandbox_exec_record）

sql

```
CREATE TABLE `sandbox_exec_record` (
  `id` bigint NOT NULL AUTO_INCREMENT COMMENT '记录ID',
  `tenant_id` varchar(32) NOT NULL COMMENT '租户ID',
  `exec_id` varchar(64) NOT NULL COMMENT '执行ID',
  `skill_id` bigint DEFAULT NULL COMMENT '技能ID（可选）',
  `skill_version_id` bigint DEFAULT NULL COMMENT '技能版本ID（可选）',
  `task_instance_id` varchar(64) DEFAULT NULL COMMENT '任务实例ID（可选）',
  `code_content` text DEFAULT NULL COMMENT '执行的代码内容',
  `input_params` text DEFAULT NULL COMMENT '输入参数JSON',
  `output_result` text DEFAULT NULL COMMENT '输出结果JSON',
  `status` tinyint NOT NULL COMMENT '状态：0-失败 1-成功',
  `error_msg` text DEFAULT NULL COMMENT '错误信息',
  `memory_used` int DEFAULT NULL COMMENT '内存使用(KB)',
  `cpu_used` int DEFAULT NULL COMMENT 'CPU使用(ms)',
  `exec_time` int DEFAULT NULL COMMENT '执行时间(ms)',
  `created_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`),
  UNIQUE KEY `uk_exec_id` (`exec_id`),
  KEY `idx_skill_id` (`skill_id`),
  KEY `idx_task_instance_id` (`task_instance_id`),
  KEY `idx_created_at` (`created_at`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='沙箱执行记录表';
```

---

## 2.7 系统与审计（db_system）

### 2.7.1 操作审计表（audit_operation_log）

sql

```
CREATE TABLE `audit_operation_log` (
  `id` bigint NOT NULL AUTO_INCREMENT COMMENT '日志ID',
  `tenant_id` varchar(32) NOT NULL COMMENT '租户ID',
  `user_id` bigint NOT NULL COMMENT '操作用户ID',
  `module` varchar(64) NOT NULL COMMENT '操作模块：agent/skill/task/model',
  `operation` varchar(64) NOT NULL COMMENT '操作类型：create/update/delete/exec',
  `resource_id` varchar(64) NOT NULL COMMENT '资源ID',
  `resource_type` varchar(32) NOT NULL COMMENT '资源类型：agent/skill/task',
  `client_ip` varchar(64) DEFAULT NULL COMMENT '客户端IP',
  `user_agent` text DEFAULT NULL COMMENT '用户代理',
  `request_id` varchar(64) DEFAULT NULL COMMENT '请求ID',
  `status` tinyint NOT NULL COMMENT '状态：0-失败 1-成功',
  `operation_content` text DEFAULT NULL COMMENT '操作内容JSON',
  `created_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`),
  KEY `idx_tenant_id` (`tenant_id`),
  KEY `idx_user_id` (`user_id`),
  KEY `idx_module` (`module`),
  KEY `idx_created_at` (`created_at`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='操作审计日志表';
```

### 2.7.2 登录日志表（audit_login_log）

sql

```
CREATE TABLE `audit_login_log` (
  `id` bigint NOT NULL AUTO_INCREMENT COMMENT '日志ID',
  `tenant_id` varchar(32) NOT NULL COMMENT '租户ID',
  `user_id` bigint NOT NULL COMMENT '用户ID',
  `login_type` varchar(32) NOT NULL COMMENT '登录方式：password/sso/feishu',
  `client_ip` varchar(64) DEFAULT NULL COMMENT '登录IP',
  `user_agent` text DEFAULT NULL COMMENT '用户代理',
  `status` tinyint NOT NULL COMMENT '状态：0-失败 1-成功',
  `fail_reason` varchar(255) DEFAULT NULL COMMENT '失败原因',
  `login_time` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`),
  KEY `idx_user_id` (`user_id`),
  KEY `idx_login_time` (`login_time`),
  KEY `idx_status` (`status`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='登录审计日志表';
```

### 2.7.3 系统配置表（sys_config）

sql

```
CREATE TABLE `sys_config` (
  `id` bigint NOT NULL AUTO_INCREMENT COMMENT '配置ID',
  `tenant_id` varchar(32) NOT NULL COMMENT '租户ID（全局配置填global）',
  `config_key` varchar(128) NOT NULL COMMENT '配置键',
  `config_value` text DEFAULT NULL COMMENT '配置值',
  `config_type` varchar(32) NOT NULL DEFAULT 'string' COMMENT '配置类型：string/json/int',
  `description` varchar(255) DEFAULT NULL COMMENT '配置说明',
  `status` tinyint NOT NULL DEFAULT 1 COMMENT '状态：1-启用 0-禁用',
  `created_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `updated_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`),
  UNIQUE KEY `uk_tenant_key` (`tenant_id`,`config_key`),
  KEY `idx_config_key` (`config_key`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='系统配置表';
```

### 2.7.4 通知表（notification）

sql

```
CREATE TABLE `notification` (
  `id` bigint NOT NULL AUTO_INCREMENT COMMENT '通知ID',
  `tenant_id` varchar(32) NOT NULL COMMENT '租户ID',
  `user_id` bigint NOT NULL COMMENT '接收用户ID',
  `title` varchar(128) NOT NULL COMMENT '通知标题',
  `content` text NOT NULL COMMENT '通知内容',
  `notify_type` varchar(32) NOT NULL COMMENT '通知类型：task/audit/skill',
  `read_status` tinyint NOT NULL DEFAULT 0 COMMENT '阅读状态：0-未读 1-已读',
  `link` varchar(255) DEFAULT NULL COMMENT '跳转链接',
  `created_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `read_at` datetime DEFAULT NULL COMMENT '阅读时间',
  PRIMARY KEY (`id`),
  KEY `idx_tenant_id` (`tenant_id`),
  KEY `idx_user_id` (`user_id`),
  KEY `idx_read_status` (`read_status`),
  KEY `idx_created_at` (`created_at`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='系统通知表';
```

---

## 3. MongoDB 集合设计（arkclaw_logs）

MongoDB 主要用于存储非结构化、高写入、无需强事务的数据，所有集合均按 `tenantId` 字段分片，保障多租户隔离。

### 3.1 对话历史集合（chat_history）

json

```
{
  "_id": "ObjectId",
  "tenantId": "string",          // 租户ID
  "sessionId": "string",         // 会话ID
  "agentId": NumberLong,         // 智能体ID
  "userId": NumberLong,          // 用户ID
  "messages": [
    {
      "role": "user/assistant/system", // 角色
      "content": "string",            // 消息内容
      "contentType": "text/markdown", // 内容类型
      "tokenUsage": {                 // Token消耗
        "prompt": NumberInt,
        "completion": NumberInt,
        "total": NumberInt
      },
      "createdAt": "ISODate"          // 消息时间
    }
  ],
  "createdAt": "ISODate",         // 会话创建时间
  "updatedAt": "ISODate",         // 会话更新时间
  "status": NumberInt             // 会话状态：1-正常 0-结束
}
```

### 3.2 任务执行日志集合（task_execution_log）

json

```
{
  "_id": "ObjectId",
  "tenantId": "string",
  "instanceId": "string",         // 任务实例ID
  "taskId": NumberLong,           // 任务ID
  "nodeLogs": [
    {
      "nodeId": "string",         // DAG节点ID
      "nodeName": "string",       // 节点名称
      "status": NumberInt,        // 节点状态
      "input": "string",          // 输入参数
      "output": "string",         // 输出结果
      "errorMsg": "string",       // 错误信息
      "startTime": "ISODate",
      "endTime": "ISODate",
      "costMs": NumberLong        // 耗时毫秒
    }
  ],
  "createdAt": "ISODate"
}
```

### 3.3 技能调试日志集合（skill_debug_log）

json

```
{
  "_id": "ObjectId",
  "tenantId": "string",
  "skillId": NumberLong,
  "versionId": NumberLong,
  "userId": NumberLong,
  "execId": "string",             // 沙箱执行ID
  "inputParams": "string",        // 输入参数JSON
  "codeContent": "string",        // 执行的代码
  "outputResult": "string",       // 输出结果
  "errorMsg": "string",           // 错误信息
  "memoryUsed": NumberInt,        // 内存使用(KB)
  "cpuUsed": NumberInt,           // CPU使用(ms)
  "execTime": NumberInt,          // 执行时间(ms)
  "createdAt": "ISODate"
}
```

---

## 4. Milvus 向量库设计

Milvus 用于存储向量数据，支撑智能体记忆、知识库检索等场景，所有集合均按 `tenantId` 进行分区，保障多租户隔离。

### 4.1 智能体记忆向量集合（agent_memory）

表格

|字段名|字段类型|描述|
|---|---|---|
|tenantId|VARCHAR(32)|租户 ID（分区键）|
|agentId|INT64|智能体 ID|
|memoryId|VARCHAR(64)|记忆唯一标识|
|content|VARCHAR(2048)|记忆文本内容|
|embedding|FLOAT_VECTOR|向量（1536 维）|
|createdAt|INT64|创建时间戳（毫秒）|

### 4.2 技能知识库向量集合（skill_knowledge）

表格

|字段名|字段类型|描述|
|---|---|---|
|tenantId|VARCHAR(32)|租户 ID（分区键）|
|skillId|INT64|技能 ID|
|version|VARCHAR(32)|技能版本|
|content|VARCHAR(2048)|知识库文本内容|
|embedding|FLOAT_VECTOR|向量（1536 维）|
|createdAt|INT64|创建时间戳（毫秒）|

---

## 5. 表结构设计规范补充

1. 所有表必须包含 `tenant_id` 字段，作为多租户隔离的核心标识，无例外；
2. 敏感字段（如 `api_key`、`secret_key`）需通过 AES-256 加密存储，禁止明文；
3. 时间字段统一使用 `datetime` 类型，格式为 `yyyy-MM-dd HH:mm:ss`，禁止使用 `timestamp` 类型；
4. 状态字段统一使用 `tinyint`，含义需在表注释中明确，全局保持一致（1 - 启用 / 正常，0 - 禁用 / 异常）；
5. 所有表必须包含 `created_at`、`updated_at` 字段，用于数据追踪；
6. 大文本字段（如 `content`、`error_msg`）使用 `text` 类型，避免使用 `varchar` 超出长度；
7. 索引设计遵循 “按需创建” 原则，避免过度索引，每个表索引数量不超过 5 个；
8. 分表表名统一格式：`表名_时间戳`（如 `task_log_202604`），按月份分表。