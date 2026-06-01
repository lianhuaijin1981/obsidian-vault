## 深度拆解：[modules/](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html) 实现与数据链路

### 1. 项目整体架构概览

- [api](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    
    - FastAPI 服务入口：[main.py](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    - 路由层：[api/routers/*.py](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    - iFind 真实数据服务：[ifind_service.py](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
- [short_win_ai_trader](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    
    - CLI：[short_win_ai_trader/cli/*](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    - 核心配置与日志：[short_win_ai_trader/core/*](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    - 数据访问层：[ifind_client.py](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    - 业务模块：[short_win_ai_trader/modules/m01_*](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html) 至 `m07_*`
- 数据源层
    
    - [ifind_service.py](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)：API 端真实 iFind 访问封装
    - [ifind_client.py](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)：包内模块真实 iFind 客户端
    - [data_manager.py](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)：统一数据管理器，封装 iFind 客户端

---

## 2. 各模块实现与功能定位

### M01 新闻采集与评分：[modules/m01_news_collector/](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)

- [collector.py](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    
    - 核心类：[NewsCollector](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    - 功能：异步采集多类别资讯、打分、生成避雷清单和盘前摘要
    - 数据源：当前实现以内部 mock 生成为主，[use_mock=True](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html) 默认
    - 真实数据链路：并未看到直接调用 iFind 的代码，设计上可扩展真实 API
- [scorer.py](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    
    - 核心类：[NewsScorer](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    - 功能：对新闻按“关联度/时效/利好强度/市场反馈”等维度评分
    - 特点：用 mock 回测结构和静态规则模拟回测计算
    - 数据链路：内部计算 + mock 回测；不依赖实时 iFind 数据
- [risk_detector.py](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    
    - 核心类：[RiskDetector](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    - 功能：从新闻中提取“绝对禁入 / 高度谨慎 / 轻度警示”
    - 数据链路：规则与黑名单匹配，仍是本地逻辑

> 结论：M01 当前是“业务模拟 + 规则引擎”，没有真实 iFind 调用。

---

### M02 市场复盘与情绪研判：[modules/m02_market_replay/](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)

- [replay.py](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    
    - 核心类：[MarketReplay](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    - 功能：市场复盘主流程
        - 市场快照
        - 涨停股与龙虎榜
        - 题材分析
        - 情绪研判
        - 次日预测
    - 真实数据：通过 [DataManager.ifind](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html) 访问 [iFindClient](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
        - [get_market_snapshot()](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
        - [get_limit_up_stocks()](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
        - [get_dragon_bonds()](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    - 但 [themes](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html) 题材数据仍由 [_generate_mock_themes()](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html) 生成，属于模拟
- [emotion_engine.py](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    
    - 核心类：[EmotionEngine](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    - 功能：计算情绪指标、诊断周期、构建情绪诊断
    - 数据源：接受 [MarketSnapshot](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)、[LimitUpStock](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)、[ThemeData](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html) 等结构
    - 实际接口：主要是计算引擎，不直接做外部数据拉取
- [theme_analyzer.py](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    
    - 核心类：[ThemeAnalyzer](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    - 功能：题材生命周期分析、题材阶段分类、热点题材演变
    - 数据源：接受传入 [themes](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html), [limit_ups](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html), [dragon_bonds](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    - 真实来源：目前复盘入口中 [themes](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html) 是 mock 生成

> 结论：M02 真实/模拟混合：

- 真：[snapshot/limit_up/dragon_bonds](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html) 通过 [iFindClient](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
- 假：[themes](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html) 题材分析输入为内部模拟
### M03 盘中锚定标的：[modules/m03_intraday_watch/](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)

- [anchor_selector.py](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    - 核心类：[AnchorSelector](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    - 功能：从当日涨停股 + 题材数据构建“锚定标的池”
    - 实现：
        - 候选构建
        - 四维评分：身位、辨识度、带动性、隔日溢价
        - 伪龙头剔除
        - 分类与入池
    - 数据输入：[LimitUpStock](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html), [ThemeData](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html), [historical_prices](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    - 数据链路：
        - 本模块本身不拉取 iFind
        - 依赖外部提供的涨停股列表与历史价格
        - 所以它是“计算层/策略层”，真实与模拟由调用端决定

> 结论：M03 是“计算逻辑模块”，直接数据来源由上层 router 或引擎提供

### M04 游资诊断：[modules/m04_yingyou_diagnosis/](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)

- [diagnosis.py](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    - 核心类：[EmotionPhaseDetector](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    - 功能：当前市场情绪阶段判定、资金方向、游资模式契合
    - 实现：
        - 直接调用 [api.services.ifind_service.ifind_service](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html) 获取市场指数
        - 若失败则降级到 [_mock_market_data()](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    - 真实数据链路：
        - [ifind_service.get_market_indices()](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html) -> iFind API
    - 模拟降级：
        - [_mock_market_data()](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html) 提供固定指标
- [fingerprints.py](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    - 提供游资模式指纹、registry
    - 业务逻辑本地运行

> 结论：M04 采用“真实 iFind 拉取 + 本地情绪诊断逻辑”，并有明确模拟回退

### M05 战法筛选：[modules/m05_tactic_screening/](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)

- [screener.py](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    
    - 核心类：[TacticScreener](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    - 功能：战法硬性条件 + 形态评分 + 环境适配 + 持续性
    - 关键点：
        - 依赖 [TacticRuleSet](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)、[stock_data](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html) 输入
        - 检查器大量依赖 [stock_data](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html) 中的标签字段
    - 数据链路：不直接拉取 iFind，只消费预构建的个股数据
- [environment_filter.py](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    
    - 核心类：[EnvironmentFilter](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    - 功能：情绪周期 + 战法适配性判断 + 仓位建议
    - 纯规则引擎，本地运行
- [tactics_library.py](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    
    - 定义全部战法规则、按周期/风险分组
    - 纯静态数据与规则集

> 结论：M05 是“战法规则引擎”，数据来源由 [tactics.py](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html) 提供

### M06 评分与交易决策：[modules/m06_scoring_decision/](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)

- [scorer.py](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    
    - 核心类：[ComprehensiveScorer](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    - 功能：6 维度综合评分
        - 资讯催化力、基本面安全垫、技术形态、筹码结构、情绪适配、资金流
    - 实现：纯计算，接收 [context](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html) 字典输入
    - 数据链路：没有直接外部 iFind 调用
- [risk_reward.py](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    
    - 核心类：[RiskRewardCalculator](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    - 功能：RR 计算、自动止盈止损、仓位建议
    - 纯策略计算
- [trade_planner.py](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    
    - 核心类：[TradePlanner](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    - 功能：生成完整交易计划 / 快速计划
    - 纯规则输出 + 风险逻辑

> 结论：M06 完全是“决策层/评分层”，依赖上游模块构建的语义 context

### M07 交易诊断：[modules/m07_trade_diagnosis/](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)

- [importer.py](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    
    - 核心类：[TradeImporter](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    - 功能：导入 Excel/CSV、标准化交割单
    - 数据链路：本地文件解析，无 iFind 调用
- [profiler.py](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    
    - 核心类：[TradeProfiler](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    - 功能：交易风格画像、胜率、盈亏比、最大回撤、模式偏好
    - 数据链路：纯历史交易记录计算

> 结论：M07 是“历史交易分析”，与真实市场数据分离

## 3. 真实数据 / 模拟数据入口点

### 真实 iFind 数据入口

- [ifind_service.py](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    
    - [get_stock_prices()](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    - [get_recent_prices()](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    - [get_market_indices()](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    - [get_financial_index()](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    - [get_announcements()](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    - [get_holder_info()](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    - [screen_stocks()](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
- [ifind_client.py](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    
    - [get_stock_price()](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    - [get_market_snapshot()](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    - [get_limit_up_stocks()](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    - [get_dragon_bonds()](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    - [get_theme_data()](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    - [get_financial_data()](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    - [screen_stocks()](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
- [data_manager.py](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    
    - [get_stock_prices()](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    - [get_market_overview()](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    - [get_stock_fundamentals()](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    - [batch_get_stock_info()](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)

### 明确的模拟数据入口 / Fallback

- [market.py](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    
    - 指数、市场概览：如果 [config.ifind_enabled=False](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html) 或 iFind 失败 -> [_generate_mock_indices()](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    - 涨停 / 板块：全模拟
- [news.py](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    
    - 新闻内容：[_generate_mock_news()](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html) 总替代
- [stock.py](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    
    - K 线、个股基础面、股东、公告：如果 [ifind_enabled=False](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html) 或请求失败 -> mock fallback
- [tactics.py](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    
    - 默认 [mock=True](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    - 真实时 [ifind_service.get_recent_prices()](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html) 仍有失败回退到 [_generate_mock_stock_data()](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
- [diagnosis.py](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    
    - 交易画像 / 自定义分析：若无文件输入则使用 [_generate_mock_trades()](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
- [commands.py](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    
    - CLI 主要展示 mock 示例数据
- `M01`、`M02`、`M04` 内部也含有“mock 降级”逻辑
## 4. 模块调用关系图

### 4.1 运行时主链路（API 侧）

- [main.py](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    
    - -> [market.py](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    - -> [stock.py](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    - -> [tactics.py](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    - -> [yingyou.py](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    - -> [diagnosis.py](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    - -> [scoring.py](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
- [api/routers/*](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    
    - 真实数据模式
        - -> [api.services.ifind_service.ifind_service](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
            - -> [_call_ifind()](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
            - -> runtime tool [get_data_source(data_source_name="ifind", ...)](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    - 模拟数据模式
        - -> `_generate_mock_*()`

### 4.2 业务模块链路（包内）

- [replay.py](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    
    - -> [short_win_ai_trader/core/data_manager.DataManager.ifind](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
        - -> [short_win_ai_trader/data_platform.ifind_client.iFindClient](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
            - -> [get_data_source(...)](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html) runtime tool
- [anchor_selector.py](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    
    - 由外部传入 [limit_up_stocks](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html), [themes](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html), [historical_prices](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
- [diagnosis.py](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    
    - -> [api.services.ifind_service.ifind_service.get_market_indices()](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
- [short_win_ai_trader/modules/m05_tactic_screening/*](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    
    - 由 [tactics.py](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html) 提供 [stock_data](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    - 仅做规则筛选与计算
- [short_win_ai_trader/modules/m06_scoring_decision/*](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    
    - 纯评分/决策，不直接拉取外部数据
- [short_win_ai_trader/modules/m07_trade_diagnosis/*](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    
    - 纯历史交易记录导入与分析

---

## 5. 关键结论

- **真实数据链路最明确：**
    
    - [ifind_service.py](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    - [ifind_client.py](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
    - 二者最终都依赖 runtime 的 [get_data_source(...)](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html) 工具层
- **大部分业务模块属于“计算/规则层”**
    
    - M03/M05/M06/M07 主要处理结构化输入
    - 这些模块本身不直接调用 iFind
- **主要模拟层为 API 返回层与 M01**
    
    - [api/routers/*.py](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html) 的 mock 生成非常显式
    - M01 新闻采集器当前以 mock 为主
- **混合模式存在**
    
    - M02 部分数据是真实的（涨停、龙虎榜、快照），题材数据仍模拟
    - M04 可真实拉取指数，但失败时回退 mock

如果你希望，我可以继续补一份“按路由拆解每个 endpoint 数据源来源”和“[tactics.py](vscode-file://vscode-app/d:/Users/Administrator/AppData/Local/Programs/Microsoft%20VS%20Code/560a9dba96/resources/app/out/vs/code/electron-browser/workbench/workbench.html) 到 `m05_*` 的精确调用链”图。

