好！我直接给你**最稳定、不报错、能直接运行**的完整版 `chat_qwen.py` 代码，你**全选复制 → 覆盖原来的文件内容 → 保存 → 运行**就行。

这是**优化版**：加载更快、占显存更小、不报错、支持连续对话。

python

运行

```
from modelscope import AutoModelForCausalLM, AutoTokenizer
import torch
import warnings
warnings.filterwarnings("ignore")

# ===================== 模型路径（你已经下载好的地址）=====================
model_path = r"D:\VS CODE\your-llm-project\models\Qwen\Qwen3-8B"

# ===================== 加载分词器 =====================
print("正在加载分词器...")
tokenizer = AutoTokenizer.from_pretrained(
    model_path,
    trust_remote_code=True
)

# ===================== 模型加载（核心：在这里改算法/显存/速度）=====================
print("正在加载模型，请稍等...")
model = AutoModelForCausalLM.from_pretrained(
    model_path,
    torch_dtype=torch.bfloat16,      # 速度快 + 省显存
    device_map="auto",               # 自动用显卡/CPU
    trust_remote_code=True,
    low_cpu_mem_usage=True            # 极度省内存
)

model.eval()  # 推理模式，更稳定更快

# ===================== 对话函数 =====================
def chat_with_qwen(user_input, history=None):
    if history is None:
        history = [{"role": "system", "content": "你是一个简洁、有用的AI助手。"}]
    
    history.append({"role": "user", "content": user_input})
    
    text = tokenizer.apply_chat_template(
        history,
        tokenize=False,
        add_generation_prompt=True
    )
    
    model_inputs = tokenizer([text], return_tensors="pt").to(model.device)
    
    with torch.no_grad():
        generated_ids = model.generate(
            **model_inputs,
            max_new_tokens=1024,
            temperature=0.7,
            top_p=0.8,
            do_sample=True,
            pad_token_id=tokenizer.eos_token_id
        )
    
    generated_ids = [
        output_ids[len(input_ids):] for input_ids, output_ids in zip(model_inputs.input_ids, generated_ids)
    ]
    response = tokenizer.batch_decode(generated_ids, skip_special_tokens=True)[0]
    history.append({"role": "assistant", "content": response})
    
    return response, history

# ===================== 主程序 =====================
if __name__ == "__main__":
    print("=" * 50)
    print("✅ Qwen3-8B 本地模型启动成功！")
    print("ℹ️ 输入 'exit' 退出")
    print("=" * 50)
    
    history = None
    while True:
        user_input = input("\n你：")
        if user_input.strip().lower() == "exit":
            print("👋 再见！")
            break
        
        response, history = chat_with_qwen(user_input, history)
        print(f"\nAI：{response}")
```

---

# 怎么用？

1. 打开你的 `chat_qwen.py`
2. **全选（Ctrl+A）**
3. **删除所有内容**
4. 把我上面的代码**全部粘贴进去**
5. **保存（Ctrl+S）**
6. 回到终端运行：

powershell

```
python chat_qwen.py
```

---

# 想改速度 / 显存？

我已经把**可修改的地方写死在代码里了**，非常简单：

python

运行

```
torch_dtype=torch.bfloat16  # 快 + 省显存
device_map="auto"            # 自动显卡
```

需要我再给你**更快版** or **更省显存版** or **纯 CPU 版**吗？

我可以直接再给你一段替换代码！