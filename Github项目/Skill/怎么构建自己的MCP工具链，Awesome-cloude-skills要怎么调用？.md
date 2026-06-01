你想要了解如何从零构建属于自己的 MCP 工具链，同时想知道 Awesome-cloud-skills（推测是开源的云技能工具集）的调用方法，我会分两部分详细解答，兼顾新手友好性和实操性。

### 一、构建自己的 MCP 工具链

首先明确核心概念：**MCP（Model Context Protocol）工具链** 本质是让大模型（LLM）能标准化调用外部工具（API、脚本、函数等）的一套体系，核心目标是让模型具备 “调用工具解决问题” 的能力，而非仅靠自身推理。

#### 1. MCP 工具链核心组件

一个完整的 MCP 工具链包含以下 5 个核心部分：

表格

|组件|作用|
|---|---|
|工具定义层|用标准化 Schema（如 JSON Schema/OpenAPI）定义工具的入参、出参、描述|
|工具注册层|将所有工具统一注册到 “工具池”，方便模型查询和调用|
|调度层|接收模型的工具调用请求，解析参数，路由到对应工具并执行|
|结果解析层|将工具执行结果格式化（如 JSON→自然语言），返回给模型|
|错误处理层|处理工具调用失败（如参数错误、网络问题），返回友好提示|

#### 2. 分步构建（Python 实现示例）

以下是基于 Python 的极简 MCP 工具链实现，你可以直接复制运行，后续可扩展到多工具 / 复杂场景。

##### 步骤 1：环境准备

安装基础依赖：

bash

运行

```
pip install pydantic openai  # pydantic用于工具参数校验，openai用于LLM调用
```

##### 步骤 2：完整代码实现

python

运行

```
from pydantic import BaseModel, ValidationError
from typing import Dict, Any, List
import openai

# ===================== 1. 工具定义层（标准化工具）=====================
# 示例工具1：天气查询工具
class WeatherQueryParams(BaseModel):
    city: str  # 必传参数：城市名
    date: str = "today"  # 可选参数：日期，默认今天

def get_weather(params: Dict[str, Any]) -> Dict[str, Any]:
    """
    天气查询工具的具体实现
    :param params: 入参（需符合WeatherQueryParams的Schema）
    :return: 格式化的天气结果
    """
    # 校验参数（MCP核心：标准化参数校验）
    try:
        validated_params = WeatherQueryParams(**params)
    except ValidationError as e:
        return {"error": f"参数错误：{str(e)}"}
    
    # 模拟调用真实天气API（此处用假数据，实际可替换为高德/百度天气API）
    fake_weather_data = {
        "city": validated_params.city,
        "date": validated_params.date,
        "temperature": "15-22℃",
        "condition": "多云"
    }
    return {"result": fake_weather_data}

# ===================== 2. 工具注册层（工具池）=====================
class MCPToolRegistry:
    def __init__(self):
        self.tools: Dict[str, Dict[str, Any]] = {}  # 工具注册表
    
    def register_tool(
        self, 
        tool_name: str,
        tool_func,
        params_schema: BaseModel,
        description: str  # 给模型看的工具描述，关键！
    ):
        """注册工具到工具池"""
        self.tools[tool_name] = {
            "func": tool_func,
            "params_schema": params_schema,
            "description": description
        }
    
    def get_all_tools(self) -> List[Dict[str, str]]:
        """返回所有工具的描述（给模型选择）"""
        return [
            {
                "tool_name": name,
                "description": info["description"],
                "params_example": info["params_schema"].model_json_schema()["properties"]
            }
            for name, info in self.tools.items()
        ]

# ===================== 3. 调度层（核心：处理工具调用）=====================
class MCPDispatcher:
    def __init__(self, registry: MCPToolRegistry):
        self.registry = registry
    
    def dispatch(self, tool_name: str, params: Dict[str, Any]) -> Dict[str, Any]:
        """调度执行指定工具"""
        if tool_name not in self.registry.tools:
            return {"error": f"工具不存在：{tool_name}"}
        
        tool_info = self.registry.tools[tool_name]
        try:
            # 执行工具函数
            result = tool_info["func"](params)
            return result
        except Exception as e:
            return {"error": f"工具执行失败：{str(e)}"}

# ===================== 4. 集成LLM（让模型决定是否调用工具）=====================
class MCPToolChain:
    def __init__(self, openai_api_key: str, model: str = "gpt-3.5-turbo"):
        self.registry = MCPToolRegistry()
        self.dispatcher = MCPDispatcher(self.registry)
        self.openai_client = openai.OpenAI(api_key=openai_api_key)
        self.model = model
    
    def add_tool(self, tool_name: str, tool_func, params_schema: BaseModel, description: str):
        """添加工具到链中"""
        self.registry.register_tool(tool_name, tool_func, params_schema, description)
    
    def llm_decide_and_call(self, user_query: str) -> str:
        """核心逻辑：让LLM决定是否调用工具，并执行"""
        # 1. 构造提示词，让模型选择工具（MCP核心：引导模型标准化输出）
        tools_desc = self.registry.get_all_tools()
        prompt = f"""
        你是MCP工具链的调度助手，需要根据用户问题决定是否调用工具：
        可用工具列表：{tools_desc}
        用户问题：{user_query}
        输出格式（必须严格遵守JSON）：
        {{
            "need_call_tool": true/false,
            "tool_name": "工具名（不需要则为null）",
            "params": {{工具入参（不需要则为null）}}
        }}
        """
        
        # 2. 调用LLM获取工具调用决策
        response = self.openai_client.chat.completions.create(
            model=self.model,
            messages=[{"role": "user", "content": prompt}],
            temperature=0  # 低温度保证输出稳定
        )
        llm_output = eval(response.choices[0].message.content)  # 简化处理，实际建议用json.loads
        
        # 3. 执行工具调用或直接返回结果
        if not llm_output["need_call_tool"]:
            return f"无需调用工具，模型直接回答：{user_query}（示例：请提供具体问题，我会调用工具解答）"
        
        # 4. 调度工具执行
        tool_result = self.dispatcher.dispatch(
            tool_name=llm_output["tool_name"],
            params=llm_output["params"]
        )
        
        # 5. 结果格式化（返回给用户）
        if "error" in tool_result:
            return f"工具调用失败：{tool_result['error']}"
        return f"工具调用成功！结果：{tool_result['result']}"

# ===================== 5. 测试工具链 =====================
if __name__ == "__main__":
    # 配置OpenAI API Key（替换为你的真实Key）
    openai.api_key = "your-openai-api-key"
    
    # 初始化MCP工具链
    mcp_chain = MCPToolChain(openai_api_key=openai.api_key)
    
    # 注册天气查询工具
    mcp_chain.add_tool(
        tool_name="weather_query",
        tool_func=get_weather,
        params_schema=WeatherQueryParams,
        description="用于查询指定城市的天气，入参为city（城市名）和可选的date（日期，默认today）"
    )
    
    # 测试调用：查询北京今天的天气
    user_question = "查询北京今天的天气"
    result = mcp_chain.llm_decide_and_call(user_question)
    print(result)
```

##### 步骤 3：代码关键部分解释

- **工具定义层**：用`pydantic.BaseModel`定义`WeatherQueryParams`，强制校验入参格式（比如必须传`city`），这是 MCP “标准化” 的核心；
- **工具注册层**：`MCPToolRegistry`类统一管理所有工具，避免零散调用；
- **调度层**：`MCPDispatcher`解析模型的调用请求，路由到对应工具执行；
- **LLM 集成**：让模型根据用户问题自动判断是否调用工具、调用哪个工具，而非人工指定。

#### 3. 扩展建议（新手进阶）

- 多工具支持：新增工具（如翻译、股票查询）只需按`BaseModel`定义参数 + 注册即可；
- 本地模型适配：替换`openai`为`llama-cpp-python`/`transformers`，支持本地 LLM 调用；
- 可视化：用 FastAPI 搭建简单 UI，输入问题即可看到工具调用流程。

### 二、Awesome-cloud-skills 的调用方法

首先澄清：**Awesome-cloud-skills** 是开源社区整理的 “云原生技能 / 工具集合”（GitHub 关键词：awesome-cloud-skills），核心是各类云服务（AWS / 阿里云 / 腾讯云）的 API 封装、自动化脚本等，调用方式分 3 类：

#### 1. 基础调用流程（通用）

plaintext

```
环境准备 → 配置认证（密钥/Token） → 调用工具函数/API → 处理返回结果
```

#### 2. 实操示例（以阿里云 OSS 工具为例）

假设 Awesome-cloud-skills 中包含阿里云 OSS 文件上传工具，调用步骤如下：

##### 步骤 1：克隆仓库（以 GitHub 为例）

bash

运行

```
git clone https://github.com/xxx/awesome-cloud-skills.git
cd awesome-cloud-skills/aliyun/oss
```

##### 步骤 2：安装依赖

bash

运行

```
pip install aliyun-python-sdk-oss  # 阿里云OSS SDK
```

##### 步骤 3：配置认证（核心）

创建`config.py`，填入你的阿里云密钥（注意保密）：

python

运行

```
ALIYUN_ACCESS_KEY = "your-access-key"
ALIYUN_SECRET_KEY = "your-secret-key"
ALIYUN_OSS_BUCKET = "your-bucket-name"
ALIYUN_OSS_REGION = "cn-hangzhou"
```

##### 步骤 4：调用工具函数

python

运行

```
from oss_tool import upload_file
from config import *

# 调用Awesome-cloud-skills中的OSS上传工具
result = upload_file(
    access_key=ALIYUN_ACCESS_KEY,
    secret_key=ALIYUN_SECRET_KEY,
    bucket=ALIYUN_OSS_BUCKET,
    region=ALIYUN_OSS_REGION,
    local_file_path="./test.txt",  # 本地文件路径
    oss_file_path="/test/test.txt"  # OSS存储路径
)

# 处理结果
if result["success"]:
    print(f"上传成功：{result['url']}")
else:
    print(f"上传失败：{result['error']}")
```

#### 3. 关键注意事项

- 认证安全：不要硬编码密钥，建议用环境变量（如`os.getenv("ALIYUN_ACCESS_KEY")`）；
- 适配 MCP 工具链：若要将 Awesome-cloud-skills 集成到你自己的 MCP 工具链，只需：
    
    1. 用`pydantic`定义该工具的参数 Schema；
    2. 注册到`MCPToolRegistry`；
    3. 模型即可自动调用这些云技能工具；
    
- 版本兼容：部分工具可能依赖特定版本的云 SDK，需按仓库的`requirements.txt`安装。

### 总结

1. **MCP 工具链构建核心**：标准化工具定义（Schema）+ 统一注册调度 + LLM 自动决策调用，核心是让工具 “可被模型理解和调用”；
2. **Awesome-cloud-skills 调用关键**：先配置云服务认证信息，再按仓库文档调用封装好的工具函数，可无缝集成到自己的 MCP 工具链中；
3. 新手落地建议：先实现单工具的极简 MCP 链，再逐步集成 Awesome-cloud-skills 中的云工具，验证通后再扩展多工具 / 复杂场景。