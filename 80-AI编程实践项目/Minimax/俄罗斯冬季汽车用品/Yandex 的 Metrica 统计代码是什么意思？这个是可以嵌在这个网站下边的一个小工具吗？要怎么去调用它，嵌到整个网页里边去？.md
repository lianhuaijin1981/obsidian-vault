### 一、先搞懂：Yandex Metrica 是什么

- **Yandex Metrica = 俄罗斯版 Google Analytics**，Yandex 官方免费网站统计工具
- 作用：统计流量、来源、用户行为、转化；还能看**会话回放、热图、表单分析**
- 俄罗斯独立站几乎必装，用来做 Yandex SEO / 广告效果追踪
- 代码是一段**JS 脚本 + noscript 备用**，嵌在网页里，用户访问时自动上报数据

---

### 二、Metrica 代码长什么样（示例）

html

预览

```
<!-- Yandex.Metrika counter -->
<script type="text/javascript" >
   (function(m,e,t,r,i,k,a){m[i]=m[i]||function(){(m[i].a=m[i].a||[]).push(arguments)};
   m[i].l=1*new Date();k=e.createElement(t),a=e.getElementsByTagName(t)[0];k.async=1;k.src=r;
   a.parentNode.insertBefore(k,a)})
   (window, document, "script", "https://mc.yandex.ru/metrika/tag.js", "ym");

   ym(12345678, "init", {
        clickmap:true,
        trackLinks:true,
        accurateTrackBounce:true,
        webvisor:true
   });
</script>
<noscript><div><img src="https://mc.yandex.ru/watch/12345678" style="position:absolute; left:-9999px;" alt="" /></div></noscript>
<!-- /Yandex.Metrika counter -->
```

- `12345678` 是你的**计数器 ID**，每个站唯一

---

### 三、怎么获取代码（5 步）

1. 打开：**[metrica.yandex.com](https://metrica.yandex.com)**（用 Yandex 账号登录）
2. 点 **Add tag / 添加标签**
3. 填：网站名称、域名、时区
4. 开启：**Webvisor（会话回放）、点击图、表单分析**
5. 复制生成的**完整代码段**（含 script+noscript）

---

### 四、怎么嵌入到独立站（3 种常用方法）

#### 方法 1：手动嵌 HTML（最稳）

- 把代码**放在所有页面的 `<head>` 末尾** 或 **`<body>` 开头**
- 全站统一：放在**header 模板 / 全局布局**里，一次生效所有页面
- 示例：

html

预览

```
<head>
  <meta charset="UTF-8">
  <title>...</title>
  <!-- 其他meta/link -->
  <!-- 这里放Yandex Metrica代码 -->
</head>
```

#### 方法 2：CMS 插件（Shopify/WooCommerce/WordPress）

- WordPress：搜 **Yandex.Metrica** 官方插件，安装后填计数器 ID 即可
- Shopify：主题编辑 → 打开 `theme.liquid` → 粘贴到 `<head>` 或 `<body>`
- WooCommerce：用插件或编辑主题 `header.php`

#### 方法 3：用 Tag Manager（推荐）

- Google Tag Manager：新建 **Custom HTML** 标签，粘贴代码，触发选 **All Pages**
- 好处：不用改网站源码，后续改统计设置更方便

---

### 五、关键注意事项

- **必须全站嵌入**：缺页会导致数据不全
- 位置：**`<head>` 优先**，加载更早、统计更准
- 不要改代码：只改计数器 ID，其他保留原样
- 验证：安装后在 Metrica 后台看**实时访问**，有数据即成功

---

### 六、怎么判断竞品站装了 Metrica

- 右键查看网页源码 → 搜 `mc.yandex.ru` 或 `ym(`
- 看到类似上面的代码段 → 就是装了 Metrica（专门做 Yandex 的站）

---

### 七、给你的冬季车品独立站建议

- 做俄罗斯市场：**必装 Metrica**，配合 Yandex SEO/Direct 广告
- 代码放全局 header，全站生效
- 开启 Webvisor，看用户怎么浏览你的冬季车品页面

需要我给你做一份「Metrica 安装 + 验证 + 基础配置」的极简操作清单，你照着一步步做就行？我给你做一份**超极简、一步一步照着做就能完成**的

《Yandex Metrica 安装 + 嵌入独立站全套手册》

你不用懂代码，直接照抄照贴。

---

# 一、先搞懂：这东西是干嘛的？

- **Yandex Metrica = 俄罗斯版 Google 统计**
- 装了它：
    
    1. Yandex 会收录、信任你的网站
    2. 能看：谁来了、从哪来、看了什么、买没买
    3. 做俄罗斯独立站**必须装**，不装很难有排名
    

---

# 二、5 分钟注册 + 获取代码（照着点）

1. 打开官网
    
    [metrica.yandex.com](https://metrica.yandex.com)
2. 用 **Yandex 账号**登录（没有就注册一个）
3. 点击 **Добавить счетчик（添加计数器）**
4. 填写信息：
    
    - 网站名称：随便写
    - 网站地址：你的独立站域名
    - 时区：**莫斯科（GMT+3）**
    
5. 勾选这些功能（必须全勾）
    
    - Вебвизор (会话回放)
    - Карта кликов (点击热图)
    - Отслеживание форм (表单追踪)
    
6. 点 **Создать（创建）**
7. 直接复制 **一整段代码**（从 全部）

你会拿到一段类似这样的代码：

html

预览

```
<!-- Yandex.Metrika counter -->
<script type="text/javascript" >
...（一大段代码）...
</script>
<noscript><div><img src="https://mc.yandex.ru/watch/数字ID" style="position:absolute; left:-9999px;" alt="" /></div></noscript>
<!-- /Yandex.Metrika counter -->
```

---

# 三、最关键：怎么嵌到你的独立站？

## 通用规则（所有独立站都一样）

**把代码粘贴到：所有页面的 <head> 最底部**

一次粘贴，全站生效。

---

## 1）如果你用 Shopify（最常见）

1. 后台 → Online Store → Themes → Actions → Edit code
2. 找到文件：**theme.liquid**
3. 找到代码：
    
    plaintext
    
    ```
    </head>
    ```
    
4. **在 </head> 上面** 粘贴你复制的 Metrica 代码
5. 保存 → 完成

---

## 2）如果你用 WordPress / WooCommerce

### 最简单方法：

安装插件：**Yandex.Metrica by Yandex**

激活 → 填你的 **计数器 ID**（代码里的数字）→ 自动安装完成。

### 手动方法：

Appearance → Theme File Editor → **header.php**

找到 `</head>` → 上面贴代码 → 保存。

---

## 3）如果你用其他独立站（Shopyy/Shopline/ 自研）

找这两个位置之一：

- **全局头部代码 / Header code**
- **第三方统计代码 / Analytics code**
    
    直接粘贴 → 保存 → 完成。

---

# 四、30 秒检查：装对了没有？

1. 打开你的网站
2. 右键 → **查看网页源代码**
3. 按 Ctrl+F 搜索：
    
    plaintext
    
    ```
    mc.yandex.ru
    ```
    
4. **能搜到 = 安装成功**

---

# 五、安装完以后做什么？

回到 [metrica.yandex.com](https://metrica.yandex.com)

看左边：

- **Отчеты** 看流量
- **Вебвизор** 看用户怎么浏览你的页面
- **Карта кликов** 看用户点哪里

这些数据就是你**优化俄罗斯独立站**的核心依据。

---

# 六、我再给你一句最直白总结

**做俄罗斯市场 = 必须装 Yandex Metrica

装法 = 把代码贴到全站 <head> 里

装完 = Yandex 认识你、信任你、愿意给你流量**

---

如果你告诉我：

**你用的是什么建站工具？**（Shopify / WordPress / 其他）

我可以直接给你**对应平台的 100% 精准图文版步骤**，你照着点就行。