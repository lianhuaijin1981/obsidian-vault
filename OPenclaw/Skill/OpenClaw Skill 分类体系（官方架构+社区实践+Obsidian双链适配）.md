OpenClaw Skill 分类体系（官方架构+社区实践+Obsidian双链适配）

本文基于 OpenClaw 官方 Skill Registry 架构及社区3000+ Skill 实践，构建「功能维度+类型分级+术语关联」的三维分类体系，全程适配 Obsidian 双链笔记构建，支持模块化扩展、层级化拆解，与官方 MCP 协议、Skill 筛选逻辑完全兼容。

# 一、功能维度分类树状结构（官方标准，Obsidian双链友好）

核心逻辑：按 Skill 作用域划分一级分类，按具体能力拆解二级子模块，明确「作用域+触发条件+依赖+社区示例」，所有标注[[关键词]]可直接作为双链节点，示例优先选取社区高频使用、官方推荐的 Skill。

## 1. [[认知与推理|Cognition_Reasoning]]

**作用域**：LLM 核心能力增强与智能编排，衔接高层语义与底层执行，是 Agent 智能决策的核心支撑

**触发条件**：文本输入、推理请求、多模型路由决策、任务规划触发

**核心关联**：[[具身智能]]、[[大模型]]、[[Agent编排]]

### 1.1 [[模型集成|Model_Integration]]

**依赖**：API Keys (OpenAI/Claude/Kimi)、Token 配额、模型路由配置、跨模型适配中间件

**社区高频示例**：smart-router（官方推荐多模型路由）、openrouter-gateway（社区热门跨模型网关）、multi-llm-ensemble（多模型集成增强，支持权重分配）

**Obsidian双链建议**：关联[[API Keys管理]]、[[模型路由]]

### 1.2 [[推理增强|Reasoning_Enhancement]]

**依赖**：思维链（CoT）模板库、逻辑校验库、推理错误修正引擎

**社区高频示例**：rationality-framework（官方推理框架）、thinking-model-enhancer（社区推理优化工具）、recursive-self-improve（递归自优化推理，支持经验沉淀）

**Obsidian双链建议**：关联[[思维链]]、[[逻辑校验]]

### 1.3 [[记忆系统|Memory_Systems]]

**依赖**：向量数据库 (ChromaDB v0.4+/Qdrant v1.5+)、存储路径配置、记忆检索算法、数据持久化工具

**社区高频示例**：cognitive-memory（官方记忆模块）、chromadb-memory（社区主流向量记忆）、qdrant-advanced（支持复杂记忆检索，社区优化版）

**Obsidian双链建议**：关联[[向量数据库]]、[[记忆检索]]、[[数据持久化]]

### 1.4 [[Agent编排|Agent_Orchestration]]

**依赖**：多 Agent 通信协议 (A2A/MCP v2.0+)、任务队列、Agent 身份管理、调度算法

**社区高频示例**：agent-council（官方多Agent协作框架）、joko-orchestrator（社区轻量编排工具）、evolver-engine（动态Agent进化编排，社区热门）

**Obsidian双链建议**：关联[[MCP协议]]、[[A2A协议]]、[[任务调度]]

## 2. [[感知与交互|Perception_Interaction]]

**作用域**：外部世界感知、人机界面交互、物理环境数据采集，是框架与外部交互的核心入口

**触发条件**：用户指令、传感器数据、定时扫描、Webhook 回调、设备状态变更

**核心关联**：[[感知层]]、[[人机交互]]、[[传感器数据]]

### 2.1 [[网络搜索|Web_Search]]

**依赖**：搜索引擎 API (Brave v1.5+/Google/Serper)、网络代理配置、搜索结果解析工具

**社区高频示例**：brave-search（隐私优先，官方推荐）、serper-api（高效搜索，社区常用）、tavily-search（Agent专用搜索，支持结构化输出）

**Obsidian双链建议**：关联[[搜索引擎API]]、[[结构化解析]]

### 2.2 [[浏览器自动化|Browser_Automation]]

**依赖**：Playwright v1.40+/Puppeteer，浏览器实例（Chrome/Firefox），反检测策略（规避Cloudflare验证）

**社区高频示例**：agent-browser（官方浏览器自动化模块）、playwright-scraper（社区数据爬取工具）、kesslerio-stealth-browser（反检测优化版，社区热门）

**Obsidian双链建议**：关联[[Playwright]]、[[反检测策略]]、[[数据爬取]]

### 2.3 [[视觉感知|Vision_Perception]]

**依赖**：图像识别模型 (Gemini/Claude Vision)、沙箱环境（隔离风险）、图像预处理工具、3D点云解析库

**社区高频示例**：vision-sandbox（官方视觉沙箱）、ocr-processor（高精度OCR，社区优化）、image-classifier（图像分类，支持自定义标签）

**Obsidian双链建议**：关联[[视觉感知]]、[[OCR识别]]、[[沙箱环境]]

### 2.4 [[语音与音频|Voice_Audio]]

**依赖**：TTS/STT 服务（Whisper v2+/ElevenLabs）、音频设备驱动、音频格式转换工具

**社区高频示例**：text-to-speech（官方TTS模块）、whisper-transcription（高精度转写，社区常用）、audio-analyzer（音频情感分析，社区扩展）

**Obsidian双链建议**：关联[[TTS/STT]]、[[音频分析]]、[[格式转换]]

## 3. [[内容创作|Content_Creation]]

**作用域**：多媒体生成、营销素材制作、文档自动化处理，聚焦“输入需求→输出成果”的全流程

**触发条件**：内容请求、模板触发、批量生成任务、定时发布指令

**核心关联**：[[生成式AI]]、[[模板引擎]]、[[批量处理]]

### 3.1 [[图像视频生成|Image_Video_Gen]]

**依赖**：生成 API (HeyGen/ComfyUI v1.1+/Remotion)、渲染队列、素材库、格式导出工具

**社区高频示例**：avatar-video-messages（数字人视频，官方推荐）、comfyui-runner（本地渲染，社区热门）、remotion-best-practices（视频剪辑自动化，社区优化）

**Obsidian双链建议**：关联[[生成式API]]、[[视频渲染]]、[[数字人]]

### 3.2 [[文本创作|Text_Authoring]]

**依赖**：提示词模板库、风格配置文件、文本润色引擎、格式排版工具

**社区高频示例**：summarize-long-text（长文本摘要，官方工具）、article-writer（文章生成，社区常用）、marketing-copy-gen（营销文案，支持多平台适配）

**Obsidian双链建议**：关联[[提示词工程]]、[[文本润色]]、[[格式排版]]

### 3.3 [[营销自动化|Marketing_Auto]]

**依赖**：社媒 API (Twitter/X/LinkedIn)、内容日历、素材调度工具、数据统计接口

**社区高频示例**：social-posts-publisher（社媒发布，官方推荐）、meta-video-ad-deconstructor（广告拆解，社区工具）、refund-radar（退款预警，营销风控，社区热门）

**Obsidian双链建议**：关联[[社媒API]]、[[内容日历]]、[[营销风控]]

## 4. [[数据与知识管理|Data_Knowledge]]

**作用域**：结构化数据处理、知识库构建、数据分析洞察，实现数据从采集到应用的闭环

**触发条件**：文件上传、数据库变更、定时 ETL、查询请求、知识库更新

**核心关联**：[[知识库]]、[[数据分析]]、[[ETL流程]]

### 4.1 [[知识库管理|PKM_Systems]]

**依赖**：笔记软件 API (Obsidian/Notion/Logseq)、文件系统权限、知识库同步工具、标签管理引擎

**社区高频示例**：obsidian-sync（Obsidian同步，官方适配）、logseq-integration（Logseq联动，社区工具）、notion-manager（Notion批量管理，社区热门）

**Obsidian双链建议**：关联[[Obsidian同步]]、[[知识库同步]]、[[标签管理]]

### 4.2 [[数据分析|Data_Analytics]]

**依赖**：Python 运行时 (3.9+)、Pandas/Matplotlib/Seaborn、数据源连接（CSV/Excel/数据库）、可视化工具

**社区高频示例**：data-analyst（全流程分析，官方工具）、powerdrill-analysis（深度钻取，社区扩展）、excel-helper（Excel自动化，社区常用）

**Obsidian双链建议**：关联[[Python运行时]]、[[Pandas]]、[[数据可视化]]

### 4.3 [[数据库操作|Database_Ops]]

**依赖**：数据库驱动 (PostgreSQL 14+/MongoDB 6+/SQLite 3.40+)、查询权限、SQL模板、数据备份工具

**社区高频示例**：postgres-query（PostgreSQL操作，官方推荐）、mongodb-manager（MongoDB管理，社区工具）、sqlite-operations（轻量SQLite操作，社区常用）

**Obsidian双链建议**：关联[[数据库驱动]]、[[SQL模板]]、[[数据备份]]

## 5. [[系统与基础设施|System_Infrastructure]]

**作用域**：系统管理、DevOps、云资源编排、边缘计算，保障框架稳定运行与资源调度

**触发条件**：系统告警、CI/CD 钩子、定时维护窗口、资源阈值触发、部署指令

**核心关联**：[[DevOps]]、[[云资源]]、[[边缘计算]]、[[系统监控]]

### 5.1 [[系统管理|System_Admin]]

**依赖**：OS 权限 (sudo/root)、系统命令 (jq/cron/systemd)、包管理器 (apt/yum/pip)、日志分析工具

**社区高频示例**：user-management（用户管理，官方工具）、package-installer（包管理自动化，社区常用）、log-rotation（日志轮转，社区优化）

**Obsidian双链建议**：关联[[OS权限]]、[[包管理器]]、[[日志分析]]

### 5.2 [[容器与编排|Container_Orchestration]]

**依赖**：Docker/Podman、Kubernetes API (v1.26+)、镜像仓库（Docker Hub/Harbor）、容器监控工具

**社区高频示例**：docker-manager（Docker管理，官方推荐）、k8s-deployer（K8s部署，社区工具）、helm-operator（Helm编排，社区热门）

**Obsidian双链建议**：关联[[Docker]]、[[Kubernetes]]、[[Helm]]

### 5.3 [[云资源管理|Cloud_Management]]

**依赖**：云提供商凭证 (AWS/Azure/GCP)、IAM 权限、云资源模板（Terraform）、成本监控工具

**社区高频示例**：aws-resource-manager（AWS管理，官方适配）、azure-deployer（Azure部署，社区工具）、gcp-orchestrator（GCP资源调度，社区常用）

**Obsidian双链建议**：关联[[IAM权限]]、[[Terraform]]、[[云成本监控]]

### 5.4 [[监控可观测|Monitoring_Observability]]

**依赖**：Prometheus/Grafana、APM 探针、日志收集器（ELK/Loki）、告警引擎

**社区高频示例**：prometheus-monitor（Prometheus监控，官方推荐）、grafana-dashboard（可视化面板，社区优化）、sentry-issues（异常监控，社区热门）

**Obsidian双链建议**：关联[[Prometheus]]、[[Grafana]]、[[日志收集]]

## 6. [[业务与运营|Business_Operations]]

**作用域**：垂直行业应用、ERP/CRM 集成、财务工作流，实现业务流程自动化

**触发条件**：业务流程触发、审批流、发票接收、库存阈值、客户状态变更

**核心关联**：[[业务自动化]]、[[ERP/CRM集成]]、[[财务流程]]

### 6.1 [[办公自动化|Office_Automation]]

**依赖**：办公软件 API (Google Workspace/飞书/钉钉)、文档模板、审批流配置、日程同步工具

**社区高频示例**：gmail-integration（Gmail联动，官方工具）、feishu-attendance（飞书考勤，社区适配）、google-calendar-sync（日程同步，社区常用）

**Obsidian双链建议**：关联[[办公软件API]]、[[审批流]]、[[日程同步]]

### 6.2 [[财务与会计|Finance_Accounting]]

**依赖**：财务系统 API (QuickBooks/Xero)、OCR 引擎、合规校验规则（GDPR/SOC2）、财务报表模板

**社区高频示例**：accounting-workflows（会计流程，官方推荐）、expense-categorizer（费用分类，社区工具）、invoice-processor（发票处理，社区热门）

**Obsidian双链建议**：关联[[财务API]]、[[OCR引擎]]、[[合规校验]]

### 6.3 [[电商运营|E_Commerce]]

**依赖**：电商平台 API (Shopify/Amazon)、支付网关、物流接口、库存管理工具

**社区高频示例**：shopify-manager（Shopify管理，官方适配）、inventory-tracker（库存监控，社区工具）、order-processor（订单处理，社区常用）

**Obsidian双链建议**：关联[[电商API]]、[[支付网关]]、[[库存管理]]

### 6.4 [[客户管理|CRM_Sales]]

**依赖**：CRM 系统 (Salesforce/HubSpot)、客户数据权限、客户画像工具、沟通模板库

**社区高频示例**：salesforce-sync（Salesforce同步，官方推荐）、lead-scorer（线索评分，社区工具）、client-communication-engine（客户沟通，社区热门）

**Obsidian双链建议**：关联[[CRM系统]]、[[客户画像]]、[[沟通模板]]

## 7. [[社交与协作|Social_Collaboration]]

**作用域**：Agent 社交网络、团队协作、通讯集成，实现多主体协同交互

**触发条件**：消息接收、@提及、频道事件、协作请求、社交行为触发

**核心关联**：[[Agent社交]]、[[团队协作]]、[[通讯集成]]

### 7.1 [[即时通讯集成|IM_Integration]]

**依赖**：Bot Token (Telegram/Discord/Slack)、Webhook 端点、消息解析工具、权限管理

**社区高频示例**：telegram-bot（Telegram机器人，官方工具）、discord-manager（Discord管理，社区常用）、slack-integration（Slack联动，社区热门）

**Obsidian双链建议**：关联[[Bot Token]]、[[Webhook]]、[[消息解析]]

### 7.2 [[Agent社交网络|Agent_Social]]

**依赖**：Moltbook 协议、Agent 身份凭证、社交图谱、消息加密工具

**社区高频示例**：moltbook-postcraft（Moltbook内容发布，官方推荐）、slashbot-interaction（Agent交互，社区工具）、agent-to-agent-protocol（Agent间通信，社区优化）

**Obsidian双链建议**：关联[[Moltbook协议]]、[[社交图谱]]、[[Agent通信]]

### 7.3 [[邮件与通讯|Email_Communication]]

**依赖**：IMAP/SMTP 凭证、邮件服务器配置、邮件分类规则、附件处理工具

**社区高频示例**：secure-gmail（Gmail安全管理，官方工具）、shellmail-api（邮件API，社区工具）、email-classifier（邮件分类，社区常用）

**Obsidian双链建议**：关联[[IMAP/SMTP]]、[[邮件分类]]、[[附件处理]]

## 8. [[安全与治理|Security_Governance]]

**作用域**：安全防护、合规审计、隐私保护、Skill 供应链管理，保障框架与 Skill 安全可控

**触发条件**：安全扫描定时任务、安装请求拦截、异常行为检测、合规审计触发

**核心关联**：[[安全扫描]]、[[合规审计]]、[[隐私保护]]、[[Skill供应链]]

### 8.1 [[安全扫描|Security_Scanning]]

**依赖**：漏洞数据库 (VirusTotal/CVE)、扫描引擎、沙箱环境、漏洞修复建议引擎

**社区高频示例**：flaw0-scanner（官方漏洞扫描工具）、openguardrails（安全护栏，社区推荐）、secure-install（安全安装校验，社区热门）

**Obsidian双链建议**：关联[[漏洞数据库]]、[[扫描引擎]]、[[沙箱环境]]

### 8.2 [[访问控制|Access_Control]]

**依赖**：身份提供者 (IdP)、权限管理系统 (RBAC/ABAC)、凭证轮换工具、访问日志

**社区高频示例**：skill-vetter（Skill权限校验，官方工具）、permission-manager（权限管理，社区工具）、credential-rotation（凭证轮换，社区常用）

**Obsidian双链建议**：关联[[RBAC/ABAC]]、[[凭证轮换]]、[[访问日志]]

### 8.3 [[合规审计|Compliance_Audit]]

**依赖**：审计日志存储、合规规则引擎 (GDPR/SOC2)、证据收集工具、审计报告生成器

**社区高频示例**：compliance-scanner（合规扫描，官方推荐）、audit-trail-logger（审计日志，社区工具）、gdpr-data-manager（GDPR数据管理，社区热门）

**Obsidian双链建议**：关联[[GDPR/SOC2]]、[[审计日志]]、[[证据收集]]

# 二、Skill 类型分级体系（官方分级，社区实践补充）

核心逻辑：按 Skill 复杂度、依赖关系、功能完整性分级，明确各级特征、适用场景，补充社区成熟度与 Obsidian 双链关联建议，表格规范适配 Obsidian 表格渲染。

## [[Skill_Type/Base]] 基础 Skill（原子级）

**定义**：原子级能力，单一职责，无状态或轻状态，直接调用外部 API 或执行简单本地操作，是所有复杂 Skill 的基础组件。

**核心特征**： 1. 作用域明确且狭窄（如：只实现网络搜索、只处理JSON数据）； 2. 触发条件：直接指令匹配，无复杂意图识别； 3. 依赖资源：单一 API Key 或本地命令，无多模块依赖； 4. 社区特征：成熟度高、稳定性强，更新频率低。

**核心关键词**：[[Atomic]]、[[Stateless]]、[[API_Wrapper]]、[[Local_Command]]

**Obsidian双链建议**：关联对应功能分类标签（如[[Web_Search]]）、技术机制标签（如[[Dependency/API]]）

|Skill 名称|核心关键词|作用域|触发条件|依赖资源|社区成熟度|
|---|---|---|---|---|---|
|brave-search|[[Search]], [[Web]], [[API_Wrapper]]|互联网信息检索|用户查询请求（如“搜索XX信息”）|Brave API Key、网络连接|⭐⭐⭐⭐⭐（官方推荐，社区高频）|
|weather-api|[[Weather]], [[Location]], [[API_Wrapper]]|本地天气数据查询|时间/地点查询（如“查询北京今天天气”）|气象服务 API、地理位置数据|⭐⭐⭐⭐（社区常用，稳定）|
|jq-processor|[[JSON]], [[CLI]], [[Local_Command]]|本地JSON数据解析与格式化|管道输入（如“解析XX.json文件”）|jq 二进制文件、本地文件权限|⭐⭐⭐⭐⭐（官方内置，无需额外配置）|
|whisper-transcription|[[STT]], [[Audio]], [[Local_Command]]|音频转文字|音频文件上传、转写指令|Whisper v2+、本地音频设备|⭐⭐⭐⭐（社区优化，支持多语言）|

## [[Skill_Type/Advanced]] 高级 Skill（复杂逻辑）

**定义**：复杂逻辑封装，多步推理，具备错误处理和状态管理，通常整合多个基础能力，实现单一复杂任务。

**核心特征**： 1. 作用域跨越多个子系统（如：浏览器自动化+数据解析）； 2. 触发条件：复杂意图识别或定时任务，支持多条件触发； 3. 依赖资源：多 API 组合、数据库、文件系统权限，存在模块间依赖； 4. 社区特征：功能完善、扩展性强，更新频率中等，需适配基础 Skill 版本。

**核心关键词**：[[Orchestration]]、[[Stateful]]、[[Multi_Step]]、[[Error_Handling]]

**Obsidian双链建议**：关联对应基础 Skill 标签、技术机制标签（如[[Trigger/Auto]]）、安全等级标签

|Skill 名称|核心关键词|作用域|触发条件|依赖资源|社区成熟度|
|---|---|---|---|---|---|
|agent-browser|[[Browser]], [[Automation]], [[Scraping]], [[Multi_Step]]|网页交互与数据提取全流程|URL 指令或定时抓取（如“抓取XX网页数据”）|Playwright、浏览器实例、反检测策略|⭐⭐⭐⭐⭐（官方核心模块，社区高频优化）|
|data-analyst|[[Analysis]], [[Visualization]], [[CSV]], [[Orchestration]]|数据分析全流程（导入-处理-可视化-导出）|文件上传或查询请求（如“分析XX.csv数据”）|Python 运行时, Pandas/Matplotlib, 数据源连接|⭐⭐⭐⭐（社区热门，支持自定义脚本）|
|self-improving-agent|[[Memory]], [[Learning]], [[Error_Recovery]], [[Stateful]]|Agent 经验沉淀与自主优化|任务失败事件、定时优化指令|向量数据库, 日志系统, 推理增强模块|⭐⭐⭐（社区实验性模块，持续迭代）|

## [[Skill_Type/Composite]] 组合 Skill（工作流级）

**定义**：通过编排多个基础/高级 Skill 实现端到端自动化工作流，具备条件分支、循环、异常回滚，覆盖完整业务场景。

**核心特征**： 1. 作用域：完整业务流程（如：从零部署到监控的全链路、会计文档处理全流程）； 2. 触发条件：复合事件（如：Git push + 测试失败）或人工审批，支持多事件联动； 3. 依赖资源：多 Skill 依赖 + 工作流引擎 + 状态存储，依赖关系复杂； 4. 社区特征：场景化强、可复用性高，更新频率低，需适配基础/高级 Skill 版本。

**核心关键词**：[[Workflow]], [[Pipeline]], [[Auto_Remediation]], [[Composite_Orchestration]]

**Obsidian双链建议**：关联组成 Skill 标签、工作流相关标签（如[[CI_CD]]）、安全等级标签

|Skill 名称|核心关键词|组成 Skill|作用域|触发条件|社区成熟度|
|---|---|---|---|---|---|
|auto-healing-system|[[Monitoring]], [[Restart]], [[Alert]], [[Auto_Remediation]]|prometheus-monitor + service-restarter + alert-manager|服务可用性保障（异常检测-告警-恢复）|服务宕机告警、资源阈值触发|⭐⭐⭐⭐（官方推荐，社区广泛应用）|
|zero-downtime-deploy|[[CI_CD]], [[Blue_Green]], [[Health_Check]], [[Pipeline]]|build-skill + deploy-skill + health-check + traffic-switch|应用零停机发布全流程|CI/CD Webhook（如Git push触发）|⭐⭐⭐⭐（社区热门，适配K8s部署）|
|accounting-workflows|[[OCR]], [[Validation]], [[Compliance]], [[Workflow]]|greek-document-ocr + validation-engine + compliance-aade|希腊会计准则下的会计文档处理全流程|文件放入 incoming 目录、定时扫描|⭐⭐⭐（垂直领域专用，社区定制版）|

## [[Skill_Type/Custom]] 自定义 Skill（领域定制级）

**定义**：针对特定领域或私有系统定制的 Skill，通常基于 Markdown 规范编写，包含领域特定逻辑，适配私有环境。

**核心特征**： 1. 作用域：特定垂直领域（如：希腊会计、特定内部系统、卫星过境预测）； 2. 触发条件：领域特定事件（如：特定格式的邮件到达、私有系统状态变更）； 3. 依赖资源：私有 API 或文件系统路径、领域特定工具/规则； 4. 社区特征：定制化强、复用性低，由社区用户或企业自行开发维护。

**核心关键词**：[[Domain_Specific]], [[Markdown_Defined]], [[Private]], [[Custom_Rule]]

**Obsidian双链建议**：关联领域特定标签（如[[希腊会计]]）、私有系统标签、安全等级标签（如[[Security/High_Risk]]）

|Skill 名称|核心关键词|作用域|触发条件|依赖资源|社区成熟度|
|---|---|---|---|---|---|
|greek-accounting|[[Greek]], [[Tax]], [[AFM]], [[Domain_Specific]]|希腊会计准则下的财务处理、税务申报|本地文件系统变更、特定格式发票接收|本地目录结构, jq, 希腊税务规则库|⭐⭐（垂直领域定制，社区小众）|
|satellite-copilot|[[Satellite]], [[Transit]], [[Ham_Radio]], [[Custom_Rule]]|卫星过境预测、火腿电台联动控制|时间/位置查询、卫星轨道更新事件|天文计算库、卫星轨道数据、电台控制接口|⭐（小众领域，个人开发维护）|
|client-communication|[[CRM]], [[Email]], [[GDPR]], [[Private]]|企业私有客户沟通自动化（适配内部CRM）|客户状态变更、定时沟通指令|邮件模板库, 客户数据库（私有）, GDPR规则|⭐⭐⭐（企业定制，社区共享版）|

# 三、Obsidian 双链术语清单（规范统一，支持MOC映射）

核心逻辑：按「分类标签+类型标签+技术机制标签+安全等级标签」分类，所有标签可直接作为 Obsidian 双链节点，支持 MOC 笔记构建、快速筛选与关联。

## 1. 分类标签（用于 MOC 映射，对应功能维度分类）

```plain
[[OpenClaw_Skills]]
├── [[Cognition_Reasoning]]
│   ├── [[Model_Integration]]
│   ├── [[Reasoning_Enhancement]]
│   ├── [[Memory_Systems]]
│   └── [[Agent_Orchestration]]
├── [[Perception_Interaction]]
│   ├── [[Web_Search]]
│   ├── [[Browser_Automation]]
│   ├── [[Vision_Perception]]
│   └── [[Voice_Audio]]
├── [[Content_Creation]]
│   ├── [[Image_Video_Gen]]
│   ├── [[Text_Authoring]]
│   └── [[Marketing_Auto]]
├── [[Data_Knowledge]]
│   ├── [[PKM_Systems]]
│   ├── [[Data_Analytics]]
│   └── [[Database_Ops]]
├── [[System_Infrastructure]]
│   ├── [[System_Admin]]
│   ├── [[Container_Orchestration]]
│   ├── [[Cloud_Management]]
│   └── [[Monitoring_Observability]]
├── [[Business_Operations]]
│   ├── [[Office_Automation]]
│   ├── [[Finance_Accounting]]
│   ├── [[E_Commerce]]
│   └── [[CRM_Sales]]
├── [[Social_Collaboration]]
│   ├── [[IM_Integration]]
│   ├── [[Agent_Social]]
│   └── [[Email_Communication]]
└── [[Security_Governance]]
    ├── [[Security_Scanning]]
    ├── [[Access_Control]]
    └── [[Compliance_Audit]]
```

**MOC构建建议**：创建「OpenClaw_Skills - MOC」笔记，将上述分类标签作为子节点，每个分类标签对应独立笔记，记录该分类下的 Skill 详情与关联节点。

## 2. Skill 类型标签（用于筛选，对应类型分级）

- [[Skill_Type/Base]] - 原子能力（基础组件，无复杂逻辑）
    
- [[Skill_Type/Advanced]] - 复杂编排（多步逻辑，状态管理）
    
- [[Skill_Type/Composite]] - 工作流组合（端到端流程，多Skill编排）
    
- [[Skill_Type/Custom]] - 领域定制（私有/垂直领域，自定义规则）
    

## 3. 技术机制标签（用于技术关联，补充依赖与触发逻辑）

- 触发相关：[[Trigger/Manual]] - 手动触发、[[Trigger/Auto]] - 自动触发（定时/事件）、[[Trigger/Webhook]] - 外部回调触发、[[Trigger/File_Upload]] - 文件上传触发
    
- 依赖相关：[[Dependency/API]] - 外部 API 依赖、[[Dependency/Local]] - 本地资源依赖、[[Dependency/MCP]] - MCP 协议通信、[[Dependency/VectorDB]] - 向量数据库依赖、[[Dependency/Python]] - Python 运行时依赖
    
- 作用域相关：[[Scope/Public]] - 公网作用域、[[Scope/Private]] - 私有环境作用域、[[Scope/Agentic]] - Agent 间协作作用域、[[Scope/Domain]] - 垂直领域作用域
    

## 4. 安全等级标签（用于风险管控，对应安全治理要求）

- [[Security/High_Risk]] - 金融/加密/系统级操作（需严格审计、双因素验证）
    
- [[Security/Medium_Risk]] - 数据读写/外部通信（需权限控制、定期审计）
    
- [[Security/Low_Risk]] - 只读/本地计算（基础沙箱，无需复杂管控）
    

# 四、使用建议（官方指引+社区实践，适配Obsidian实操）

## 1. Skill 选型原则（官方推荐，降低复杂度）

- 原型构建：优先选择 [[Skill_Type/Base]] 基础 Skill 组合，快速验证需求，避免过早使用 [[Skill_Type/Advanced]] 增加开发与维护成本；
    
- 流程固化：当原型验证通过后，通过 [[Skill_Type/Composite]] 组合 Skill 固化成熟工作流，提升复用性；
    
- 定制开发：针对垂直领域需求，基于 Markdown 规范开发 [[Skill_Type/Custom]] 自定义 Skill，优先复用现有基础/高级 Skill 组件；
    
- 版本适配：选择 Skill 时，需确认其依赖的基础组件版本（如向量数据库、Python 版本），避免版本冲突。
    

## 2. Obsidian 关联策略（实操指引，提升双链效率）

- Frontmatter 配置：在每个 Skill 文档的 Frontmatter 中添加标签，示例： `---` `title: brave-search` `category: [[Web_Search]]` `skill-type: [[Skill_Type/Base]]` `security: [[Security/Low_Risk]]` `trigger: [[Trigger/Manual]]` `dependency: [[Dependency/API]]` `---`
    
- 标签筛选：使用 Obsidian 标签面板，通过 [[Skill_Type/Base]]、[[Security/High_Risk]] 等标签快速筛选所需 Skill；
    
- 链路关联：在 Skill 文档中，将依赖的其他 Skill、技术组件、协议等通过双链关联（如 brave-search 关联 [[Brave API Key]]、[[Web_Search]]）；
    
- MOC 维护：定期更新「OpenClaw_Skills - MOC」笔记，补充新的 Skill 节点与关联关系，形成完整的 Skill 知识图谱。
    

## 3. 组合 Skill 设计模式（社区实践总结）

- **串行编排模式**：按任务流程顺序调用基础/高级 Skill，前一个 Skill 执行完成后触发下一个，适用于步骤固定、依赖前置结果的场景。示例：「文件上传→OCR识别→数据解析→报表生成」，对应组合 Skill 可关联[[Workflow/Serial]]标签，推荐搭配[[Trigger/File_Upload]]触发条件，确保流程闭环。
    
- **并行编排模式**：同时调用多个无依赖关系的 Skill，提升执行效率，适用于多任务并行处理场景。示例：「多平台社媒同步发布」，同时调用 Twitter、LinkedIn、X 三个基础 Skill，可关联[[Workflow/Parallel]]标签，依赖[[Task_Queue]]进行任务调度，避免资源冲突。
    
- **条件分支编排模式**：根据前置 Skill 的执行结果，触发不同的后续 Skill 分支，适用于需要动态决策的场景。示例：「数据分析→异常则触发告警，正常则生成报告」，可关联[[Workflow/Conditional]]、[[Error_Handling]]标签，依赖逻辑判断模块实现分支切换，适配复杂业务场景。
    
- **异常回滚编排模式**：为关键步骤设置回滚机制，当某一步 Skill 执行失败时，触发回滚操作，恢复到上一状态，适用于高可用性要求的场景。示例：「应用部署→部署失败则回滚版本→发送告警」，关联[[Auto_Remediation]]、[[Security/Medium_Risk]]标签，依赖日志系统记录执行状态，确保故障可追溯、可恢复。
    
- **循环编排模式**：对指定 Skill 进行循环调用，直到满足终止条件，适用于批量处理、重复任务场景。示例：「批量处理文件夹内所有文档→逐一生成解析报告」，关联[[Workflow/Loop]]标签，依赖计数器或文件监听机制控制循环，搭配[[Batch_Processing]]标签便于双链关联。
    

## 4. 安全与合规注意事项（官方强调，社区实操补充）

- 权限管控：高风险组合 Skill（如涉及财务、系统操作）需关联[[Security/High_Risk]]标签，启用双因素验证，限制执行权限，定期审计访问日志，避免越权操作。
    
- 依赖校验：组合 Skill 需明确所有依赖的基础/高级 Skill 版本，在文档中通过双链关联对应 Skill 版本标签（如[[brave-search/v1.2]]），避免版本不兼容导致流程失败。
    
- 隐私保护：涉及用户数据、私有信息的组合 Skill，需适配 GDPR/SOC2 合规要求，关联[[Compliance/GDPR]]标签，添加数据加密、脱敏处理步骤，禁止未经授权的数据传输。
    
- 供应链安全：组合 Skill 所依赖的所有组件需经过安全扫描，关联[[Security_Scanning]]标签，优先选用官方推荐或社区成熟度高的 Skill，避免使用未审计的第三方组件。
    

## 5. 社区贡献与维护建议（适配Obsidian知识沉淀）

- Skill 文档规范：贡献自定义组合 Skill 时，需按「定义→核心特征→依赖组件→触发条件→Obsidian双链标签」的结构编写，统一 Frontmatter 配置，确保格式一致。
    
- 双链关联维护：新增 Skill 后，需在对应功能分类 MOC 笔记中添加节点，关联相关标签，定期检查双链有效性，删除失效关联，确保知识图谱连贯。
    
- 版本迭代记录：通过 Obsidian 笔记的版本历史功能，记录 Skill 迭代过程，标注版本变更内容、依赖调整，关联[[Version/Update]]标签，便于社区用户追溯更新记录。
    
- 问题反馈机制：在 Skill 文档中添加[[Feedback/Issue]]标签，关联社区反馈渠道，及时收集使用过程中的问题，持续优化组合 Skill 的稳定性与适配性。