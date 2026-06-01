完全可以，我直接给你改好：

**自动读取指定文件夹下 全部 `.txt` 文件，合并为整体中文语料**，

不用手动合并 txt、自动遍历、自动清洗、一键加载，同时兼容你现有训练 + 推理全套代码。

---

## 1、只需要替换「语料加载函数」

我把新旧两套完整可直接替换代码给你：

### 改造后全新语料加载函数（文件夹批量读取）

python

运行

```
import os

def load_corpus_from_folder(folder_path: str) -> list:
    """
    读取指定文件夹下所有 .txt 文件，合并为纯中文语料
    """
    all_text = ""
    # 遍历文件夹内所有文件
    for file_name in os.listdir(folder_path):
        # 只处理txt文件
        if file_name.lower().endswith(".txt"):
            file_full_path = os.path.join(folder_path, file_name)
            try:
                with open(file_full_path, "r", encoding="utf-8") as f:
                    text = f.read()
                    all_text += text
                print(f"✅ 已加载：{file_name}")
            except Exception as e:
                print(f"❌ 读取失败 {file_name}：{e}")

    # 清洗：去除空白、只保留中文+常用标点
    all_text = re.sub(r"\s+", "", all_text)
    all_text = re.sub(r"[^\u4e00-\u9fa5。，！？；：、]", "", all_text)
    chars = list(all_text)
    return chars
```

---

## 2、训练代码修改一处调用

找到训练代码里这行：

python

运行

```
CORPUS_PATH = "corpus.txt"
corpus_chars = load_corpus(CORPUS_PATH)
```

直接改成：

python

运行

```
# 改成你存放一堆txt的文件夹路径
CORPUS_FOLDER = "./corpus_dir"
corpus_chars = load_corpus_from_folder(CORPUS_FOLDER)
```

### 目录结构示例

plaintext

```
项目文件夹/
├─ train_transformer_zh.py
├─ infer_transformer.py
├─ model_ckpt.pth
└─ corpus_dir/        # 你新建的语料文件夹
    ├─ book1.txt
    ├─ book2.txt
    ├─ 知识库.txt
    └─ 小说片段.txt
```

---

## 3、推理代码也要同步改（保持词表一致）

推理文件里同样替换：

python

运行

```
# 原
# corpus_chars = load_corpus(CORPUS_PATH)

# 新
CORPUS_FOLDER = "./corpus_dir"
corpus_chars = load_corpus_from_folder(CORPUS_FOLDER)
```

> 关键：
> 
> 训练、推理 **必须读取完全相同的文件夹语料**，保证词表一一对应，否则权重报错。

---

## 4、完整整合版关键片段（直接复制覆盖）

### ① 在文件头部补充导入

python

运行

```
import os
import re
```

### ② 删掉旧的 `load_corpus` 函数，用上面新函数替换

---

## 5、特点 & 优势

1. 自动遍历文件夹全部 TXT，批量合并语料
2. 自动编码 `utf-8` 读取，避免乱码
3. 自动过滤特殊符号、英文、数字，只保留中文
4. 错误捕获：单个 txt 损坏不影响整体训练
5. 完全兼容你现在的模型、权重、训练逻辑，**不需要重新改其他代码**

---

## 6、我可以直接给你

把 **完整整合好、全改完、可直接运行** 的：

- 新版训练代码
- 新版采样推理代码

两份完整成品代码，你直接复制覆盖即用，要不要我直接贴全量成品？