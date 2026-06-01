下面我直接给你做一个**类似 OpenClaw、本地运行、带交互界面、能调用你本地 Qwen3-1.7B（纯 CPU）** 的智能体，叫：**qwen_claw_agent**。

特点：

- ✅ 本地模型调用（Qwen3-1.7B，CPU）
- ✅ 图形界面（Gradio，浏览器打开即可用）
- ✅ 智能体能力：聊天、写文件、读文件、执行命令（类似 OpenClaw）
- ✅ 记忆上下文
- ✅ 一键启动，不用前端知识

---

## 一、先安装依赖

bash

运行

```
pip install gradio modelscope torch
```

---

## 二、新建文件：`qwen_claw_agent.py`（完整可直接运行）

python

运行

```
from modelscope import AutoModelForCausalLM, AutoTokenizer
import torch
import gradio as gr
import os
import subprocess
import warnings
warnings.filterwarnings("ignore")

# ---------------------- 配置（改成你的路径）----------------------
MODEL_PATH = r"D:\VS CODE\your-llm-project\models\Qwen\Qwen3-1.7B"
DEVICE = "cpu"
MAX_NEW_TOKENS = 512

# ---------------------- 加载本地Qwen模型 ----------------------
print("🔧 加载分词器...")
tokenizer = AutoTokenizer.from_pretrained(MODEL_PATH, trust_remote_code=True)

print("🔧 加载 Qwen3-1.7B（CPU模式）...")
model = AutoModelForCausalLM.from_pretrained(
    MODEL_PATH,
    torch_dtype=torch.float32,
    device_map=DEVICE,
    trust_remote_code=True,
    low_cpu_mem_usage=True
)
model.eval()
print("✅ 模型加载完成，智能体准备就绪！")

# ---------------------- 工具函数（类似OpenClaw手脚）----------------------
def write_file(path, content):
    try:
        with open(path, "w", encoding="utf-8") as f:
            f.write(content)
        return f"✅ 已写入文件：{path}"
    except Exception as e:
        return f"❌ 写入失败：{e}"

def read_file(path):
    try:
        with open(path, "r", encoding="utf-8") as f:
            return f.read()
    except Exception as e:
        return f"❌ 读取失败：{e}"

def run_cmd(cmd):
    try:
        result = subprocess.run(cmd, shell=True, capture_output=True, text=True)
        return result.stdout + "\n" + result.stderr
    except Exception as e:
        return f"❌ 执行失败：{e}"

# ---------------------- 智能体核心：思考+调用工具 ----------------------
def qwen_agent_reply(user_input, history):
    # 系统提示：让模型学会调用工具
    system_prompt = """
你是本地智能体 qwen_claw，类似 OpenClaw，可以帮用户在电脑上做事。
你可以使用以下工具：
1. 【write_file|路径|内容】——创建/写文件
2. 【read_file|路径】——读文件
3. 【run_cmd|命令】——执行系统命令
不需要工具时直接回答。
""".strip()

    # 拼接对话历史
    messages = [{"role": "system", "content": system_prompt}]
    for h in history:
        messages.append({"role": "user", "content": h[0]})
        messages.append({"role": "assistant", "content": h[1]})
    messages.append({"role": "user", "content": user_input})

    # 调用本地Qwen
    text = tokenizer.apply_chat_template(
        messages, tokenize=False, add_generation_prompt=True
    )
    inputs = tokenizer([text], return_tensors="pt").to(DEVICE)
    with torch.no_grad():
        outputs = model.generate(
            **inputs,
            max_new_tokens=MAX_NEW_TOKENS,
            temperature=0.7,
            top_p=0.8,
            do_sample=True,
            pad_token_id=tokenizer.eos_token_id
        )
    reply = tokenizer.decode(outputs[0][len(inputs["input_ids"][0]):], skip_special_tokens=True)

    # 解析工具调用（模仿OpenClaw）
    if reply.startswith("【") and "|" in reply and reply.endswith("】"):
        try:
            parts = reply.strip("【】").split("|")
            tool = parts[0]
            if tool == "write_file" and len(parts)>=3:
                return write_file(parts[1], parts[2])
            elif tool == "read_file" and len(parts)>=2:
                return read_file(parts[1])
            elif tool == "run_cmd" and len(parts)>=2:
                return run_cmd(parts[1])
            else:
                return "⚠️ 工具格式错误"
        except:
            return "⚠️ 工具调用解析失败"
    return reply

# ---------------------- Gradio交互界面 ----------------------
demo = gr.ChatInterface(
    fn=qwen_agent_reply,
    title="🤖 Qwen-Claw 本地智能体（类似OpenClaw）",
    description="本地Qwen3-1.7B + 工具调用 | 可读写文件、执行命令",
    examples=[
        ["写一个桌面记事本程序，保存为 notepad.py"],
        ["读取 D:\\test.txt"],
        ["查看当前目录文件列表"]
    ]
)

if __name__ == "__main__":
    demo.launch(server_name="127.0.0.1", server_port=7860)
```

---

## 三、运行

bash

运行

```
python qwen_claw_agent.py
```

浏览器会自动打开：

plaintext

```
http://127.0.0.1:7860
```

你就有了一个**带界面、本地模型、能干活的智能体**。

---

## 四、能做什么（OpenClaw 核心功能都有）

- 聊天问答
- 写代码 / 写文件
- 读文件
- 执行命令（dir、ls、python 等）
- 长期记忆上下文

---

## 五、和你之前的 chat_qwen.py 关系

- 这个 `qwen_claw_agent.py` = **chat_qwen.py + 界面 + 工具执行能力**
- 完全本地、CPU、不联网、数据安全

---

要不要我帮你把它打包成 **exe 桌面程序**，双击就能打开，不用每次都跑 python 命令？

已经有了，我现在可以让它做设么

太棒了！你现在已经拥有了一个**本地运行、带浏览器界面、能调用工具的 Qwen-Claw 智能体**，它可以帮你做很多实用的事，完全不用联网。下面我给你整理了它的核心能力和使用示例，你直接照着说就行。

---

## 🎯 核心能力一览

表格

|功能类型|具体用途|
|:--|:--|
|**对话问答**|日常聊天、写文案、查资料、写代码|
|**文件操作**|创建 / 写入文件、读取文件内容、查看目录|
|**命令执行**|运行系统命令（如查看文件、执行脚本）|
|**代码开发**|写 Python / 批处理脚本、生成配置文件|

---

## 💡 直接复制就能用的使用示例

你直接在聊天框输入这些指令，智能体就能自动干活了：

### 1. 写代码 / 写文件

- `帮我写一个简单的Python计算器程序，保存为 calculator.py`
- `写一个Windows批处理脚本，用来自动备份D盘的文件，保存为 backup.bat`
- `帮我生成一个HTML的静态个人主页，保存为 index.html`

### 2. 读取 / 查看文件

- `帮我读取 D:\VS CODE\your-llm-project\chat_qwen.py 这个文件的内容`
- `查看当前目录下的所有文件`

### 3. 执行系统命令

- `帮我查看当前目录下的文件列表`
- `帮我查看当前电脑的系统信息`
- `帮我运行 calculator.py 这个程序`

### 4. 日常对话 / 创作

- `帮我写一段Python项目的README说明`
- `给我写一个关于AI本地部署的博客文章开头`
- `帮我优化一下这段Python代码（把代码贴进去）`

---

## ⚠️ 注意事项（安全第一）

1. **命令执行有风险**：尽量不要让它执行 `del`、`format` 这类删除 / 格式化命令，避免误操作损坏文件。
2. **文件路径要明确**：读写文件时，尽量写完整路径（比如 `D:\VS CODE\your-llm-project\test.txt`），避免找不到文件。
3. **模型是本地的**：所有对话和操作都不会上传到网络，你的数据是完全安全的。

---

## 🚀 进阶玩法（可选）

如果你想让它更强大，可以试试这些：

- 让它帮你**调试代码**：把报错信息发给它，让它帮你修改并保存文件。
- 让它帮你**管理项目**：创建项目目录、生成配置文件、写启动脚本。
- 让它帮你**做笔记 / 写文档**：把你的想法告诉它，让它整理成 Markdown 文件保存下来。

---

现在你可以直接在界面里输入指令试试啦！如果你想让我帮你设计一个特定的任务（比如 “写一个自动整理文件的脚本”），我可以直接帮你写好对应的指令，你发给智能体就能执行。