OpenClaw（原 Clawdbot/Moltbot）诞生过程中，以下技术文档构成其核心技术底座与演进记录：

### 一、核心架构与设计文档

- **ARCHITECTURE.md（主架构文档）**
    
    定义 Hub-and-Spoke 网关模型、Gateway/Agent/Channel 三层架构、WebSocket JSON-RPC 通信、沙箱执行、插件机制、安全策略（执行审批、权限隔离），是系统设计总纲。
- **Pi Agent 设计文档**
    
    核心 Agent 极简实现（<150 行），定义 bash/read/write/edit 基础工具，奠定 “AI 拥有本地电脑” 的执行范式。
- **openclaw.json 配置规范（JSON5+Zod）**
    
    系统配置 Schema、热重载规则、权限与模型路由配置，是部署与运行的核心配置文件。

### 二、原型与早期设计文档

- **WhatsApp Relay 概念验证文档（2025.11）**
    
    首个原型设计，实现 “消息转发 + 远程命令执行”，验证 AI 控制本地设备的可行性。
- **Clawdbot 早期设计文档（2026.1）**
    
    定义 “Claude + 双手” 的执行型 Agent 定位，明确多渠道接入、本地文件 / 终端 / 浏览器操作能力。

### 三、演进与版本管理文档

- **CHANGELOG.md（主变更日志）**
    
    从 Clawdbot 到 OpenClaw 的全版本迭代记录，含功能新增、架构调整、安全修复、更名节点。
- **changelog-analysis.md（变更分析）**
    
    版本间技术差异、架构演进、 breaking change 说明，支撑技术决策与兼容性管理。

### 四、开发与生态文档

- **developer-reference.md（开发者参考）**
    
    代码结构、模块接口、插件开发规范、Agent 开发指南。
- **agents-guidelines.md（Agent 开发规范）**
    
    工具调用、记忆管理、会话生命周期、安全约束的标准化开发规则。
- **security.md（安全设计文档）**
    
    沙箱隔离、执行审批、SSRF 防护、文件系统权限、认证机制的安全设计细则。

### 五、开源与社区文档

- **README.md（项目总览）**
    
    定位、快速部署、核心能力、社区入口，是项目首次公开的核心文档。
- **CONTRIBUTING.md（贡献指南）**
    
    代码提交、PR 流程、文档规范、社区协作规则。