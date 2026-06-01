Trae 开发网站不顺、抓图 / 技能用不起来，核心是 **模式没切对、技能没正确激活、提示词太模糊、环境 / 网络有问题**。按下面步骤一步步来，基本能解决。

### 一、先解决：抓图、Tivoli 等 Skills 不会用

#### 1. 必须切到 SOLO 模式（最关键）

- 左下角切换：**Solo Coder / Solo Builder**
- 普通 Chat 模式：**Skills 90% 不生效**

#### 2. 确认技能已正确安装

- 查看已装：`!skills list`
- 重装抓图 / Tivoli：
    
    plaintext
    
    ```
    !skills install tivoli
    !skills install screenshot
    !skills install websearch
    ```
    
- 或手动上传 ZIP（含 `SKILL.md`）

#### 3. 强制点名调用（别让 AI 猜）

- 错误（没用）：
    
    > 帮我抓个图，做网站
    
- 正确（必加 # 或明确说）：
    
    > #Tivoli 抓取这个页面的封面图
    > 
    > #Screenshot 截取当前界面并保存
    > 
    > 用 Screenshot 技能抓图，用在网站首页轮播
    

#### 4. 组合技能（网站开发常用）

plaintext

```
#WebSearch | #Screenshot | #CodeGen
搜索"现代网站首页设计"，抓3张参考图，生成HTML+CSS
```

### 二、网站开发各种不顺：通用修复

#### 1. 重启 AI 服务（万能第一步）

- `Ctrl/Cmd+Shift+P` → 执行：**Trae: Restart AI Service**

#### 2. 环境 / 网络检查

- 退出重登 Trae 账号
- 关掉 VPN / 代理（容易断服务）
- 检查网络：能正常访问 GitHub / 图床

#### 3. 让 AI 只做小步、可验证任务

- 错误：
    
    > 帮我做一个完整电商网站
    
- 正确（分步 + 验收）：
    
    1. 先做首页 HTML 结构（header / 轮播 / 商品区）
    2. 加 CSS 样式，配色用蓝色系
    3. 加轮播图 JS 效果，用 #Screenshot 抓示例图
    4. 测试是否能正常显示图片
    

#### 4. 图片 / 资源问题（你说的 "抓个图片都不会"）

- 格式：JPG/PNG，**<5MB**
- 路径：用相对路径 `/images/xxx.png`，不要本地绝对路径
- 让 AI 显式处理：
    
    > 用 #Screenshot 抓图，保存到项目 `/assets` 目录
    > 
    > 生成正确的 img 标签，确保图片能加载
    

#### 5. 看日志定位问题

- `Ctrl/Cmd+Shift+P` → **Developer: Toggle Developer Tools**
- 看 Console/Network 报错

### 三、你现在立刻能做的 3 步（10 分钟见效）

1. **切 Solo Builder** 模式
2. 重装技能：
    
    plaintext
    
    ```
    !skills install tivoli screenshot websearch
    ```
    
3. 发指令（复制改改直接用）：
    
    plaintext
    
    ```
    #Screenshot | #CodeGen
    抓1张简约网站首页参考图，生成单页网站代码：
    - 顶部导航
    - 轮播图（用抓到的图）
    - 产品卡片区
    - 底部版权
    确保图片路径正确、能正常显示
    ```
    

### 四、还是不行？终极方案

- 重置 Trae：
    
    plaintext
    
    ```
    # 备份后删除
    rm -rf ~/.trae/cache ~/.trae/logs ~/.trae/temp
    ```
    
- 重启软件、重新登录、重装技能

要不要我直接给你一段可复制的**抓图 + 生成网站首页**的完整提示词，你粘贴到 Solo 模式就能跑？