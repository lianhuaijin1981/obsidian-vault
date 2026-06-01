**AlphaEvolve** 是 Google DeepMind 于 **2025 年 5 月** 发布的、基于 **大语言模型（Gemini）+ 进化计算** 的通用算法发现与代码优化智能体，其核心是让 AI 像生物进化一样，自主迭代、筛选、改进算法与代码。它直接继承自 DeepMind 此前的 **FunSearch**（2023），并延续了 AlphaGo、AlphaZero、AlphaFold、AlphaTensor 等 “Alpha 系列” 的技术脉络。

### 一、技术前身：从 FunSearch 到 AlphaEvolve（2023–2025）

- **2023：FunSearch（函数搜索）**
    
    - 首个将 **LLM + 进化式代码生成** 结合的系统，用于发现数学 / 算法构造。
    - 核心：给定初始代码 + 自动评估器（Evaluator），LLM 生成变种代码 → 评估 → 择优保留 → 迭代。
    - 局限：只能处理**小规模、函数级**代码，难以扩展到完整程序、芯片设计、系统级优化。
    
- **2024：内部研发与架构升级**
    
    - 扩展到**大规模代码库、多目标优化、工程化评估**。
    - 引入 **双模型协同**：Gemini Flash（快速生成大量候选）+ Gemini Pro（深度精修）。
    - 构建 **程序数据库 + 提示采样器 + 评估器池** 的完整进化闭环。
    

### 二、正式发布与里程碑（2025.5）

2025 年 5 月，DeepMind 在 **Nature** 与官方博客正式发布 **AlphaEvolve**。

#### 1. 核心架构（进化循环）

1. **输入**：问题定义、初始代码、评估指标、背景知识。
2. **提示采样**：从历史优秀程序中抽取上下文，生成高质量提示。
3. **LLM 代码生成**：批量生成代码变种。
4. **自动评估**：功能、性能、正确性打分。
5. **选择与进化**：高分程序存入数据库，进入下一轮迭代。

#### 2. 2025 核心突破（发布即破纪录）

- **矩阵乘法（最著名成果）**
    
    - 4×4 复数矩阵乘法：将 Strassen（1969）保持 **56 年** 的 **49 次标量乘法** 降至 **48 次**。
    - 同时优化 **14 种** 矩阵乘法规模，刷新 SOTA。
    
- **纯数学难题（50+ 测试）**
    
    - **75% 重发现人类最优解**、**20% 超越人类**。
    - **接吻数（Kissing Number）**：11 维空间下界从 **588 → 593**。
    - 改进 Erdős 最小重叠问题等组合数学构造。
    
- **工程与系统优化（Google 内部）**
    
    - **TPU 芯片设计**：自动重写 Verilog，移除冗余位，通过流片验证。
    - **数据中心调度**：发现新调度启发式，节省算力。
    - **LLM 训练加速**：优化矩阵乘法核与 Transformer 注意力，训练速度提升 **~1%**。
    - **训练基础设施**：关键模块提速 **23%**。
    

### 三、2025 下半年–2026：扩展与深化

- **数学规模化探索**
    
    - 与菲尔兹奖得主 **陶哲轩** 合作，一周内两破 18 年未破纪录。
    - 扩展到 **67 个** 数学难题，覆盖分析、几何、数论、组合。
    - 支持 **形式验证**（与 AlphaProof、DeepThink 协同）。
    
- **2026 方向：博弈论、多智能体、通用优化**
    
    - 推出 **AlphaEvolve 2026**：主攻 **博弈论算法** 自动发现（VAD-CFR、SHOR-PSRO）。
    - 从 “单算法优化” 走向 **算法体系、学习规则、智能体策略** 的进化。
    - 延伸到 **材料模拟、药物发现、气候建模** 等科学计算。
    

### 四、AlphaEvolve 与前代 Alpha 系统的关系

表格

|系统|领域|核心方法|定位|
|---|---|---|---|
|AlphaGo/Zero|围棋 / 博弈|强化学习 + 蒙特卡洛树|专用智能体|
|AlphaFold|蛋白质结构|深度学习 + 生物物理|专用科学 AI|
|AlphaTensor|矩阵乘法|强化学习 + 张量分解|专用算法 AI|
|**FunSearch**|数学函数|LLM + 小规模进化|原型系统|
|**AlphaEvolve**|**通用算法 / 代码 / 工程**|**LLM + 大规模进化计算**|**通用科学编码 Agent**|

### 五、意义与范式转变

- **从 “AI 解决问题” 到 “AI 发明解决问题的算法”**。
- **降低算法创新门槛**：非专家也能用自然语言驱动代码进化。
- **自我改进闭环**：AI 优化 AI 自身的训练与推理栈。

**一句话总结**：AlphaEvolve 是 **FunSearch 的规模化、工程化、通用化升级版**，标志着 **LLM × 进化计算** 正式进入 **自主算法发现** 的新纪元。

要不要我帮你整理一份 **AlphaEvolve 关键论文与技术报告清单**，方便你深入研读？

好

下面给你整理一份**AlphaEvolve 及其前身 FunSearch、AlphaTensor**最核心、最权威的论文 / 博客 / 技术资料清单，按阅读优先级排序，方便你直接检索和研读。

---

# 一、AlphaEvolve 核心文献（2025）

## 1. 主论文（Nature 2025）

- **标题**：Evolutionary discovery of algorithms with large language models
- **机构**：Google DeepMind
- **发表**：Nature, 2025
- 内容：完整架构、进化循环、矩阵乘法、组合数学、芯片设计等全部成果。
- 关键词：AlphaEvolve, LLM + evolutionary search, algorithm discovery

## 2. DeepMind 官方博客（最易读）

- 发布时间：2025-05-07
- 标题：AlphaEvolve: Using evolution and LLMs to discover new algorithms
- 作用：快速理解动机、亮点、突破点（矩阵乘法、接吻数、TPU 优化）。

## 3. 技术补充报告 / Appendix

- 包含：
    
    - 进化搜索超参数
    - 各数学问题详细构造
    - 代码生成与筛选流程
    - TPU / 工程优化细节
    

---

# 二、直接前身：FunSearch（2023）

AlphaEvolve 的思想源头，必读。

## 1. FunSearch 主论文（Nature 2023）

- **标题**：Automated discovery of new mathematics with large language models
- DeepMind, 2023
- 核心：LLM + 进化搜索首次在数学上超越人类专家。

## 2. FunSearch 博客

- 标题：FunSearch: Making new discoveries in mathematical sciences using LLMs

---

# 三、技术谱系：AlphaTensor（矩阵乘法前作）

AlphaEvolve 在矩阵乘法上直接对标并超越 AlphaTensor。

## 1. AlphaTensor 主论文（Nature 2022）

- **标题**：Discovering faster matrix multiplication algorithms with reinforcement learning
- 方法：RL + tensor decomposition
- 意义：首次 AI 突破 Strassen 系列记录。

---

# 四、同期相关系统（形成完整技术版图）

这些与 AlphaEvolve 联动，构成 DeepMind 科学 AI 体系：

1. **AlphaProof / AlphaGeometry**
    
    - 形式化数学、定理证明
    
2. **Gemini Advanced / Gemini Code**
    
    - 支撑 AlphaEvolve 的代码生成基座
    
3. **O1（OpenAI）**
    
    - 可对比 “推理型算法发现” 路线
    

---

# 五、可直接搜索的精准关键词串

你在 Google Scholar /arXiv/ Semantic Scholar 搜这些即可精准定位：

- `AlphaEvolve DeepMind Nature 2025`
- `AlphaEvolve evolutionary algorithm discovery LLM`
- `FunSearch automated mathematical discovery`
- `AlphaTensor matrix multiplication reinforcement learning`

---

# 六、我可以进一步帮你

你想要哪种格式，我可以直接整理好给你：

1. **BibTeX 引用格式**（写论文直接用）
2. **PDF 下载链接合集**（公开可获取的）
3. **每篇论文的核心要点一页总结**
4. **按 “进化算法 / LLM / 数学突破 / 工程优化” 分类精读路线图**

告诉我你想要哪种就行。