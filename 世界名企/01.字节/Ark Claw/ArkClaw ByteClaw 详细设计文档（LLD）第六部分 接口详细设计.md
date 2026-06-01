# ArkClaw / ByteClaw 详细设计文档（LLD）

## 第六部分 接口详细设计

### 6.1 接口设计总则

1. 统一采用 **RESTful** 风格，对外暴露 HTTP API，内部服务通过 gRPC 通信
2. 统一请求头：`Tenant-Id`、`Request-Id`、`Auth-Token`
3. 统一返回结构：`code + msg + data + requestId`
4. 接口权限基于 RBAC，按租户隔离
5. CDM（公共数据模型）统一对齐，字段命名、枚举、结构与平台层规范保持一致
6. 超时控制：查询接口 3s，执行类接口 10s，异步任务通过任务 ID 轮询

---

## 6.2 统一返回结构

json

```
{
  "code": "00000",
  "msg": "success",
  "requestId": "uuid-string",
  "data": {}
}
```

## 6.3 全局错误码定义

表格

|错误码|说明|
|---|---|
|00000|成功|
|A0001|参数校验失败|
|A0002|租户不存在 / 无权限|
|A0003|认证失败 / Token 过期|
|A0004|资源不存在（Agent/Skill/DAG）|
|A0005|资源状态非法，无法执行|
|A0006|调用第三方 / 技能超时|
|A0007|并发超限 / 流控拦截|
|A0008|沙箱执行异常|
|A0009|DAG 依赖节点未完成|
|A9999|系统内部异常|

---

# 6.4 智能体管理接口（AgentService）

## 6.4.1 创建智能体

- **接口路径**：POST /arkclaw/v1/agent/create
- **功能描述**：创建 ArkClaw 智能体实例
- **权限**：ADMIN/DEVELOPER

**请求入参**

json

```
{
  "tenantId": 1001,
  "agentName": "政务问答智能体",
  "agentDesc": "面向政务咨询的多轮对话智能体",
  "modelConfig": {
    "modelName": "doubao-pro",
    "temperature": 0.7,
    "maxTokens": 2048
  },
  "memoryStrategy": 2
}
```

**返回出参**

json

```
{
  "agentId": 102431,
  "agentCode": "AGT_20260401_001",
  "status": 1
}
```

**CDM 对齐**

- agentId → cdm_agent.agent_id
- agentCode → cdm_agent.agent_code
- memoryStrategy → cdm_agent.memory_strategy

---

## 6.4.2 智能体详情查询

- **接口路径**：GET /arkclaw/v1/agent/detail
- **入参**：tenantId, agentId
- **出参**：返回完整智能体信息 + 绑定技能列表

---

# 6.5 技能管理接口（SkillService）

## 6.5.1 技能创建

- **接口路径**：POST /arkclaw/v1/skill/create
- **功能描述**：在 SkillHub 中注册原子能力

**请求入参**

json

```
{
  "tenantId": 1001,
  "skillName": "身份证信息核验",
  "skillType": 2,
  "inputSchema": {
    "type": "object",
    "properties": {
      "idCard": { "type": "string" }
    }
  },
  "outputSchema": {},
  "execConfig": {
    "timeout": 5000,
    "retry": 2
  }
}
```

**返回出参**

json

```
{
  "skillId": 51201,
  "skillCode": "SKILL_IDCARD_VERIFY"
}
```

**CDM 对齐**

- skillId → cdm_skill.skill_id
- skillType → cdm_skill.skill_type
- execConfig → cdm_skill.exec_config

---

## 6.5.2 技能执行（同步）

- **接口路径**：POST /arkclaw/v1/skill/execute/sync
- **功能描述**：同步调用原子技能，直接返回结果
- **异常码**：A0006 超时 / A0008 沙箱异常

---

# 6.6 DAG 流程编排接口（DagDefineService）

## 6.6.1 DAG 创建

- **接口路径**：POST /arkclaw/v1/dag/define/create
- **功能描述**：创建可视化编排流程

**请求入参**

json

```
{
  "tenantId": 1001,
  "dagName": "政务材料自动审核流程",
  "agentId": 102431,
  "dagGraph": {
    "nodes": [],
    "edges": [],
    "dependencies": []
  },
  "cronExpr": "0 0 1 * *?",
  "maxRetry": 3
}
```

**返回出参**

json

```
{
  "dagId": 20012,
  "dagCode": "DAG_GOV_AUDIT_001"
}
```

**CDM 对齐**

- dagId → cdm_dag_def.dag_id
- dagGraph → cdm_dag_def.dag_graph
- cronExpr → cdm_dag_def.cron_expr

---

## 6.6.2 DAG 启用 / 停用

- **接口路径**：POST /arkclaw/v1/dag/define/status
- **入参**：tenantId, dagId, status(0/1)
- **约束**：已在执行中的 DAG 不允许停用

---

# 6.7 DAG 任务执行接口（DagInstanceService）

## 6.7.1 手动触发 DAG 执行

- **接口路径**：POST /arkclaw/v1/dag/instance/trigger
- **功能描述**：立即触发一次 DAG 流程执行

**请求入参**

json

```
{
  "tenantId": 1001,
  "dagId": 20012,
  "triggerType": 2,
  "inputParams": {}
}
```

**返回出参**

json

```
{
  "instanceNo": "INS_20260401_100123",
  "status": 0
}
```

**CDM 对齐**

- instanceNo → cdm_dag_instance.instance_no
- triggerType → cdm_dag_instance.trigger_type

---

## 6.7.2 查询 DAG 执行状态

- **接口路径**：GET /arkclaw/v1/dag/instance/status
- **入参**：tenantId, instanceNo
- **出参**：整体状态 + 所有节点执行状态列表

---

# 6.8 节点执行查询接口（DagNodeInstanceService）

## 6.8.1 查询节点执行详情

- **接口路径**：GET /arkclaw/v1/dag/node/detail
- **入参**：tenantId, instanceId, nodeId
- **出参**：入参、出参、执行日志、耗时、异常堆栈

---

# 6.9 执行日志查询接口（LogQueryService）

## 6.9.1 查询任务执行日志

- **接口路径**：GET /arkclaw/v1/log/task
- **入参**：tenantId, instanceNo, pageNum, pageSize
- **出参**：日志级别、内容、时间、节点信息

---

# 6.10 权限与配额接口（AuthService）

## 6.10.1 租户配额查询

- **接口路径**：GET /arkclaw/v1/quota/tenant
- **入参**：tenantId
- **出参**：智能体数量、技能数量、并发数、日调用量

## 6.10.2 权限校验接口

- **接口路径**：POST /arkclaw/v1/auth/permission/check
- **内部接口**：用于网关层统一鉴权

---

# 6.11 内部 gRPC 接口（服务间调用）

## 6.11.1 AgentService → SkillService

- 接口：SkillExecuteAsync
- 模式：gRPC 异步调用
- 传输：instanceNo + nodeId + context + params

## 6.11.2 SkillService → SandboxService

- 接口：SandboxExec
- 功能：代码沙箱安全执行
- 返回：执行结果 + 标准输出 + 异常信息

---

# 6.12 CDM 对齐说明

1. 所有业务 ID 统一映射至公共数据模型 cdm_agent /cdm_skill/cdm_dag
2. 状态枚举、类型枚举与数据仓库层一致，无歧义
3. 时间字段统一使用 datetime 并对齐至 cdm_common.create_time
4. 租户 ID 贯穿全链路，CDM 层强制租户隔离

---

# 6.13 接口安全与限流

1. 外部接口按租户 QPS 限流：100/s
2. 执行类接口防重：基于 instanceNo 幂等
3. 敏感接口支持 IP 白名单
4. 所有请求记录审计日志