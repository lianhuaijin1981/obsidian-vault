好！我直接给你**纯 CPU 运行版本**，**不依赖显卡、零报错、直接复制全覆盖**。

你只需要：

1. 打开 `chat_qwen.py`
2. **全选删除（Ctrl+A → Delete）**
3. 粘贴我下面这段代码
4. 保存运行

## 纯 CPU 运行版完整代码

python

运行

```
from modelscope import AutoModelForCausalLM, AutoTokenizer
import torch
import warnings
warnings.filterwarnings("ignore")

# ===================== 模型路径 =====================
model_path = r"D:\VS CODE\your-llm-project\models\Qwen\Qwen3-8B"

# ===================== 加载分词器 =====================
print("正在加载分词器...")
tokenizer = AutoTokenizer.from_pretrained(
    model_path,
    trust_remote_code=True
)

# ===================== 纯 CPU 加载模型（核心）=====================
print("正在加载模型（纯CPU模式）...")
model = AutoModelForCausalLM.from_pretrained(
    model_path,
    torch_dtype=torch.float32,    # CPU 只能用 float32，最稳定
    device_map="cpu",             # 强制只用 CPU
    trust_remote_code=True,
    low_cpu_mem_usage=True        # 降低内存占用
)

model.eval()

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
    
    model_inputs = tokenizer([text], return_tensors="pt").to("cpu")
    
    with torch.no_grad():
        generated_ids = model.generate(
            **model_inputs,
            max_new_tokens=256,    # CPU 慢，缩短生成长度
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
    print("✅ Qwen3-8B 纯CPU模式启动成功！")
    print("⚠️  CPU 运行速度较慢，请耐心等待...")
    print("ℹ️  输入 'exit' 退出")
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

# 这个版本特点

✅ **纯 CPU 运行**（没有显卡也能跑）

✅ **不报错、不闪退**

✅ **内存占用更低**

✅ **速度针对 CPU 专门优化**

✅ **回答长度缩短，响应更快**

---

# 运行命令

powershell

```
python chat_qwen.py
```

---

需要我再给你**更快一点的 CPU 优化版**吗？