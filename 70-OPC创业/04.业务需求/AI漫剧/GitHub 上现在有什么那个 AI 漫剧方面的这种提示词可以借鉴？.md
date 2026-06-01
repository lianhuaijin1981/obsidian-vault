下面给你一批 **GitHub 上可直接借鉴的 AI 漫剧 / 短剧提示词类开源项目**，含仓库地址、核心亮点与可抄的提示词模板，优先覆盖 **角色一致性、分镜叙事、漫剧风格、Seedance 2.0 适配**。

---

### 一、全链路漫剧工具（自带成熟提示词模板）

#### 1. **moyin-creator（魔因漫创）**

- 地址：[https://github.com/memecalculate/moyin-creator](https://github.com/memecalculate/moyin-creator)
- 亮点：工业级漫剧流水线，内置**剧本 / 角色 / 场景 / 分镜 / 视频**全套提示词模板；**6 层身份锚点**保证角色不崩脸；适配 Seedance 2.0。
- 可借鉴：角色四视图提示词、分镜镜头语言模板、情绪与运镜绑定规则。

#### 2. **AIComicBuilder**

- 地址：[https://github.com/twwch/AIComicBuilder](https://github.com/twwch/AIComicBuilder)
- 亮点：剧本导入→角色提取→分镜拆解→首尾帧→视频；**12 个提示词插槽**可自定义；支持 Veo/Seedance。
- 可借鉴：剧本转分镜的**结构化提示词**、角色一致性描述模板、首尾帧过渡提示词。

#### 3. **wind-comic**

- 地址：[https://github.com/ChrisChen667788/wind-comic](https://github.com/ChrisChen667788/wind-comic)
- 亮点：一句话生成完整短剧（剧本 + 分镜 + 配音 + 成片）；**多智能体分工**；中英双语；内置漫剧风格提示词库。
    
    ![](data:image/svg+xml,%3csvg%20xmlns=%27http://www.w3.org/2000/svg%27%20version=%271.1%27%20width=%27256%27%20height=%27192%27/%3e)![image](https://p26-flow-imagex-sign.byteimg.com/isp-i18n-media/image/31b478758763bdca6e37bc7f628c0816~tplv-be4g95zd3a-448x448.jpeg?lk3s=8e244e95&rcl=202605021412404710D8C165AE9E8040EC&rrcfp=b2576990&x-expires=1785478364&x-signature=RgFOezlWfzW8w5lv6pk92VIIc28%3D)
    

#### 4. **anime-ai-studio**

- 地址：[https://github.com/xiaoliangliang/anime-ai-studio](https://github.com/xiaoliangliang/anime-ai-studio)
- 亮点：创意→剧本→分镜→角色 / 场景提示词→关键帧→视频；**无限画布**管理流程；二次元漫剧风格优化。

---

### 二、专用提示词模板库（直接复制即用）

#### 1. **awesome-seedance-prompts（漫剧分镜脚本库）**

- 地址：[https://github.com/marsoyang1/awesome-seedance-prompts](https://github.com/marsoyang1/awesome-seedance-prompts)
- 亮点：**20 + 漫剧模板**（武侠 / 仙侠 / 科幻 / 都市）；含**分镜表 + 镜头描述 + 台词 + 音效**；可直接套用。
- 示例（仙侠打斗）：

plaintext

```
[00:00-00:03] 大远景，混沌虚空，韩立（青灰道袍）持剑对冲王林（白发黑袍），气场龟裂虚空
[00:03-00:06] 中景对峙，剑指对方，眼神凌厉，衣袍迎风猎猎
[00:06-00:12] 特写+慢放，剑招碰撞，金光与黑气交织，空间扭曲
```

#### 2. **make-prompt-seedance2（结构化提示词模板）**

- 地址：[https://github.com/liangdabiao/make-prompt-seedance2](https://github.com/liangdabiao/make-prompt-seedance2)
- 亮点：**漫剧专用结构**：风格 + 时长 + 分镜时段 + 画面 + 台词 + 音效 + 参考；角色动作 / 对话 / 打斗模板齐全。
- 万能模板：

plaintext

```
【风格】二次元漫剧/武侠/科幻，Cel-Shaded，清晰线稿，高饱和色彩
【时长】12-15秒
0-3s：全景慢推，[场景]，[角色A]登场，逆光，披风飘动
3-6s：中景对话，[角色A]严肃：“台词”，镜头微摇
6-10s：动作特写，[打斗/施法]，光效，速度线
10-15s：定格pose，全景拉远，渐暗
【音效】环境音+打斗音效+情绪配乐
【禁止】无文字/水印
```

#### 3. **Seedance2.0-ShotDesign-Skills（镜头设计词库）**

- 地址：[https://github.com/woodfantasy/Seedance2.0-ShotDesign-Skills](https://github.com/woodfantasy/Seedance2.0-ShotDesign-Skills)
- 亮点：**漫剧分镜镜头词**（全景 / 中景 / 特写 / 过肩 / 仰拍）；**光影 + 运镜 + 叙事动机**组合；二次元 / 古风 / 科幻场景专用。
- 示例（浪漫对视镜）：

plaintext

```
双人过肩正反打，背景光斑虚化，每3秒插0.5秒樱花特写，12秒；柔光，浅景深，Anime散景
```

#### 4. **seedance-prompt-documentation（官方风格库）**

- 地址：[https://github.com/Alice-creator-tech/seedance-prompt-documentation](https://github.com/Alice-creator-tech/seedance-prompt-documentation)
- 亮点：Seedance 2.0 官方推荐漫剧提示词；**武侠 / 古风 / 都市**风格；支持**参考图 / 视频**绑定风格。

---

### 三、角色一致性专用项目（解决 “变脸” 痛点）

#### 1. **waoowaoo（网文转短剧）**

- 地址：[https://github.com/saturndec/waoowaoo](https://github.com/saturndec/waoowaoo)
- 亮点：**角色档案 + 一致性锚点**；从小说提取角色并生成**固定视觉描述**；跨镜头 / 场景保持一致。

#### 2. **aimangastudio（漫画角色工具）**

- 地址：[https://github.com/morsoli/aimangastudio](https://github.com/morsoli/aimangastudio)
- 亮点：角色设定 + 四视图生成 + 风格统一；**漫剧角色提示词模板**（发型 / 服饰 / 五官 / 气质）。
    
    ![](data:image/svg+xml,%3csvg%20xmlns=%27http://www.w3.org/2000/svg%27%20version=%271.1%27%20width=%27256%27%20height=%27192%27/%3e)![image](https://p26-flow-imagex-sign.byteimg.com/isp-i18n-media/image/34a1206b75ef2b420ccc72b89b76eaf5~tplv-be4g95zd3a-448x448.jpeg?lk3s=8e244e95&rcl=202605021412404710D8C165AE9E8040EC&rrcfp=b2576990&x-expires=1785478364&x-signature=DmP5DOL44ddeu8xZv%2FsXcwF9CKA%3D)
    

---

### 四、直接可用的漫剧提示词（精简版）

#### 1. 角色基础提示词（防崩脸）

plaintext

```
二次元漫剧风格，18岁少女，黑长直，齐刘海，大眼睛，清冷气质，白色旗袍，金边刺绣，身材纤细，正面+侧面+背面四视图，线稿清晰，色彩柔和，无变形
```

#### 2. 分镜叙事提示词（15 秒短剧）

plaintext

```
15秒古风漫剧，Cel-Shaded，电影感
0-3s：全景，江南水乡，烟雨朦胧，乌篷船划过，镜头缓推
3-6s：中景，船头白衣男子，侧脸忧郁，雨打油纸伞
6-10s：特写，指尖轻触水面，涟漪扩散，泪光闪烁
10-15s：远景，船渐远，背影融入烟雨，渐暗
音效：雨声+轻柔古筝
```

---

### 五、使用建议

1. 优先 Fork **moyin-creator** 或 **AIComicBuilder**，直接用内置模板。
2. 提示词复用：复制 **awesome-seedance-prompts** 的分镜结构，替换角色 / 场景细节。
3. 角色一致性：参考 **waoowaoo** 的角色档案机制，固定角色描述。

需要我把这些项目的核心提示词整理成一份可直接复制的模板清单吗？