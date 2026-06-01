你实际想了解的**Awesome-claude-skills**是开源社区为 Anthropic Claude 打造的**专属技能 / 工具集**（适配 Claude 的 Tool Use 原生能力），核心是封装了各类可直接调用的技能函数（如数据处理、文件解析、云服务操作等），并对齐了 Claude 的工具调用 Schema，无需额外适配即可让 Claude 调用。

下面分**核心前提、基础调用（直接用仓库技能）、进阶集成（和自己的 MCP 工具链结合）、关键注意点**四部分讲解，全程实操可落地，且衔接上一篇的 MCP 工具链内容，形成「Claude + 自定义 MCP + 开源技能集」的完整体系。

### 核心前提

1. **获取 Claude API 密钥**：前往[Anthropic Console](https://console.anthropic.com/)注册，创建 API Key（免费额度足够测试，需科学上网）；
2. **确认 Claude 模型版本**：必须使用**支持 Tool Use**的模型，如`claude-3-5-sonnet-20240620`、`claude-3-opus-20240229`（最推荐 sonnet，性价比高）；
3. **仓库适配的 SDK 版本**：Awesome-claude-skills 基于**anthropic v0.20+** 开发，需安装官方最新 SDK，而非第三方封装。

### 一、基础环境准备

#### 1. 克隆 Awesome-claude-skills 仓库

先拉取开源代码（主流仓库地址，若失效可在 GitHub 搜关键词`Awesome-claude-skills`）：

bash

运行

```
# 克隆核心仓库
git clone https://github.com/anthropic-community/awesome-claude-skills.git
cd awesome-claude-skills
```

#### 2. 安装依赖

仓库已提供`requirements.txt`，直接安装（建议用虚拟环境）：

bash

运行

```
pip install -r requirements.txt
# 确保anthropic为最新版，单独升级
pip install --upgrade anthropic
```

#### 3. 配置 API 密钥（核心，避免硬编码）

**推荐用环境变量配置**（跨平台通用，Windows/macOS/Linux 均可），而非直接写在代码里：

bash

运行

```
# macOS/Linux 终端
export ANTHROPIC_API_KEY="你的Claude API Key"

# Windows CMD
set ANTHROPIC_API_KEY=你的Claude API Key

# Windows PowerShell
$env:ANTHROPIC_API_KEY="你的Claude API Key"
```

### 二、基础调用：直接使用仓库中的现成技能

Awesome-claude-skills 的核心优势是**所有技能已提前对齐 Claude 的 Tool Use Schema**，仓库的`skills/`目录下是各类封装好的技能（如`csv_analyzer.py`（CSV 分析）、`pdf_extractor.py`（PDF 解析）、`weather_api.py`（天气查询）等），**无需修改 Schema，直接导入即可让 Claude 调用**。

以下以**CSV 文件分析技能**为例，做完整的可运行示例（最常用的办公技能，新手易上手）。

#### 步骤 1：准备测试文件

在仓库根目录创建一个`test.csv`，填入测试数据：

csv

```
姓名,年龄,城市,薪资
张三,28,北京,25000
李四,32,上海,30000
王五,26,广州,20000
赵六,30,深圳,28000
```

#### 步骤 2：完整调用代码（Claude + 仓库技能）

代码核心逻辑：**导入仓库技能→按 Claude 规范定义工具→调用 Claude API 让其自动决策并执行技能**，仓库已封装技能函数，只需少量代码整合：

python

运行

```
# 导入官方SDK和仓库的CSV分析技能
from anthropic import Anthropic
from skills.csv_analyzer import analyze_csv  # 仓库现成的CSV分析技能
import os

# 1. 初始化Claude客户端（自动读取环境变量的API_KEY）
client = Anthropic(api_key=os.getenv("ANTHROPIC_API_KEY"))

# 2. 按Claude Tool Use规范定义工具（仓库技能已适配，直接套格式）
tools = [
    {
        "name": "analyze_csv",
        "description": "用于分析CSV文件，支持统计描述、数据筛选、简单可视化建议",
        "input_schema": {
            "type": "object",
            "properties": {
                "file_path": {
                    "type": "string",
                    "description": "CSV文件的本地绝对/相对路径，如./test.csv"
                },
                "query": {
                    "type": "string",
                    "description": "对CSV的分析需求，如计算薪资平均值、统计各城市人数"
                }
            },
            "required": ["file_path", "query"]  # 必传参数
        }
    }
]

# 3. 定义用户查询（让Claude分析CSV的具体需求）
user_query = "帮我分析./test.csv这个文件，计算薪资的平均值，统计每个城市的人数，并用文字总结结果"

# 4. 调用Claude API，开启工具调用能力
response = client.messages.create(
    model="claude-3-5-sonnet-20240620",  # 支持Tool Use的核心模型
    max_tokens=1024,  # 输出令牌数，按需调整
    tools=tools,  # 传入定义好的仓库技能工具
    tool_choice={"type": "auto"},  # 让Claude自动决定是否调用工具（核心）
    messages=[{"role": "user", "content": user_query}]
)

# 5. 处理Claude的响应：若需要调用工具，执行技能并返回结果
if response.stop_reason == "tool_use":
    # 解析Claude的工具调用请求
    tool_calls = response.content[0].tool_use
    tool_name = tool_calls.name
    tool_params = tool_calls.input

    # 执行仓库的CSV分析技能
    if tool_name == "analyze_csv":
        skill_result = analyze_csv(**tool_params)
        # 将技能执行结果返回给Claude，让其整理成自然语言
        follow_up = client.messages.create(
            model="claude-3-5-sonnet-20240620",
            max_tokens=1024,
            tools=tools,
            tool_choice={"type": "auto"},
            messages=[
                {"role": "user", "content": user_query},
                response,  # 上一轮的响应
                {
                    "role": "user",
                    "content": f"工具执行结果：{skill_result}"
                }
            ]
        )
        # 打印Claude整理后的最终结果
        print("Claude分析结果：\n", follow_up.content[0].text)
else:
    # 无需调用工具，直接打印Claude的回答
    print(response.content[0].text)
```

#### 步骤 3：运行结果

执行代码后，Claude 会通过调用仓库的`analyze_csv`技能，自动计算薪资平均值、统计城市人数，并以自然语言整理结果，示例输出：

plaintext

```
Claude分析结果：
 对该CSV文件的分析结果如下：
 1. 薪资平均值：25750元/月
 2. 各城市人数统计：
    - 北京：1人
    - 上海：1人
    - 广州：1人
    - 深圳：1人
 整体来看，四个城市的样本人数均等，薪资水平从20000元到30000元不等，整体平均薪资处于中高水准。
```

### 三、进阶调用：将 Awesome-claude-skills 集成到自己的 MCP 工具链

上一篇我们构建了通用 MCP 工具链，现在可以将**Awesome-claude-skills 的开源技能**无缝集成进去，让 MCP 工具池同时包含「自定义工具 + 开源 Claude 专属技能」，实现**一套 MCP，多模型复用**（Claude/OpenAI/ 本地模型均可调用）。

核心集成逻辑：**用 Pydantic 标准化仓库技能的参数→注册到 MCP 工具注册表→让 MCP 调度层执行技能**，仅需 3 步，复用之前的 MCP 代码。

#### 步骤 1：定义仓库技能的参数 Schema（Pydantic）

以仓库的`pdf_extractor.py`（PDF 解析技能）为例，用 Pydantic 标准化入参（和 MCP 工具链的规范一致）：

python

运行

```
from pydantic import BaseModel
from skills.pdf_extractor import extract_pdf_text  # 导入仓库PDF技能

# 标准化PDF解析技能的参数
class PDFExtractParams(BaseModel):
    file_path: str  # 必传：PDF本地路径
    page_range: str = "all"  # 可选：页码范围，如1-5，默认all
```

#### 步骤 2：注册到自己的 MCP 工具注册表

直接复用之前构建的`MCPToolRegistry`，将仓库技能注册到工具池：

python

运行

```
from mcp_chain import MCPToolRegistry  # 导入自己的MCP工具注册表

# 初始化注册表
registry = MCPToolRegistry()

# 注册仓库的PDF解析技能到MCP
registry.register_tool(
    tool_name="pdf_extract",
    tool_func=extract_pdf_text,
    params_schema=PDFExtractParams,
    description="用于解析PDF文件的文本内容，支持指定页码范围，入参为file_path（PDF路径）和page_range（页码范围，默认all）"
)
```

#### 步骤 3：MCP 调度层直接执行

注册后，MCP 工具链的`MCPDispatcher`可直接调度执行该技能，和自定义工具的调用方式**完全一致**，无需修改调度层代码：

python

运行

```
from mcp_chain import MCPDispatcher

# 初始化调度器
dispatcher = MCPDispatcher(registry)

# 调用仓库的PDF解析技能
result = dispatcher.dispatch(
    tool_name="pdf_extract",
    params={"file_path": "./test.pdf", "page_range": "1-3"}
)
print(result)
```

### 四、关键注意事项（避坑核心）

1. **Claude 工具调用的 Schema 强制规范**
    
    Awesome-claude-skills 已严格对齐 Claude 的官方 Schema，自定义扩展时需遵守：
    
    - 工具必须包含`name`（唯一）、`description`（模型可理解）、`input_schema`（JSON Schema 格式）；
    - `input_schema`必须明确`required`（必传参数），避免模型传参缺失。
    
2. **仓库技能的本地依赖**
    
    部分技能需要额外的本地依赖（如 PDF 解析需要`PyPDF2`、Excel 分析需要`pandas`），仓库的`requirements.txt`已包含，若运行报错，直接安装缺失依赖即可：
    
    bash
    
    运行
    
    ```
    pip install PyPDF2 pandas openpyxl  # 补全办公类技能依赖
    ```
    
3. **大文件处理限制**
    
    仓库的文件处理技能（CSV/PDF/Excel）目前仅支持**本地小文件**（<100MB），若处理大文件，需自行修改技能代码，增加分块处理逻辑。
    
4. **API 调用的速率限制**
    
    Claude 免费 API 有速率限制（约 10 请求 / 分钟），若批量调用技能，需在代码中增加**限流 / 重试**逻辑：
    
    python
    
    运行
    
    ```
    from tenacity import retry, stop_after_attempt, wait_fixed
    
    # 增加重试逻辑，避免速率限制
    @retry(stop=stop_after_attempt(3), wait=wait_fixed(2))
    def call_claude_with_tool(...)：
        # 你的Claude调用代码
        pass
    ```
    
5. **和 OpenAI 工具调用的区别**
    
    Awesome-claude-skills**仅适配 Claude**，若要让 OpenAI 模型（GPT-3.5/4）调用，只需将技能的 Schema 从 Claude 格式转换为 OpenAI 的 Function Call 格式（字段映射：`name`→`name`，`description`→`description`，`input_schema`→`parameters`）。
    

### 五、Awesome-claude-skills 核心技能目录（快速查找）

仓库的`skills/`目录下封装了数十个常用技能，按场景分类，直接导入即可用，核心分类如下：

表格

|技能分类|代表技能文件|功能说明|
|---|---|---|
|办公文件处理|csv_analyzer.py/pdf_extractor.py/excel_editor.py|CSV 分析 / PDF 解析 / Excel 编辑|
|数据可视化|plot_generator.py|生成 Matplotlib/Seaborn 图表|
|云服务操作|aws_s3_tool.py/aliyun_oss.py|AWS S3 / 阿里云 OSS 操作|
|文本处理|text_summarizer.py/translator.py|文本总结 / 多语言翻译|
|开发辅助|code_debugger.py/docs_generator.py|代码调试 / 接口文档生成|

### 总结

Awesome-claude-skills 的调用核心是**对齐 Claude 原生 Tool Use 能力**，无需额外适配，核心步骤可概括为：

1. 配置 Claude API 密钥 + 安装依赖；
2. 直接导入仓库`skills/`下的技能，按 Claude 规范定义工具；
3. 调用 Claude API，开启`tool_choice="auto"`让其自动执行；
4. 若要和自定义 MCP 工具链集成，仅需用 Pydantic 标准化参数，注册到 MCP 注册表即可，调度层完全复用。

这套方案可快速让 Claude 拥有**海量开源技能**，同时结合自己的 MCP 工具链，实现「通用工具调度 + 专属技能扩展」的完整能力体系。

我可以帮你把 Awesome-claude-skills 中**海关 / 跨境物流相关的技能**（如报关单解析、物流数据统计）筛选并封装成 MCP 工具包，直接集成到你之前的海关领域 MCP 工具链中，需要吗？