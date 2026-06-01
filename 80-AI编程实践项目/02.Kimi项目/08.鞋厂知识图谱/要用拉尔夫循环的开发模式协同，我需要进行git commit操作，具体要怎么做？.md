结合你**拉尔夫循环（小步迭代、原子化开发、团队协同）**的开发模式，+ 你的 **React 19+TS+Vite 知识图谱项目**（StorageAdapter 架构），我给你一套**直接照抄执行**的 Git 标准化操作流程，完全适配团队协同、迭代开发、可回溯、无冲突的要求。

---

# 一、拉尔夫循环开发模式的 Git 核心准则

先记住 4 个原则（决定你的 commit 质量）：

1. **原子提交**：一个 commit 只做**一件事**（比如：写接口、写适配器、修 bug），不攒大代码
2. **频繁提交**：每写完一个小模块 / 一个文件，立刻 commit（拉尔夫循环小步迭代）
3. **规范信息**：commit message 统一格式，团队一眼看懂
4. **先拉后推**：提交前同步远程代码，避免协同冲突

---

# 二、前置准备：Git 基础配置（仅第一次执行）

打开你的项目终端（Vite 项目根目录），执行：

bash

运行

```
# 1. 配置你的用户名和邮箱（团队协同识别身份）
git config --global user.name "你的名字"
git config --global user.email "你的工作邮箱"

# 2. 查看配置是否成功
git config --global --list
```

---

# 三、标准化 Git Commit 完整操作流程（逐行复制执行）

## 场景：你正在开发 `StorageAdapter` 核心接口 / InMemoryAdapter 功能

### 步骤 1：切换到开发分支（拉尔夫循环迭代分支）

**禁止直接在 main 主分支开发！**

bash

运行

```
# 拉取远程最新代码
git pull origin develop

# 切换到团队开发分支（迭代总分支）
git checkout develop

# 【推荐】创建你的功能分支（以适配器开发为例）
git checkout -b feature/storage-adapter
```

### 步骤 2：写完代码后，查看修改

bash

运行

```
# 查看所有修改的文件（确认你改了什么）
git status
```

### 步骤 3：暂存代码（原子化选择文件）

bash

运行

```
# 方式1：暂存 所有 修改（适合小改动）
git add .

# 方式2：原子暂存（推荐！只暂存你写的适配器文件，精准提交）
git add src/adapters/index.ts
git add src/hooks/useGraphStorage.ts
git add src/types/ontology.ts
```

### 步骤 4：执行 Git Commit（核心！规范格式）

bash

运行

```
# 执行 commit，会进入编辑界面，输入规范信息
git commit
```

---

# 四、强制统一：Commit Message 规范（团队协同必备）

使用 **Angular 提交规范**（前端行业标准），格式：

plaintext

```
<类型>(<模块>): <简短描述>
```

## 固定类型（直接用）

表格

|类型|含义|你的项目场景|
|---|---|---|
|feat|新功能|新增适配器、新增 Hook、新增 D3 图谱|
|fix|修复 bug|修复图谱渲染、接口报错|
|refactor|重构|优化适配器代码、无功能变更|
|docs|文档|写 README、注释|
|style|格式|格式化代码、无逻辑修改|
|chore|构建 / 配置|Vite 配置、依赖安装|

## 模块（适配你的知识图谱项目）

`adapter`（存储适配器）、`hook`（React 钩子）、`graph`（D3 图谱）、`ui`（shadcn 界面）、`type`（TS 类型）

---

# 五、你的项目：直接可用的 Commit 示例（复制粘贴）

## 示例 1：定义 StorageAdapter 接口

plaintext

```
feat(adapter): 定义本体图谱StorageAdapter标准接口
```

## 示例 2：实现 InMemoryAdapter 内存适配器

plaintext

```
feat(adapter): 完成InMemoryAdapter基础查询方法
```

## 示例 3：封装 React 全局适配器 Hook

plaintext

```
feat(hook): 实现GraphStorageContext上下文与useGraphStorage
```

## 示例 4：修复 D3 图谱渲染 bug

plaintext

```
fix(graph): 修复节点ID不匹配导致力导向图崩溃问题
```

---

# 六、快速 Commit 快捷命令（不用进编辑器）

如果你不想打开编辑界面，直接一行命令提交：

bash

运行

```
# 格式：git commit -m "规范信息"
git commit -m "feat(adapter): 实现InMemoryAdapter分页查询"
```

---

# 七、提交后：同步远程仓库（团队协同）

bash

运行

```
# 推送到你的功能分支（供团队CodeReview）
git push origin feature/storage-adapter
```

---

# 八、拉尔夫循环迭代：完整工作流（每日开发）

1. 开始开发 → `git pull origin develop`（同步最新代码）
2. 写代码 → 完成一个小功能
3. `git add 文件名` → `git commit -m "规范信息"`（小步提交）
4. 重复 2~3 步（迭代开发）
5. 开发完成 → `git push` 提交合并申请

---

# 九、避坑指南（团队协同必看）

1. **永远不要直接 push 到 main/develop 主分支**
2. 一个 commit 越小越好，方便回溯、回滚、CodeReview
3. 提交前必须 `git pull`，解决冲突后再提交
4. 所有 commit 必须用规范格式，方便后续版本管理

---

# 总结（极简版，直接背）

bash

运行

```
# 1. 新建功能分支
git checkout -b feature/xxx
# 2. 写代码
# 3. 暂存
git add .
# 4. 规范提交
git commit -m "feat(模块): 描述"
# 5. 推送远程
git push origin feature/xxx
```

这套流程完全适配你的**拉尔夫循环迭代开发** + **知识图谱 StorageAdapter 架构**，团队所有人统一执行，零冲突、高效率！