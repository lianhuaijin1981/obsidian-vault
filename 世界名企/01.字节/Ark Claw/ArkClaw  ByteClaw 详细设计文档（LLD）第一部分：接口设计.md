# ArkClaw / ByteClaw 详细设计文档（LLD）

## 第一部分：接口设计

本文档为**后端 RESTful API 详细设计**，遵循 OpenAPI 3.0 规范，统一返回结构、统一鉴权、统一异常处理，供前端、第三方接入、飞书插件对接使用。

---

# 1. 接口通用规范

## 1.1 请求规范

- 协议：HTTPS
- 方法：GET / POST / PUT / DELETE
- 数据格式：
    
    - 查询：`Query Param`
    - 表单：`form-data`（文件）
    - JSON：`application/json`
    
- 分页统一：
    
    - `pageNo`：页码，默认 1
    - `pageSize`：每页条数，默认 10
    
- 时间格式：`yyyy-MM-dd HH:mm:ss`
- 租户标识：`X-Tenant-Id: string`（Header）
- 鉴权令牌：`Authorization: Bearer {token}`（Header）

## 1.2 统一返回结构

json

```
{
  "code": 200,
  "message": "成功",
  "requestId": "uuid-string",
  "data": {}
}
```

## 1.3 错误码规范

- 200：成功
- 400：参数错误
- 401：未登录 / Token 过期
- 403：无权限
- 404：资源不存在
- 429：限流
- 500：服务异常
- 1000~1999：业务异常

---

# 2. 认证与用户中心接口（uc-service）

## 2.1 登录

- **POST /api/v1/auth/login**
- 请求：

json

```
{
  "username": "string",
  "password": "string",
  "tenantId": "string"
}
```

- 返回：

json

```
{
  "accessToken": "string",
  "refreshToken": "string",
  "expireIn": 3600,
  "userInfo": {...}
}
```

## 2.2 刷新 Token

- **POST /api/v1/auth/refresh**
- 请求：`refreshToken`
- 返回：新 `accessToken`

## 2.3 获取当前用户信息

- **GET /api/v1/auth/info**

## 2.4 用户列表（分页）

- **GET /api/v1/user/list**
- 参数：`username`、`status`、`pageNo`、`pageSize`

## 2.5 角色列表

- **GET /api/v1/role/list**

---

# 3. 智能体接口（agent-service）

## 3.1 创建智能体

- **POST /api/v1/agent/create**

json

```
{
  "agentName": "string",
  "desc": "string",
  "icon": "url",
  "defaultModelId": 1,
  "promptConfig": {}
}
```

## 3.2 智能体列表

- **GET /api/v1/agent/list**

## 3.3 智能体详情

- **GET /api/v1/agent/detail?id=1**

## 3.4 更新智能体

- **PUT /api/v1/agent/update**

## 3.5 删除智能体

- **DELETE /api/v1/agent/delete?id=1**

## 3.6 发起对话（非流式）

- **POST /api/v1/agent/chat**

json

```
{
  "agentId": 1,
  "sessionId": "string",
  "query": "string"
}
```

## 3.7 发起流式对话（SSE）

- **GET /api/v1/agent/chat/stream**
- 参数：`agentId`、`sessionId`、`query`
- 返回：`text/event-stream`

## 3.8 会话历史列表

- **GET /api/v1/agent/session/list**

---

# 4. 技能管理接口（skill-service）

## 4.1 技能列表

- **GET /api/v1/skill/list**

## 4.2 创建技能

- **POST /api/v1/skill/create**

json

```
{
  "skillName": "string",
  "desc": "string",
  "inputParams": [],
  "outputParams": [],
  "codeContent": "string"
}
```

## 4.3 技能版本列表

- **GET /api/v1/skill/version/list?skillId=1**

## 4.4 技能调试执行

- **POST /api/v1/skill/debug**

json

```
{
  "skillId": 1,
  "version": "v1.0",
  "params": {}
}
```

## 4.5 技能上架 / 下架

- **POST /api/v1/skill/online**
- **POST /api/v1/skill/offline**

## 4.6 技能安装

- **POST /api/v1/skill/install**

---

# 5. 任务调度接口（task-service）

## 5.1 创建任务

- **POST /api/v1/task/create**

json

```
{
  "taskName": "string",
  "agentId": 1,
  "triggerType": 0/1/2, // 0即时 1定时 2事件
  "cronExp": "string", // 定时任务
  "params": {}
}
```

## 5.2 任务列表

- **GET /api/v1/task/list**

## 5.3 任务执行记录

- **GET /api/v1/task/instance/list?taskId=1**

## 5.4 终止任务

- **POST /api/v1/task/stop**

## 5.5 重试任务

- **POST /api/v1/task/retry**

## 5.6 DAG 工作流详情

- **GET /api/v1/task/dag?instanceId=xxx**

---

# 6. 模型管理接口（model-service）

## 6.1 模型列表

- **GET /api/v1/model/list**

## 6.2 模型调用记录

- **GET /api/v1/model/record/list**

## 6.3 模型配额使用情况

- **GET /api/v1/model/quota**

## 6.4 添加模型密钥

- **POST /api/v1/model/key/add**

---

# 7. 沙箱执行接口（sandbox-service）

## 7.1 执行代码沙箱

- **POST /api/v1/sandbox/run**

json

```
{
  "code": "string",
  "timeout": 30,
  "memory": 512,
  "params": {}
}
```

## 7.2 获取执行日志

- **GET /api/v1/sandbox/log?execId=xxx**

---

# 8. 审计日志接口（audit-service）

## 8.1 操作日志列表

- **GET /api/v1/audit/oplog**

## 8.2 登录日志列表

- **GET /api/v1/audit/loginlog**

## 8.3 敏感操作日志

- **GET /api/v1/audit/sensitive**

---

# 9. 文件与资源接口（resource-service）

## 9.1 文件上传

- **POST /api/v1/resource/upload**
- 类型：form-data

## 9.2 获取上传签名

- **GET /api/v1/resource/upload/sign**

---

# 10. 飞书插件开放接口（feishu-plugin-service）

## 10.1 免登授权

- **GET /api/v1/feishu/auth**

## 10.2 轻量对话

- **POST /api/v1/feishu/chat**

## 10.3 消息卡片推送回调

- **POST /api/v1/feishu/callback**