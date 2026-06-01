## 一、基础门槛：先让面试官知道你不是小白

### 1. Python 能写脚本，HTTP/JSON 接口、Git 会用

#### 1.1 Python 写脚本

- **目标**：能独立写可复用的小脚本，处理文件、调用接口、批量处理数据。
- **练手示例**：
    
    python
    
    运行
    
    ```
    # 示例1：读取JSON文件并批量处理
    import json
    import requests
    
    # 读取本地JSON
    with open("data.json", "r", encoding="utf-8") as f:
        data = json.load(f)
    
    # 写一个简单的接口请求脚本
    def call_api(url, payload):
        headers = {"Content-Type": "application/json"}
        resp = requests.post(url, json=payload, headers=headers)
        resp.raise_for_status()
        return resp.json()
    
    if __name__ == "__main__":
        result = call_api("https://api.example.com/chat", {"prompt": "你好"})
        print(json.dumps(result, ensure_ascii=False, indent=2))
    ```
    
- **练习要点**：会用 `requests` 调接口、`json` 序列化 / 反序列化、`os`/`pathlib` 处理文件路径、`argparse` 做命令行参数。

#### 1.2 HTTP/JSON 接口

- **核心概念**：
    
    - HTTP：客户端 - 服务端通信协议，常用方法 `GET`（查）/`POST`（增 / 改）。
    - JSON：轻量数据格式，键值对结构，是前后端 / 模型接口的通用语言。
    
- **练手步骤**：
    
    1. 用 `curl` 测试公开接口：
        
        bash
        
        运行
        
        ```
        curl -X POST https://api.openai.com/v1/chat/completions \
          -H "Authorization: Bearer 你的API_KEY" \
          -H "Content-Type: application/json" \
          -d '{
            "model": "gpt-3.5-turbo",
            "messages": [{"role": "user", "content": "你好"}]
          }'
        ```
        
    2. 理解请求头（`Authorization`/`Content-Type`）、请求体（`body`）、响应状态码（200/401/429）、响应 JSON 解析。
    

#### 1.3 Git 会用

- **目标**：能独立拉取代码、提交修改、解决冲突。
- **核心命令清单**：
    
    bash
    
    运行
    
    ```
    # 1. 配置身份（第一次用）
    git config --global user.name "你的名字"
    git config --global user.email "你的邮箱"
    
    # 2. 克隆项目
    git clone https://github.com/xxx/xxx.git
    cd xxx
    
    # 3. 新建分支开发
    git checkout -b feature/rag-demo
    
    # 4. 提交代码
    git add .
    git commit -m "feat: 完成RAG基础流程"
    git push origin feature/rag-demo
    
    # 5. 合并到主分支（可选）
    git checkout main
    git pull origin main
    git merge feature/rag-demo
    ```
    
- **练习要点**：理解工作区 / 暂存区 / 本地仓库 / 远程仓库，会解决简单冲突，看懂 `git log`。

---

### 2. 搞懂 RAG 怎么跑、Prompt 工程核心逻辑，明白 Agent 怎么拆任务、调工具

#### 2.1 RAG（检索增强生成）怎么跑

- **核心流程（4 步）**：
    
    1. **数据准备**：把 PDF/Word/ 网页文本切分成小块（Chunk）。
    2. **向量化**：用 Embedding 模型把文本块转成向量，存入向量数据库。
    3. **检索**：用户提问 → 把问题转成向量 → 在向量库中匹配最相似的文本块。
    4. **增强生成**：把检索到的文本块 + 用户问题一起喂给大模型，生成回答。
    
- **练手项目**：
    
    - 用 `LangChain + Chroma + OpenAI` 搭一个极简 PDF 问答：
        
        python
        
        运行
        
        ```
        from langchain.document_loaders import PyPDFLoader
        from langchain.text_splitter import RecursiveCharacterTextSplitter
        from langchain.embeddings import OpenAIEmbeddings
        from langchain.vectorstores import Chroma
        from langchain.chains import RetrievalQA
        from langchain.llms import OpenAI
        
        # 1. 加载并切分PDF
        loader = PyPDFLoader("你的文档.pdf")
        pages = loader.load()
        text_splitter = RecursiveCharacterTextSplitter(chunk_size=1000, chunk_overlap=200)
        texts = text_splitter.split_documents(pages)
        
        # 2. 向量化并存入Chroma
        embeddings = OpenAIEmbeddings(openai_api_key="你的KEY")
        db = Chroma.from_documents(texts, embeddings, persist_directory="./chroma_db")
        
        # 3. 构建问答链
        qa = RetrievalQA.from_chain_type(
            llm=OpenAI(openai_api_key="你的KEY"),
            chain_type="stuff",
            retriever=db.as_retriever(search_kwargs={"k": 3})
        )
        
        # 4. 提问
        print(qa.run("文档里提到的核心技术是什么？"))
        ```
        
    

#### 2.2 Prompt 工程核心逻辑

- **核心原则**：
    
    - **角色定义**：给模型明确身份（如 “你是资深技术文档专家，用通俗语言回答问题”）。
    - **指令清晰**：明确任务、格式、约束（如 “只回答 JSON 格式，key 为 answer，value 为字符串”）。
    - **少样本提示（Few-shot）**：给 1-3 个示例，让模型模仿格式 / 风格。
    - **链式思考（CoT）**：加一句 “请一步一步分析”，引导模型推理。
    
- **练手示例**：
    
    text
    
    ```
    【角色】你是一个专业的Python代码审查员。
    【任务】检查代码中的bug，并给出修改建议。
    【格式】输出JSON，包含字段："has_bug": bool, "bug_desc": str, "fixed_code": str。
    【示例】
    输入：print(1/0)
    输出：{"has_bug": true, "bug_desc": "除以零错误", "fixed_code": "try:\n    print(1/0)\nexcept ZeroDivisionError:\n    print('错误：除以零')"}
    现在请处理以下代码：
    {code}
    ```
    

#### 2.3 Agent 怎么拆任务、调工具

- **核心逻辑**：Agent = 大模型 + 工具调用 + 任务规划 + 反思迭代。
- **关键步骤**：
    
    1. **任务拆解**：用户复杂问题 → 拆成多个子任务（如 “查天气→计算穿衣指数”）。
    2. **工具选择**：判断用哪个工具（如用户问天气，调用 “天气查询工具”）。
    3. **参数生成**：根据工具定义，生成调用参数（如城市、日期）。
    4. **工具调用**：执行工具，拿到结果。
    5. **结果整合**：把工具返回结果喂给模型，生成最终回答。
    
- **练手理解**：用 LangChain 的 `ReAct` Agent 跑一个计算器 + 搜索工具的示例，看日志里模型怎么生成 `Action: 工具名, Action Input: 参数`。

---

### 3. 上手 LangChain，跟着官方 demo 跑一遍基础流程

- **目标**：知道 LangChain 的核心组件，能把「模型 + 工具 + 链」串起来。
- **推荐官方 Demo 路线（LangChain 入门）**：
    
    1. **安装依赖**：
        
        bash
        
        运行
        
        ```
        pip install langchain langchain-openai langchain-community chromadb python-dotenv
        ```
        
    2. **跑通 “基础对话链”**：
        
        python
        
        运行
        
        ```
        from langchain_core.prompts import ChatPromptTemplate
        from langchain_openai import ChatOpenAI
        from langchain_core.output_parsers import StrOutputParser
        
        llm = ChatOpenAI(model="gpt-3.5-turbo", api_key="你的KEY")
        prompt = ChatPromptTemplate.from_messages([
            ("system", "你是一个友好的助手"),
            ("user", "{input}")
        ])
        chain = prompt | llm | StrOutputParser()
        print(chain.invoke({"input": "介绍一下LangChain"}))
        ```
        
    3. **跑通 “工具调用链”**：用 `@tool` 装饰器定义一个 “加法工具”，让模型自动调用。
    4. **跑通 “RAG 问答链”**：用前面提到的 PDF 示例，理解 `Retriever` + `Chain` 的组合。
    
- **关键产出**：能画出 LangChain 的组件关系图（Model/Prompt/Tool/Chain/Agent），知道每个组件的作用。

---

## 二、硬技能：能直接上手干活的东西

### 1. 用 FastAPI 搭个简单服务，Docker 会起容器，会把 Agent 打包部署

#### 1.1 FastAPI 搭简单服务

- **目标**：把你的 Agent/RAG 功能封装成 API 接口，别人能通过 HTTP 调用。
- **练手示例（一个简单问答服务）**：
    
    python
    
    运行
    
    ```
    # main.py
    from fastapi import FastAPI
    from pydantic import BaseModel
    from langchain_openai import ChatOpenAI
    
    app = FastAPI(title="AI问答服务")
    llm = ChatOpenAI(model="gpt-3.5-turbo", api_key="你的KEY")
    
    class QueryRequest(BaseModel):
        prompt: str
        temperature: float = 0.7
    
    @app.post("/api/chat")
    async def chat(req: QueryRequest):
        resp = llm.invoke(req.prompt, temperature=req.temperature)
        return {"code": 200, "data": resp.content}
    
    if __name__ == "__main__":
        import uvicorn
        uvicorn.run("main:app", host="0.0.0.0", port=8000, reload=True)
    ```
    
- **验证**：运行后访问 `http://localhost:8000/docs`，用 SwaggerUI 测试接口。

#### 1.2 Docker 会起容器，打包部署 Agent

- **目标**：把 FastAPI 服务打包成 Docker 镜像，在任何机器上一键运行。
- **步骤**：
    
    1. 写 `Dockerfile`：
        
        dockerfile
        
        ```
        FROM python:3.11-slim
        WORKDIR /app
        COPY requirements.txt .
        RUN pip install --no-cache-dir -r requirements.txt
        COPY . .
        EXPOSE 8000
        CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
        ```
        
    2. 写 `requirements.txt`：
        
        txt
        
        ```
        fastapi
        uvicorn
        langchain
        langchain-openai
        ```
        
    3. 构建并运行镜像：
        
        bash
        
        运行
        
        ```
        # 构建镜像
        docker build -t my-ai-agent:v1 .
        
        # 运行容器（映射端口+传入API_KEY）
        docker run -d -p 8000:8000 -e OPENAI_API_KEY=你的KEY my-ai-agent:v1
        ```
        
    
- **验证**：访问 `http://你的服务器IP:8000/docs`，接口正常工作。

---

### 2. 用 LangChain/LlamaIndex 搭个基础 Agent，跑通检索、工具调用的完整链路

- **目标**：做一个能「查文档 + 算数学」的多工具 Agent。
- **LangChain 练手示例**：
    
    python
    
    运行
    
    ```
    from langchain.tools.retriever import create_retriever_tool
    from langchain_community.tools import DuckDuckGoSearchRun
    from langchain_openai import ChatOpenAI
    from langchain.agents import AgentExecutor, create_react_agent
    from langchain import hub
    
    # 1. 加载之前的RAG检索器（省略Chroma初始化代码）
    retriever = db.as_retriever(search_kwargs={"k": 3})
    retriever_tool = create_retriever_tool(
        retriever,
        "company_doc_search",
        "用于查询公司内部文档，回答业务相关问题"
    )
    
    # 2. 加载搜索工具
    search_tool = DuckDuckGoSearchRun(name="web_search", description="用于查询外部公开信息")
    tools = [retriever_tool, search_tool]
    
    # 3. 初始化Agent
    llm = ChatOpenAI(model="gpt-3.5-turbo", api_key="你的KEY")
    prompt = hub.pull("hwchase17/react")
    agent = create_react_agent(llm, tools, prompt)
    agent_executor = AgentExecutor(agent=agent, tools=tools, verbose=True)
    
    # 4. 测试（看日志里Agent怎么选工具、调用工具）
    agent_executor.invoke({"input": "公司的报销流程是什么？最近的油价是多少？"})
    ```
    
- **LlamaIndex 补充**：如果想练 LlamaIndex，核心逻辑类似，先构建 `VectorStoreIndex`，再用 `QueryEngineTool` 封装成工具，最后用 `ReActAgent` 组合。

---

### 3. 了解向量数据库（如 Chroma），能调通 Embedding + 检索流程，知道怎么优化上下文拼接

#### 3.1 调通 Embedding + 检索流程

- **步骤拆解**：
    
    1. **选择 Embedding 模型**：OpenAI 的 `text-embedding-ada-002`，或开源的 `bge-small-zh`。
    2. **文本分块**：用 `RecursiveCharacterTextSplitter` 切分，设置 `chunk_size`/`chunk_overlap`。
    3. **存入向量库**：Chroma 中调用 `from_documents` 自动完成向量化和存储。
    4. **检索测试**：调用 `db.similarity_search("你的问题", k=3)`，看返回的文本块是否相关。
    

#### 3.2 优化上下文拼接的方法

- **核心痛点**：检索到的文本块太长，超过模型上下文窗口；或不相关文本干扰回答。
- **优化手段**：
    
    1. **Chunk 调优**：根据文档类型调整 `chunk_size`（技术文档 1000-1500 字，对话记录 500 字），增大 `chunk_overlap` 避免信息断裂。
    2. **检索优化**：
        
        - 调整 `k` 值（如从 5 改成 3，减少冗余文本）。
        - 用 MMR（最大边际相关性）检索，避免返回重复文本。
        
    3. **重排序（Rerank）**：用 `CohereRerank` 或 `BgeRerank` 模型，对检索结果重新排序，只保留最相关的前 N 条。
    4. **上下文压缩**：用 `LLMChainExtractor` 让模型过滤掉无关文本，只保留关键信息。
    5. **Prompt 裁剪**：设置 Prompt 模板长度限制，超过时截断末尾文本块，优先保留前面的高相关结果。
    

---

## 三、提前踩坑：吸取翻车经验

### 1. 拉开源 Agent 项目，故意搞破坏，看 RAG/Agent 怎么崩

#### 1.1 测试 RAG 的边界：把分块调大，换弱 Embedding 模型

- **操作步骤**：
    
    1. 找一个简单的开源 RAG 项目（如 `langchain-rag-tutorial`）。
    2. **调大 Chunk**：把 `chunk_size` 从 1000 改成 5000，看检索结果是否出现无关内容、回答 hallucination 变多。
    3. **换弱 Embedding**：把 OpenAI Embedding 换成一个小的开源模型（如 `all-MiniLM-L6-v2`），或直接用随机向量，看检索召回率暴跌、回答质量下降的过程。
    
- **目的**：理解 Chunk 大小、Embedding 质量对 RAG 效果的影响，知道怎么定位 “检索崩了” 还是 “生成崩了”。

#### 1.2 测试 Agent 的鲁棒性：故意给错工具参数，看它怎么瞎调用、出幻

- **操作步骤**：
    
    1. 找一个带工具调用的开源 Agent 项目（如 `langchain-agent-examples`）。
    2. **给错误参数**：比如天气工具需要 “城市名”，故意输入 “123” 或乱码，看 Agent 是否会报错、是否能自我修正。
    3. **给矛盾指令**：比如 “用计算器算 1+1，然后用搜索工具验证结果”，看 Agent 是否会循环调用工具，或生成错误的中间步骤。
    
- **目的**：理解 Agent 的工具调用失败场景，学会加参数校验、错误重试、工具描述优化等防御手段。

---

## 四、给你的行动清单（按优先级排序）

1. **Day 1-2**：搞定 Python/HTTP/Git 基础，跑通第一个 Python 脚本和 Git 提交。
2. **Day 3-4**：跑通 LangChain 官方 Demo，完成基础对话链 + RAG 链。
3. **Day 5-6**：用 FastAPI 封装 RAG 成接口，用 Docker 打包部署。
4. **Day 7-8**：搭一个带检索 + 工具调用的基础 Agent，跑通完整链路。
5. **Day 9-10**：故意破坏 RAG/Agent，踩坑并记录问题和优化方案。

---

如果你需要，我可以帮你整理一份「从 0 到 1 的练手项目清单」，包括每个阶段的代码模板、推荐的开源项目和面试高频考点。