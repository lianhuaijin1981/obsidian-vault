国内使用 Claude Code 主要有三种合规路径：**官方直连（需海外网络 + 信用卡）、API 中转（主流，支持国内支付）、国产模型兼容（免翻墙，低成本）**。下面是完整可落地的方案与配置。

---

### 一、先安装 Claude Code（所有方案通用）

#### 1. 安装 Node.js

Claude Code 依赖 Node.js 18+，先安装：

- 官网：[https://nodejs.org/](https://nodejs.org/)
- 国内镜像：[https://npmmirror.com/](https://npmmirror.com/)

#### 2. 安装 CLI（国内镜像加速）

bash

运行

```
# 切换 npm 国内镜像
npm config set registry https://registry.npmmirror.com
# 全局安装
npm install -g @anthropic-ai/claude-code
# 验证安装
claude --version
```

---

### 二、方案一：官方直连（完整功能，适合有条件者）

#### 前提

- 稳定海外网络（合规跨境网络）
- Anthropic 账号 + 海外信用卡（Visa/Mastercard）
- API Key（在 Anthropic Console 创建）

#### 配置（macOS/Linux）

bash

运行

```
# 临时生效（当前终端）
export ANTHROPIC_AUTH_TOKEN="sk-ant-你的API密钥"
# 永久生效（写入 ~/.zshrc 或 ~/.bashrc）
echo 'export ANTHROPIC_AUTH_TOKEN="sk-ant-你的API密钥"' >> ~/.zshrc
source ~/.zshrc
```

#### 启动

bash

运行

```
# 进入项目目录
cd your-project
# 启动 Claude Code
claude
```

#### 优缺点

- ✅ 完整功能、prompt caching、最新模型
- ❌ 需海外网络 + 信用卡、成本高、风控严格

---

### 三、方案二：API 中转（国内主流，推荐）

通过合规中转服务商转发请求，**无需翻墙、支持支付宝 / 微信**。

#### 常用中转平台

- 灵芽 API：[https://api.lingyaai.cn/](https://api.lingyaai.cn/)
- API 易：[https://apiyi.com/](https://apiyi.com/)
- AiHubMix：[https://aihubmix.com/](https://aihubmix.com/)
- OpenRouter：[https://openrouter.ai/](https://openrouter.ai/)（需外币卡）

#### 配置示例（灵芽 API）

1. 注册 → 创建 Claude 专用 Token
2. 配置环境变量

**macOS/Linux**

bash

运行

```
export ANTHROPIC_BASE_URL="https://api.lingyaai.cn/v1"
export ANTHROPIC_AUTH_TOKEN="sk-你的中转密钥"
export ANTHROPIC_MODEL="claude-3-5-sonnet-20240620"
```

**Windows（PowerShell）**

powershell

```
[Environment]::SetEnvironmentVariable("ANTHROPIC_BASE_URL", "https://api.lingyaai.cn/v1", "User")
[Environment]::SetEnvironmentVariable("ANTHROPIC_AUTH_TOKEN", "sk-你的中转密钥", "User")
[Environment]::SetEnvironmentVariable("ANTHROPIC_MODEL", "claude-3-5-sonnet-20240620", "User")
```

#### 启动

bash

运行

```
claude
```

#### 优缺点

- ✅ 国内支付、无需翻墙、稳定
- ❌ 部分高级功能可能受限、需选择靠谱服务商

---

### 四、方案三：国产模型兼容（免翻墙，低成本）

将 Claude Code 指向**兼容 Anthropic 协议**的国产模型，完全国内网络可用。

#### 主流兼容平台

- 阿里云百炼（Coding Plan）：[https://coding.dashscope.aliyuncs.com/](https://coding.dashscope.aliyuncs.com/)
- 智谱 GLM-4.7：[https://open.bigmodel.cn/](https://open.bigmodel.cn/)
- DeepSeek：[https://platform.deepseek.com/](https://platform.deepseek.com/)
- 硅基流动（Kimi）：[https://siliconflow.cn/](https://siliconflow.cn/)

#### 配置示例（阿里云百炼）

bash

运行

```
export ANTHROPIC_BASE_URL="https://coding.dashscope.aliyuncs.com/apps/anthropic"
export ANTHROPIC_AUTH_TOKEN="sk-你的阿里云密钥"
export ANTHROPIC_MODEL="qwen3.5-plus"
```

#### 配置示例（智谱 GLM）

bash

运行

```
export ANTHROPIC_BASE_URL="https://open.bigmodel.cn/api/paas/v4/anthropic"
export ANTHROPIC_AUTH_TOKEN="你的智谱API密钥"
export ANTHROPIC_MODEL="glm-4-7"
```

#### 优缺点

- ✅ 完全国内、低成本、合规
- ❌ 模型能力与 Claude 有差距、长上下文较弱

---

### 五、方案对比（2026 最新）

表格

|方案|网络要求|支付|模型|稳定性|成本|推荐场景|
|---|---|---|---|---|---|---|
|官方直连|海外网络|外币卡|Claude 3.5 Opus/Sonnet|极高|高|企业 / 专业开发|
|API 中转|国内|支付宝 / 微信|Claude 3.5|高|中|个人 / 团队开发|
|国产兼容|国内|人民币|Qwen/GLM/DeepSeek|中|低|日常编码 / 学习|

---

### 六、常见问题与优化

#### 1. 安装失败

bash

运行

```
# 清理缓存后重试
npm cache clean --force
npm install -g @anthropic-ai/claude-code --force
```

#### 2. 连接超时

- 检查 `ANTHROPIC_BASE_URL` 是否正确
- 中转服务商选择低延迟节点
- 国产模型优先选阿里云 / 智谱

#### 3. 模型不支持

- 中转平台：选择标注 “Claude Code 兼容” 的模型
- 国产模型：使用官方兼容端点（如 `/anthropic`）

#### 4. 永久配置（推荐）

**macOS/Linux**

bash

运行

```
# 写入 ~/.zshrc
echo 'export ANTHROPIC_BASE_URL="https://api.lingyaai.cn/v1"' >> ~/.zshrc
echo 'export ANTHROPIC_AUTH_TOKEN="sk-你的密钥"' >> ~/.zshrc
echo 'export ANTHROPIC_MODEL="claude-3-5-sonnet-20240620"' >> ~/.zshrc
source ~/.zshrc
```

**Windows**

powershell

```
# 写入用户环境变量
[Environment]::SetEnvironmentVariable("ANTHROPIC_BASE_URL", "https://api.lingyaai.cn/v1", "User")
[Environment]::SetEnvironmentVariable("ANTHROPIC_AUTH_TOKEN", "sk-你的密钥", "User")
[Environment]::SetEnvironmentVariable("ANTHROPIC_MODEL", "claude-3-5-sonnet-20240620", "User")
# 重启终端生效
```

---

### 七、快速启动命令

bash

运行

```
# 进入项目
cd your-project
# 启动 Claude Code
claude
# 常用命令
claude help          # 帮助
claude chat          # 进入对话模式
claude code review   # 代码评审
claude refactor      # 代码重构
```

---

### 八、选择建议

- 个人开发者：优先 **API 中转**（灵芽 API/API 易），平衡体验与成本
- 企业 / 团队：**官方直连**（稳定跨境网络）或 **阿里云百炼**（合规）
- 学生 / 学习：**国产模型兼容**（免费 / 低成本额度）

需要我根据你的系统（macOS/Windows）和偏好方案（中转 / 国产），帮你生成一键可复制的**完整配置脚本**吗？