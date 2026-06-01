# Scrapling 项目完整使用指南

Scrapling 是一个**自适应网页抓取框架**，核心优势是能自动学习网站结构变化、重新定位元素，避免传统爬虫因页面改版而失效，同时内置反爬绕过能力（如 Cloudflare），支持从单次请求到大规模并发抓取的全场景需求。

---

## 一、项目简介

Scrapling 的核心特性：

- **自适应解析**：页面结构变化时自动重定位元素，爬虫稳定性大幅提升
- **高性能解析引擎**：比 BeautifulSoup 快千倍，支持 CSS/XPath/ 类 BS4 的 API
- **多模式请求器**：静态请求、浏览器自动化（Playwright）、异步并发请求
- **开箱即用反爬**：内置 Cloudflare Turnstile 等防护绕过逻辑
- **无代码使用**：提供命令行工具，无需写代码即可快速抓取页面

---

## 二、安装指南

### 1. 环境要求

- Python 3.10+（必须）
- 推荐使用虚拟环境隔离依赖

### 2. 基础安装（仅解析引擎）

bash

运行

```
pip install scrapling
```

此安装仅包含核心解析功能，不含请求器或浏览器依赖。

### 3. 完整安装（推荐，含所有功能）

bash

运行

```
# 安装基础请求器 + 解析引擎
pip install scrapling[fetchers]

# 如需动态页面抓取（Playwright浏览器自动化）
pip install scrapling[playwright]
# 安装浏览器内核（首次使用需执行）
playwright install chromium
```

---

## 三、快速上手（两种使用方式）

### 方式 1：无代码命令行抓取

适合快速测试、无需复杂逻辑的场景：

bash

运行

```
# 1. 启动交互式抓取Shell（调试/测试用）
scrapling shell

# 2. 直接抓取URL并保存为文件（自动识别格式：txt/md/html）
# 抓取并保存为文本（提取<body>内所有文本）
scrapling extract https://example.com -o output.txt

# 抓取并保存为Markdown（结构化转换）
scrapling extract https://example.com -o output.md

# 抓取完整HTML（原始内容）
scrapling extract https://example.com -o output.html

# 3. 直接生成自适应选择器（输入URL和目标元素）
scrapling selector https://example.com
```

### 方式 2：Python 代码基础示例

#### 示例 1：静态页面抓取 + 解析

python

运行

```
from scrapling.fetchers import Fetcher
from scrapling import Selector

# 1. 发送请求（自动处理重定向/反爬）
response = Fetcher.get("https://example.com")
print(f"请求状态码: {response.status}")

# 2. 解析HTML内容
page = Selector(response.text)

# 3. 多种方式提取数据（自适应API）
# 方式1：CSS选择器（推荐）
title = page.css("h1::text").get()
links = page.css("a::attr(href)").getall()

# 方式2：XPath选择器
paragraph = page.xpath("//p[1]/text()").get()

# 方式3：类BeautifulSoup的find方法
meta = page.find("meta", attrs={"name": "description"})
description = meta.attrs.get("content")

print(f"页面标题: {title}")
print(f"页面描述: {description}")
print(f"链接数量: {len(links)}")
```

#### 示例 2：动态页面抓取（Playwright 模式）

适合处理 JavaScript 渲染的页面（如 SPA、动态加载内容）：

python

运行

```
from scrapling.fetchers import PlaywrightFetcher

# 初始化浏览器抓取器（无头模式，可配置代理/UA）
fetcher = PlaywrightFetcher(
    headless=True,  # 无头模式（不显示浏览器窗口）
    user_agent="Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36...",
    # 如需代理：proxy={"server": "http://127.0.0.1:7890"}
)

# 抓取动态页面（自动等待元素加载）
response = fetcher.get("https://spa-demo.com")
page = Selector(response.text)

# 提取动态渲染的内容
dynamic_content = page.css(".dynamic-item::text").getall()
print(f"动态加载内容: {dynamic_content}")

# 关闭浏览器（可选，自动回收资源）
fetcher.close()
```

---

## 四、核心功能详解

### 1. 自适应解析器（Selector）

这是 Scrapling 的核心，区别于传统解析库的关键特性：

python

运行

```
from scrapling import Selector

# 解析HTML
page = Selector(html_content)

# 自适应选择器：即使页面结构变化，仍能定位到目标元素
# 传统选择器：div.container > div.content > p.title
# Scrapling自适应选择器：自动学习元素特征，生成鲁棒性选择器
robust_selector = page.generate_selector(page.css("p.title").first())

# 后续页面更新后，直接使用自适应选择器定位
element = page.css(robust_selector).get()
```

### 2. 多种请求器（Fetchers）

表格

|请求器类型|适用场景|特点|
|---|---|---|
|`Fetcher`|静态页面、简单请求|轻量、快速，内置反爬绕过基础逻辑|
|`AsyncFetcher`|大规模并发抓取|异步非阻塞，支持批量请求（需 Python 3.10+）|
|`PlaywrightFetcher`|动态页面、SPA、复杂交互|模拟真实浏览器，支持点击 / 滚动 / 等待元素|

#### 异步并发请求示例：

python

运行

```
import asyncio
from scrapling.fetchers import AsyncFetcher

async def scrape_multiple(urls):
    # 批量异步请求（自动控制并发数，避免被封）
    responses = await AsyncFetcher.get_all(urls, concurrency=5)
    
    for url, response in zip(urls, responses):
        if response.status == 200:
            page = Selector(response.text)
            title = page.css("title::text").get()
            print(f"[{url}] 标题: {title}")

# 调用异步函数
urls = ["https://example.com/page1", "https://example.com/page2", "https://example.com/page3"]
asyncio.run(scrape_multiple(urls))
```

### 3. 反爬绕过能力

Scrapling 内置多种反爬处理逻辑，开箱即用：

- 自动处理 Cloudflare Turnstile 验证（需 Playwright 依赖）
- 动态 User-Agent 池、请求头伪装
- 自动重试与延迟控制
- 代理池集成（需手动配置）

示例：配置代理与重试

python

运行

```
from scrapling.fetchers import Fetcher

response = Fetcher.get(
    "https://anti-crawl-site.com",
    retries=3,  # 失败重试3次
    delay=(1, 3),  # 请求间随机延迟1-3秒
    headers={"Referer": "https://google.com"},  # 自定义请求头
    proxy={"http": "http://user:pass@proxy:port", "https": "https://user:pass@proxy:port"}
)
```

---

## 五、进阶使用：构建持久化爬虫

Scrapling 支持将自适应选择器持久化，后续页面更新时无需修改代码：

python

运行

```
from scrapling import Selector
import json

# 1. 首次抓取，生成自适应选择器并保存
page1 = Selector(response1.text)
title_selector = page1.generate_selector(page1.css("h1.title").first())
price_selector = page1.generate_selector(page1.css(".price::text").first())

# 保存选择器到文件
with open("selectors.json", "w") as f:
    json.dump({"title": title_selector, "price": price_selector}, f)

# 2. 后续抓取，直接加载选择器使用
with open("selectors.json", "r") as f:
    selectors = json.load(f)

page2 = Selector(response2.text)
title = page2.css(selectors["title"]).get()
price = page2.css(selectors["price"]).get()

print(f"商品标题: {title}, 价格: {price}")
```

---

## 六、常见问题与排错

1. **安装 Playwright 失败**：
    
    - 确保已安装依赖：`pip install scrapling[playwright]`
    - 执行`playwright install chromium`安装浏览器内核（需网络连接）
    
2. **动态页面抓取不到内容**：
    
    - 检查是否使用`PlaywrightFetcher`，而非基础`Fetcher`
    - 增加等待时间：`fetcher.get(url, wait_for_selector=".dynamic-content", timeout=10)`
    
3. **反爬拦截**：
    
    - 启用`PlaywrightFetcher`的`stealth=True`参数（启用反检测模式）
    - 配置代理池或调整请求频率
    

---

## 七、学习资源

- 官方文档：[scrapling.readthedocs.io](https://link.wtturl.cn/?target=https%3A%2F%2Fscrapling.readthedocs.io&scene=im&aid=497858&lang=zh)
- GitHub 仓库：[github.com/D4Vinci/Scrapling](https://link.wtturl.cn/?target=https%3A%2F%2Fgithub.com%2FD4Vinci%2FScrapling&scene=im&aid=497858&lang=zh)（含更多示例与更新日志）

需要我根据你的具体场景（比如静态页面 / 动态 SPA / 并发抓取），帮你写一段可直接运行的 Scrapling 代码模板吗？