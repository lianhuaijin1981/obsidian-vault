Stable Diffusion（ComfyUI）的高频场景，给你提炼一套通用模板。

---

## 一、图里的提示词提取

第一张图里 `Text Multiline` 节点的提示词（中文原文 + 英文翻译）：

> 中文：中国女子，在繁华喧嚣的都市街头，一位高级飒爽的黑色酷女孩，她坐在一辆酷炫的黑色摩托车上，她身着一身酷炫的皮衣夹克和同为黑色的黑色皮裤，在她的皮衣夹克上，天然的扣和纽扣为她的整体造型加分，她的身上穿着一双红色的高帮皮靴，高帮皮靴上有着亮眼的装饰扣，她的头发是利落的短发，利落的短发让她看起来非常的干练，她的脸上带着一丝邪魅的笑容，她和她的黑色的座驾 —— 摩托车，在繁华喧嚣的都市街头，构成了一道靓丽的风景线，与天空的云霞共舞，她的嘴角交换着一丝狂野的邪魅，发丝有些内卷，放肆不羁。
> 
> 英文（模型接收的提示词）：On the bustling streets of the city, a striking and stylish Chinese woman sits astride a sleek black motorcycle. She wears a cool black leather jacket and matching black leather pants, with natural buttons and snaps adding to her overall look. On her feet are a pair of bright red high-top leather boots with eye-catching decorative buckles. Her hair is a neat short cut, making her look very capable. There is a hint of wild charm in her smile. She and her black steed—the motorcycle—form a beautiful landscape on the bustling city street, dancing with the clouds in the sky. A hint of wild seduction plays at the corner of her mouth, her hair slightly curled, bold and uninhibited.

---

## 二、Stable Diffusion 高频场景通用提示词模板

我按最常用的 5 类场景整理，可直接套用：

### 1️⃣ 人像写真 / 街拍（你截图里的场景）

**通用模板：**

plaintext

```
[主体描述]，[场景/环境]，[穿搭/造型细节]，[氛围/光影]，[画质/风格词]
```

**示例（对应你图里的风格）：**

plaintext

```
飒爽酷感中国女生，利落短发，皮衣夹克+皮裤，红色高帮皮靴，坐在黑色摩托车上，都市街头夜景，霓虹灯光，氛围感，邪魅笑容，发丝微卷，放肆不羁，8k，超写实，电影感，光影真实，细节丰富，人像摄影，高对比度
```

---

### 2️⃣ 风景 / 城市 / 建筑

**通用模板：**

plaintext

```
[地点/场景]，[时间/天气]，[构图/视角]，[氛围/细节]，[画质/风格词]
```

**示例：**

plaintext

```
繁华都市夜景，摩天大楼林立，霓虹灯光璀璨，车水马龙，广角镜头，电影感，城市天际线，暖色调光影，高动态范围，8k，超高清，风光摄影，写实风格
```

---

### 3️⃣ 二次元 / 动漫插画

**通用模板：**

plaintext

```
[角色/人物]，[场景/动作]，[画风/色彩]，[细节/光影]，[画质/风格词]
```

**示例：**

plaintext

```
二次元少女，双马尾，JK制服，站在樱花树下，花瓣飘落，日系插画，清新色调，软萌风格，细节丰富，线稿干净，光影柔和，4k，高清，动漫渲染，赛璐璐风格
```

---

### 4️⃣ 产品 / 电商 / 静物

**通用模板：**

plaintext

```
[产品名称]，[场景/背景]，[材质/细节]，[光影/构图]，[画质/风格词]
```

**示例：**

plaintext

```
黑色皮夹克，模特上身展示，简约背景，皮革纹理清晰，光影柔和，商业摄影，电商主图，8k，超写实，高细节，质感突出，专业布光
```

---

### 5️⃣ 概念 / 科幻 / 奇幻场景

**通用模板：**

plaintext

```
[核心元素]，[世界观/设定]，[氛围/光影]，[构图/视角]，[画质/风格词]
```

**示例：**

plaintext

```
赛博朋克都市，未来科技感高楼，霓虹灯光，雨夜，全息投影广告，无人机穿梭，广角镜头，电影感，高对比度，8k，超高清，科幻插画，氛围拉满，细节丰富
```

---

## 三、反向提示词（Negative Prompt，高频通用）

所有场景通用的负面词，直接复制即可：

plaintext

```
low quality, blurry, pixelated, ugly, deformed, disfigured, extra limbs, missing limbs, bad anatomy, watermark, text, signature, cropped, jpeg artifacts, mutated, poorly drawn, bad proportions
```

（中文含义：低质量、模糊、像素化、丑陋、畸形、毁容、多余肢体、缺失肢体、解剖错误、水印、文字、签名、裁剪、JPEG 伪影、突变、画得差、比例失调）

---

## 四、图里的 ComfyUI 节点拆解（补充）

你截图里的核心节点，对应提示词工作流：

1. `Text Multiline`：输入原始中文提示词
2. `Runninghub Translator`：把中文翻译成英文（`advanced_force_english` 强制英文）
3. `CLIP Text Encode`：把英文提示词转成模型能理解的向量
4. `ConditioningZeroOut`：控制负面提示词 / 权重
5. `KSampler`：按提示词采样生成图像
6. `VAE Decode`：把潜空间数据解码成最终图片

---

需要我把这些模板，按你常做的「酷飒人像」场景，再帮你优化成一套可直接复制的「正向 + 反向」完整提示词吗？