# 微软 APE / APO / PromptWizard 选型与快速上手清单

## 一、核心项目一句话定位

1. **APE（Automatic Prompt Engineer）**
    
    初代自动提示工程框架，通过「生成 - 评估 - 选择」束搜索迭代，实现黑盒提示词自动优化，通用、易复现。
2. **APO（Automatic Prompt Optimization）**
    
    微软梯度式提示优化，用自然语言模拟梯度下降，通过 “批评 - 修正” 快速收敛，适合有标注数据场景。
3. **PromptWizard**
    
    微软新一代任务感知提示优化器，反馈驱动、低 API 消耗，在多任务上综合性能最优，兼顾效果与成本。

---

## 二、三框架核心对比表

表格

|维度|APE|APO|PromptWizard|
|---|---|---|---|
|优化逻辑|束搜索 + 候选提示筛选|自然语言梯度 + 批评修正|反馈批评 + 提示合成|
|数据依赖|小样本 / 无标注即可|需要少量标注数据|小样本最优|
|收敛速度|中等|快|较快|
|成本|较高（多次生成候选）|中|低（少轮迭代）|
|通用性|极高|中|高（45 + 任务验证）|
|推荐场景|通用 baseline、研究复现|需快速上线、有标注数据|业务落地、成本敏感|

---

## 三、最简部署与执行步骤

### 1. APE 快速运行

bash

运行

```
git clone https://github.com/keirp/automatic_prompt_engineer.git
cd automatic_prompt_engineer
pip install -r requirements.txt
```

python

运行

```
from automatic_prompt_engineer import generate, evaluate

# 定义任务样例
data = {
    "inputs": ["I hate waiting", "Best day ever"],
    "outputs": ["negative", "positive"]
}
# 生成+评估
prompts = generate(data, n_prompts=10)
scores = evaluate(prompts, data)
best_prompt = prompts[scores.index(max(scores))]
```

### 2. APO 极简调用

python

运行

```
# 伪代码（微软官方接口风格）
from apo import PromptOptimizer

po = PromptOptimizer(model="gpt-3.5-turbo")
optimized = po.optimize(
    task_desc="情感分类",
    examples=data,
    steps=3
)
```

### 3. PromptWizard 业务首选

bash

运行

```
pip install promptwizard
```

python

运行

```
from promptwizard import PromptWizard

wizard = PromptWizard()
prompt = wizard.optimize(
    task="文本情感二分类",
    examples=data,
    max_iter=3
)
```

---

## 四、选型建议

- 做**学术实验、复现 SOTA** → 选 **APE**
- 有标注数据、追求**快速收敛** → 选 **APO**
- 企业业务落地、**成本 + 效果兼顾** → 选 **PromptWizard**

---

## 五、通用优化模板（可直接套用）

plaintext

```
任务：{任务名称}
输入示例：{输入样例}
期望输出：{输出格式}
优化约束：简洁、无歧义、可复现、提升准确率
优化后指令：
```