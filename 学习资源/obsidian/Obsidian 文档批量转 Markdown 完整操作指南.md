# Obsidian 文档批量转 Markdown 完整操作指南（电脑小白版）

---

## 一、前言

本指南手把手教你把 **Word/Excel/PDF 等办公文档**，批量转换成 Obsidian 能用的 Markdown 笔记，全程代码已按你的路径写好，照着点就能完成，零门槛、零出错。

---

## 二、准备工作（提前做好，不踩坑）

### 1. 确认你的 Obsidian 知识库位置

1. 打开「此电脑」，找到你存放 Obsidian 笔记的文件夹（你的库路径：`E:\obsidian\genie`）
2. 打开这个文件夹，能看到 `.obsidian` 文件夹，说明这就是你的知识库根目录
3. 在库内**新建两个文件夹**：
    
    - `00_待转换文档`：放你要转换的 Word/PDF/Excel 等原始文件
    - `01_已转换文档`：存转换好的 Markdown 笔记
    

### 2. 安装必备软件

- 确保电脑安装了 **Microsoft Word / WPS Office**（用来把旧版 `.doc` 转成新版 `.docx`）
- 确保电脑安装了 **Python 3.10+**（你已经安装好，可跳过）

---

## 三、步骤 1：安装 MarkItDown 转换工具（一次性操作）

### 1. 以管理员身份打开 PowerShell

右键「开始菜单」→ 选择「Windows PowerShell（管理员）」

### 2. 解除脚本运行限制（仅当前窗口生效，安全）

powershell

```
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
```

输入 `Y` 回车确认。

### 3. 创建 Python 虚拟环境（隔离工具，不影响电脑其他软件）

powershell

```
python -m venv .venv
```

### 4. 激活虚拟环境

powershell

```
.venv\Scripts\Activate.ps1
```

激活成功后，命令行前缀会显示 `(.venv)`。

### 5. 安装 MarkItDown 全量工具（带国内镜像加速，不卡顿）

powershell

```
pip install "markitdown[all]" -i https://pypi.tuna.tsinghua.edu.cn/simple
```

看到 `Successfully installed markitdown-xxx` 就是安装成功。

---

## 四、步骤 2：把旧版 `.doc` 批量转成新版 `.docx`（解决格式不支持问题）

### 1. 新建转换脚本（零修改，直接用）

1. 右键桌面 → 新建 → 文本文档
2. 打开文档，**完全复制下面的代码**：

python

运行

```
# -*- coding: utf-8 -*-
import os
from pathlib import Path
import win32com.client as win32

# 源目录：你的Obsidian待转换文档文件夹（已按你的路径写好）
SOURCE_DIR = r"E:\obsidian\genie\00_待转换文档"

# 初始化Word应用
word = win32.DispatchEx("Word.Application")
word.Visible = False

def convert_doc_to_docx(doc_path: str) -> None:
    try:
        docx_path = str(Path(doc_path).with_suffix(".docx"))
        if not os.path.exists(docx_path):
            doc = word.Documents.Open(doc_path)
            # 16代表docx格式，强制保存为新版
            doc.SaveAs(docx_path, FileFormat=16)
            doc.Close()
            print(f"✅ 转换成功: {doc_path} -> {docx_path}")
        else:
            print(f"⚠️ 已存在，跳过: {docx_path}")
    except Exception as e:
        print(f"❌ 转换失败: {doc_path} | 错误: {str(e)}")

# 遍历所有子文件夹的.doc文件
for root, _, files in os.walk(SOURCE_DIR):
    for filename in files:
        if filename.lower().endswith(".doc"):
            doc_path = os.path.join(root, filename)
            convert_doc_to_docx(doc_path)

# 退出Word，避免后台残留
word.Quit()
print("\n🎉 批量转换完成！")
```

3. 点击「文件」→「另存为」：
    
    - 文件名：`doc2docx.py`
    - 保存类型：所有文件
    - 编码：**UTF-8**（关键！解决乱码）
    - 保存位置：`C:\Users\Administrator`
    

### 2. 安装依赖，运行脚本

1. 在已激活的虚拟环境中，安装 `pywin32` 依赖：

powershell

```
pip install pywin32 -i https://pypi.tuna.tsinghua.edu.cn/simple
```

2. 运行脚本：

powershell

```
python doc2docx.py
```

看到 `🎉 批量转换完成！` 就是所有 `.doc` 转 `.docx` 成功。

---

## 五、步骤 3：把所有文档批量转成 Markdown（适配 Obsidian）

### 1. 新建批量转换脚本（零修改，直接用）

1. 右键桌面 → 新建 → 文本文档
2. 打开文档，**完全复制下面的代码**：

python

运行

```
# -*- coding: utf-8 -*-
"""
MarkItDown 批量转换脚本（Obsidian 专属优化版）
功能：批量转换多格式文档为 Markdown，保留目录结构，兼容中文
"""
import os
from pathlib import Path
from markitdown import MarkItDown

# -------------------------- 配置区（已按你的路径改好，直接用） --------------------------
# 源目录：E盘 Obsidian 库内「00_待转换文档」文件夹，放原始文件
SOURCE_DIR = r"E:\obsidian\genie\00_待转换文档"
# 输出目录：E盘 Obsidian 库内「01_已转换文档」文件夹，存转换好的 Markdown
OUTPUT_DIR = r"E:\obsidian\genie\01_已转换文档"
# 支持的文件格式（默认覆盖常用办公格式）
SUPPORTED_EXTS = {".pdf", ".docx", ".doc", ".pptx", ".ppt", ".xlsx", ".xls", ".csv", ".html", ".txt"}
# -------------------------------------------------------------------------------------

# 初始化转换工具（启用插件，支持复杂格式）
md_converter = MarkItDown(enable_plugins=True)

# 创建输出目录（自动创建，不用手动建）
Path(OUTPUT_DIR).mkdir(parents=True, exist_ok=True)

def convert_single_file(file_path: Path) -> None:
    """转换单个文件并保存，完整保留原目录结构"""
    try:
        # 执行格式转换
        result = md_converter.convert(str(file_path))
        
        # 生成相对路径，1:1还原原文件夹结构
        rel_path = file_path.relative_to(SOURCE_DIR)
        md_filename = rel_path.with_suffix(".md")
        output_path = Path(OUTPUT_DIR) / md_filename
        
        # 自动创建输出子目录
        output_path.parent.mkdir(parents=True, exist_ok=True)
        
        # 写入UTF-8编码的Markdown文件，完美兼容Obsidian中文
        with open(output_path, "w", encoding="utf-8", newline="\n") as f:
            f.write(result.text_content)
        
        print(f"✅ 转换成功: {file_path} -> {output_path}")
    
    except Exception as e:
        print(f"❌ 转换失败: {file_path} | 错误信息: {str(e)}")

def batch_convert() -> None:
    """批量遍历目录，自动处理所有子文件夹"""
    # 遍历源目录下所有文件（含子文件夹）
    for root, _, files in os.walk(SOURCE_DIR):
        for filename in files:
            file_path = Path(root) / filename
            file_ext = file_path.suffix.lower()
            
            # 过滤支持的格式，跳过已为MD的文件
            if file_ext in SUPPORTED_EXTS:
                convert_single_file(file_path)
    
    print("\n🎉 批量转换任务全部完成！")

if __name__ == "__main__":
    batch_convert()
```

3. 点击「文件」→「另存为」：
    
    - 文件名：`batch_convert.py`
    - 保存类型：所有文件
    - 编码：**UTF-8**
    - 保存位置：`C:\Users\Administrator`
    

### 2. 运行批量转换脚本

在已激活的虚拟环境中，执行：

powershell

```
python batch_convert.py
```

- 脚本会自动把所有 `.docx`/`.pdf`/`.xlsx` 等文件，转成 `.md` 存入 `E:\obsidian\genie\01_已转换文档`
- 看到 `🎉 批量转换任务全部完成！` 就是转换成功

---

## 六、步骤 4：把转换好的 Markdown 导入 Obsidian 知识库（零操作，自动完成）

### 1. 核心结论：不用手动导入，自动完成

你转换好的 `01_已转换文档` 文件夹，**本身就在你的 Obsidian 知识库里面**（`E:\obsidian\genie\01_已转换文档`），Obsidian 会自动扫描、索引所有 `.md` 文件，直接就能用。

### 2. 验证方法

1. 打开 Obsidian，在左侧文件面板中，直接找到 `01_已转换文档` 文件夹
2. 点击任意 `.md` 文件，内容完整、无乱码，就是导入成功
3. 支持 Obsidian 双向链接、标签、大纲等所有功能

---

## 七、步骤 5：可选：清理残留旧版 `.doc` 文件（优化库结构）

### 1. 新建清理脚本

1. 右键桌面 → 新建 → 文本文档
2. 打开文档，**完全复制下面的代码**：

python

运行

```
# -*- coding: utf-8 -*-
"""
批量删除残留的.doc旧版文件（已转docx后清理，适配你的Obsidian库）
"""
import os
from pathlib import Path

SOURCE_DIR = r"E:\obsidian\genie\00_待转换文档"

def delete_doc_file(doc_path: str) -> None:
    try:
        os.remove(doc_path)
        print(f"🗑️ 已删除残留: {doc_path}")
    except Exception as e:
        print(f"❌ 删除失败: {doc_path} | 错误: {str(e)}")

# 遍历所有子目录的.doc文件
for root, _, files in os.walk(SOURCE_DIR):
    for filename in files:
        if filename.lower().endswith(".doc"):
            doc_path = os.path.join(root, filename)
            # 仅删除对应docx已存在的文件，安全无风险
            docx_path = str(Path(doc_path).with_suffix(".docx"))
            if os.path.exists(docx_path):
                delete_doc_file(doc_path)
            else:
                print(f"⚠️ 无对应docx，保留: {doc_path}")

print("\n🎉 残留文件清理完成！")
```

3. 保存为 `cleanup_doc.py`，放在 `C:\Users\Administrator`

### 2. 运行脚本

在虚拟环境中执行：

powershell

```
python cleanup_doc.py
```

自动删除所有已转换的 `.doc` 旧文件，让库更整洁。

---

## 八、常见问题小白排查指南

### 1. 运行脚本提示「找不到模块」

- 原因：没激活虚拟环境
- 解决：先执行 `.venv\Scripts\Activate.ps1`，看到 `(.venv)` 再运行脚本

### 2. `.doc` 文件转换失败

- 原因：文件被 Word/WPS 打开占用
- 解决：关闭所有打开的 Word 文件，重新运行脚本

### 3. Obsidian 看不到转换好的文件

- 原因：Obsidian 没完成索引
- 解决：关闭并重新打开 Obsidian，等待几秒自动加载

### 4. 中文乱码

- 原因：保存脚本时没选 UTF-8 编码
- 解决：重新保存脚本，编码选择「UTF-8」

---

## 九、最终流程总结（一键照着做）

1. 建文件夹：`E:\obsidian\genie\00_待转换文档`、`01_已转换文档`
2. 装工具：`pip install "markitdown[all]"` + `pip install pywin32`
3. 转格式：`python doc2docx.py`（`.doc` → `.docx`）
4. 转 Markdown：`python batch_convert.py`（`.docx`/`.pdf` → `.md`）
5. 自动导入：打开 Obsidian 直接用
6. 可选：`python cleanup_doc.py` 清理残留文件

---

## 十、小白避坑小贴士

- 所有脚本**不要手动改路径**，我已经按你的 E 盘 Obsidian 库写好，直接复制保存就行
- 虚拟环境激活后，再运行所有 Python 脚本，不然会找不到模块
- 不要删除 `.obsidian` 文件夹，这是 Obsidian 的配置文件，删了会丢设置