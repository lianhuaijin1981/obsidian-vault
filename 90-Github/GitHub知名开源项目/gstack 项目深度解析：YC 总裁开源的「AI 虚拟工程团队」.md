# 🚀 gstack 项目深度解析：YC 总裁开源的「AI 虚拟工程团队」

---

## 一、项目核心定位与背景

### 1. 项目本质

**gstack** 是 Y Combinator（YC）总裁兼 CEO **Garry Tan** 开源的一套 **AI 软件工程工厂**，核心是把 Claude Code（或 OpenClaw）从「单兵 AI 工具」升级为**完整的虚拟工程团队**，用一套标准化的 slash 命令（`/cso`、`/autoplan`、`/ship` 等），模拟 CEO、技术经理、QA、架构师等 15+ 专业角色，实现从需求 brainstorm → 架构设计 → 代码开发 → 安全审计 → 测试 → 部署上线的全流程自动化。

### 2. 核心背景

- Garry Tan 是硅谷顶级投资人，投资过 Coinbase、Instacart、Rippling 等百亿美金公司，同时也是 OpenClaw（24 万 + Star 的开源 AI Agent 框架）核心贡献者。
- 他公开披露：用这套 gstack 工具，**2 个月交付了 60 万行生产级代码（35% 为测试用例），峰值日产出 1-2 万行代码**，相当于一个 10 人团队的效率。
- 项目开源后迅速爆火，GitHub 星标超 1.6 万，是 2026 年 AI 编程领域的现象级工具。

---

## 二、核心设计理念：角色化分工 + 全流程闭环

gstack 解决了 Claude Code/OpenClaw 的核心痛点：**单 AI 会话上下文膨胀、角色模糊、流程不规范、幻觉多**。它的核心设计是「**给 AI 注入专业角色认知**」，让不同阶段的 AI 承担不同职责，形成完整的研发流水线：

表格

|核心角色|对应 slash 命令|核心职责|
|---|---|---|
|**CEO / 产品负责人**|`/office-hours`、`/plan-ceo-review`|需求拆解、产品定位、战略规划，输出完整设计文档|
|**技术经理 / 架构师**|`/autoplan`、`/plan-eng-review`|架构设计、任务拆解、技术方案评审，避免无效开发|
|**安全审计员**|`/cso`|代码安全审计、漏洞扫描、合规检查|
|**QA / 测试工程师**|`/qa`|自动化测试用例生成、浏览器端真实场景测试|
|**代码审查员**|`/review`|PR 评审、代码质量优化、性能调优|
|**发布工程师**|`/ship`|代码合并、CI/CD 流程自动化、上线前最终校验|
|**复盘分析师**|`/retro`|研发数据统计、效率复盘、流程优化|

### 2. 核心工作流（以你截图中的流程为例）

1. **需求阶段**：用 `/office-hours` 做产品头脑风暴，输出完整设计文档（对应截图中「帮我规划 v2 API 的重新设计」）
2. **规划阶段**：用 `/autoplan` 拆解任务，生成可执行的开发计划
3. **开发阶段**：用 `/implement` 编写代码，`/cso` 做安全审计
4. **发布阶段**：用 `/ship` 完成代码合并、测试、上线
5. **复盘阶段**：用 `/retro` 统计研发数据，优化流程

---

## 三、与 OpenClaw 的关系：原生技能扩展

你截图中提到的「原生 OpenClaw 技能（通过 ClawHub）」，是 gstack 对 OpenClaw 的深度适配：

- **OpenClaw** 是开源的 AI Agent 网关（相当于 AI 操作系统），gstack 是基于 OpenClaw/Claude Code 的「工程团队插件集」
- **ClawHub** 是 OpenClaw 的插件市场，gstack 提供了一套原生 OpenClaw 技能包，无需 Claude Code 会话即可直接使用：
    
    - `gstack-openclaw-office-hours`：6 个强制性问题做产品质询，避免需求跑偏
    - `gstack-openclaw-ceo-review`：4 种范围模式的战略挑战，优化产品定位
    - `gstack-openclaw-investigate`：根因测试方法，快速定位 bug
    

---

## 四、安装与使用（对应截图中的步骤）

### 1. 基础安装（Claude Code 环境）

bash

运行

```
# 克隆仓库到 Claude Code 技能目录
git clone --single-branch --depth 1 https://github.com/garrytan/gstack.git ~/.claude/skills/gstack && cd ~/.claude/skills/gstack && ./setup
```

### 2. 配置使用

- 在 `AGENTS.md` 中添加编码任务，让 Claude Code 自动调用 gstack 技能
- 日常使用直接用 slash 命令，例如：
    
    - 安全审计：`加载gstack。运行 /cso`
    - 需求规划：`加载gstack。运行 /office-hours，然后运行 /autoplan`
    - 功能开发：`加载gstack。运行 /autoplan → /implement → /ship`
    

### 3. OpenClaw 环境安装（ClawHub）

bash

运行

```
# 直接通过 ClawHub 安装 OpenClaw 原生技能
clawhub install gstack-openclaw-office-hours gstack-openclaw-ceo-review
```

---

## 五、核心价值与行业意义

### 1. 对开发者的价值

- **单人团队化**：一个人就能完成 10 人团队的研发流程，覆盖产品、开发、测试、运维全角色
- **流程标准化**：用固定的 slash 命令规范研发流程，避免 AI 幻觉、需求跑偏、无效开发
- **效率十倍提升**：Garry Tan 实测效率提升 10 倍，大幅缩短项目交付周期
- **开源免费**：完全开源，可本地部署，无 API 成本（仅需 Claude/OpenAI 等模型调用）

### 2. 行业意义

- 重新定义了 AI 编程的范式：从「AI 写代码」升级为「AI 管理完整研发流程」
- 验证了「AI 虚拟团队」的可行性，为中小团队 / 个人开发者提供了顶级研发流程
- 推动了 AI Agent 在软件工程领域的落地，成为 2026 年 AI 编程的标杆项目

---

## 六、关键特性与优势

表格

|特性|说明|
|---|---|
|**角色化 AI**|15+ 专业工程角色，每个角色有独立的认知模式和工作流|
|**全流程闭环**|从需求到上线，覆盖研发全生命周期，无断点|
|**多环境适配**|原生支持 Claude Code、OpenClaw、Cursor 等主流 AI 编程工具|
|**可扩展架构**|支持自定义技能，可接入企业内部研发流程|
|**数据驱动**|`/retro` 自动统计研发数据，量化效率提升|
|**安全合规**|内置 `/cso` 安全审计，避免代码漏洞和合规风险|

---

## 七、适用场景与使用建议

### 1. 适用人群

- 个人开发者 / 独立创业者：用 AI 虚拟团队完成全流程开发
- 中小创业团队：标准化研发流程，提升团队效率
- 企业研发团队：作为 AI 辅助工具，规范研发流程，减少重复劳动

### 2. 使用建议

- **新手入门**：先从 Claude Code 环境入手，熟悉 `/office-hours`、`/autoplan`、`/ship` 核心命令
- **进阶使用**：接入 OpenClaw，用 ClawHub 安装原生技能，实现多 Agent 并行协作
- **企业落地**：基于 gstack 二次开发，适配企业内部 CI/CD、代码审查等流程

---

## 八、补充说明

- **项目现状**：持续快速迭代，已支持 OpenClaw、Cursor 等工具，功能不断完善
- **开源协议**：MIT 许可证，可免费商用、修改、分发
- **学习资源**：官方文档 `docs/OPENCLAW.md` 提供了 OpenClaw 适配指南，`docs/skills.md` 有完整技能说明

---

如果你需要，我可以帮你整理一份 **gstack 从零到一的部署步骤 + 常用命令速查表**，或者拆解某个具体技能（比如 `/office-hours` 的产品质询逻辑）的详细原理。