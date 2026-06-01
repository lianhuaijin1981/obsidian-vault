我帮你把这个「marketingskills」技能包的 GitHub 地址和 OpenClaw 安装方式一次性说清楚：

---

### 一、GitHub 官方仓库地址

你截图里提到的这套营销技能包，是开源项目 `marketingskills`，由 Corey Haines 开发，**GitHub 地址**：

https://github.com/coreyhaines31/marketingskills

这个仓库是完全公开、免费的，包含了所有 24+ 个营销技能的定义文件，支持 Claude、OpenClaw 等 AI 代理使用。

---

### 二、OpenClaw 上的安装方法

有 3 种主流安装方式，从最简单到手动操作：

#### 1. 一行命令安装（推荐）

bash

运行

```
npx skills add coreyhaines31/marketingskills
```

这会自动把所有技能安装到你的 OpenClaw 技能目录下（默认 `~/.openclaw/skills/`）。

#### 2. 安装指定技能（按需安装）

如果只想用其中部分技能（比如 SEO、文案、转化优化），可以指定安装：

bash

运行

```
npx skills add coreyhaines31/marketingskills --skill seo-audit copywriting page-cro
```

#### 3. 手动安装

1. 克隆 GitHub 仓库到本地：
    
    bash
    
    运行
    
    ```
    git clone https://github.com/coreyhaines31/marketingskills.git
    ```
    
2. 把 `marketingskills/skills/` 目录下的文件，复制到你的 OpenClaw 技能目录：
    
    - 全局目录：`~/.openclaw/skills/`
    - 项目目录：`<你的项目>/skills/`
    
3. 重启 OpenClaw 即可加载所有技能。

---

### 三、补充说明

1. **是否收费？**
    
    这个 `marketingskills` 项目本身是 **MIT 协议开源免费**的，没有任何付费门槛。你截图里的文章，只是把这套开源技能包整理成了「一人公司营销攻略」的形式，文章本身免费，背后没有强制付费内容。
    
2. **和 OpenClaw 的关系**
    
    它不是 OpenClaw 官方自带的技能，而是社区贡献的第三方技能包。安装后，你可以直接在 OpenClaw 里用自然语言调用这些营销能力，比如：
    
    - “帮我做一次 SEO 诊断”
    - “给我的 SaaS 产品写着陆页文案”
    - “优化这个页面的转化路径”