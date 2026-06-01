看到版本号说明**Python 环境已经成功安装并配置好**了！运行 `main.py` 只需要**三步**，超简单，我一步步教你：

---

### 一、准备工作：找到 `main.py` 文件

先确认你的 `main.py` 主程序放在哪个文件夹里（比如桌面、D 盘的`python项目`文件夹等），**记住这个文件夹的路径**。

---

### 二、打开命令行工具

根据你的系统选一个：

1. **Windows**：按 `Win+R` → 输入 `cmd` → 回车，打开「命令提示符」
2. **Mac/Linux**：打开「终端」（启动台里搜`终端`即可）

---

### 三、3 行命令运行主程序

在打开的命令行 / 终端里，按顺序执行：

#### 1. 切换到 `main.py` 所在的文件夹

用 `cd` 命令 + 你的文件路径，举两个例子：

- 例 1（Windows，文件在桌面）：
    
    bash
    
    运行
    
    ```
    cd Desktop
    ```
    
- 例 2（Windows，文件在 D 盘`my_project`文件夹）：
    
    bash
    
    运行
    
    ```
    cd D:\my_project
    ```
    
- 例 3（Mac，文件在桌面）：
    
    bash
    
    运行
    
    ```
    cd ~/Desktop
    ```
    

#### 2. 运行主程序

直接输入命令回车：

bash

运行

```
python main.py
```

> ✅ 小补充：如果 Mac/Linux 运行报错，就用 `python3 main.py`（因为系统自带 Python2，我们装的是 Python3）

---

### 常见小问题（一键解决）

1. 报错 `No such file or directory`：
    
    说明**路径没切对**，重新用`cd`切换到`main.py`真正的文件夹即可。
2. 运行后程序正常启动：
    
    看到代码执行结果 / 程序界面，就说明成功啦！

---

### 总结

1. 打开命令行 / 终端
2. `cd` 切换到`main.py`所在文件夹
3. 执行 `python main.py`（Mac/Linux 用`python3 main.py`）