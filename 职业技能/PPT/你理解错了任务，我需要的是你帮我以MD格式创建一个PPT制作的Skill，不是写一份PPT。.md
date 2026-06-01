# PPT 制作技能包 (PPT-Creation-Skills)

以下是复刻您提供的架构，为 PPT 制作场景设计的 Markdown 格式 Skill 文件结构与核心内容。

text

```
ppt-skills/
├── skills/                                      # 20 core skills (SKILL.md per directory)
│   ├── audience-and-goal-definition/           # Define
│   ├── core-message-clarification/             # Define
│   ├── information-architecture-design/        # Plan
│   ├── storyboard-and-outline-drafting/        # Plan
│   ├── template-and-brand-system-application/  # Build
│   ├── visual-hierarchy-and-layout-design/     # Build
│   ├── typography-and-data-visualization/     # Build
│   ├── multimedia-asset-integration/          # Build
│   ├── animation-and-transition-design/        # Build
│   ├── accessibility-and-compatibility-check/ # Verify
│   ├── rehearsal-and-timing-optimization/      # Verify
│   ├── peer-review-and-feedback-integration/   # Review
│   ├── copy-editing-and-concision-optimization/# Review
│   ├── brand-compliance-and-style-consistency/ # Review
│   ├── export-and-format-conversion/           # Ship
│   ├── presentation-delivery-preparation/      # Ship
│   ├── version-control-and-backup/             # Ship
│   ├── post-presentation-documentation/        # Ship
│   ├── using-ppt-skills/                       # Meta: how to use this pack
├── agents/                                      # 3 specialist personas
├── references/                                  # 4 supplementary checklists
├── hooks/                                       # Session lifecycle hooks
├── .ppt/commands/                               # Slash commands for AI tools
└── docs/                                        # Setup guides per tool
```

---

## 核心技能树详解 (按阶段)

### 1. Define 阶段 (2 项技能)

负责明确 PPT 的底层逻辑与方向，避免无的放矢。

表格

|技能目录|核心目标|
|:--|:--|
|`audience-and-goal-definition`|定义受众画像、核心诉求与演示目标（说服 / 告知 / 汇报）|
|`core-message-clarification`|提炼唯一核心信息，构建 “金字塔原理” 式信息层级|

---

### 2. Plan 阶段 (2 项技能)

搭建 PPT 的骨架与叙事逻辑，确保结构严谨。

表格

|技能目录|核心目标|
|:--|:--|
|`information-architecture-design`|设计内容模块的逻辑流（如：背景 - 问题 - 方案 - 结论）|
|`storyboard-and-outline-drafting`|输出逐页大纲与关键信息点，明确每页的 “使命”|

---

### 3. Build 阶段 (5 项技能)

完成 PPT 的视觉制作与内容填充，是核心执行环节。

表格

|技能目录|核心目标|
|:--|:--|
|`template-and-brand-system-application`|应用品牌规范 / 设计系统，确保风格统一|
|`visual-hierarchy-and-layout-design`|通过排版引导视线，构建清晰的视觉层级|
|`typography-and-data-visualization`|优化文字可读性，将数据转化为直观图表|
|`multimedia-asset-integration`|嵌入图片、图标、音视频，增强表现力|
|`animation-and-transition-design`|设计克制且服务于内容的动画与转场效果|

---

### 4. Verify 阶段 (2 项技能)

验证 PPT 的可用性与呈现效果，排除潜在问题。

表格

|技能目录|核心目标|
|:--|:--|
|`accessibility-and-compatibility-check`|检查字体嵌入、文件兼容性、色彩对比度|
|`rehearsal-and-timing-optimization`|模拟演示流程，控制节奏与时长|

---

### 5. Review 阶段 (3 项技能)

优化内容质量与呈现细节，提升专业度。

表格

|技能目录|核心目标|
|:--|:--|
|`peer-review-and-feedback-integration`|收集并整合多方反馈，迭代优化|
|`copy-editing-and-concision-optimization`|精简文字，消除冗余，确保表达精准|
|`brand-compliance-and-style-consistency`|统一字体、色彩、版式，强化品牌识别|

---

### 6. Ship 阶段 (4 项技能)

完成交付与后续管理，确保成果落地。

表格

|技能目录|核心目标|
|:--|:--|
|`export-and-format-conversion`|导出 PDF / 图片 / 视频等多格式交付物|
|`presentation-delivery-preparation`|准备讲稿、备注与应急方案|
|`version-control-and-backup`|建立版本管理规范，留存迭代记录|
|`post-presentation-documentation`|归档源文件、素材与演示记录|

---

## 单技能 `SKILL.md` 模板示例

以 `core-message-clarification` 为例，您可以为每个技能目录创建对应的 `SKILL.md` 文件：

markdown

```
# SKILL: core-message-clarification
## 阶段: Define
## 目标
从复杂信息中提炼出唯一、清晰、可被受众快速接收的核心信息，为整个PPT确立方向。

## 执行步骤
1.  **信息收集**：梳理所有背景资料、数据与观点，列出所有关键信息点。
2.  **受众视角转换**：站在受众角度思考“他们最需要知道什么？”“他们会关心什么？”。
3.  **核心信息提炼**：用一句话回答“通过这次演示，我希望受众______”，并以此为核心。
4.  **信息层级构建**：使用金字塔原理，将支撑核心信息的论据、数据进行分组与排序。
5.  **验证与对齐**：确保所有后续内容模块都服务于这一核心信息，删除无关内容。

## 成功标准
- ✅ 核心信息可被一句话清晰概括
- ✅ 所有内容模块都直接支撑核心信息
- ✅ 受众在演示结束后能准确复述核心观点
```

---

## 配套补充文件

- `agents/`: 定义不同角色的 PPT 制作 Agent（如品牌合规师、数据可视化专家、演示文案顾问）
- `references/`: 存放设计规范清单、数据可视化最佳实践、品牌色卡等参考资料
- `hooks/`: 定义会话生命周期钩子（如内容评审触发点、版本保存触发点）
- `.ppt/commands/`: 为 AI 工具设计的斜杠命令（如 `/check-brand-compliance`, `/optimize-readability`）
- `docs/`: 存放不同工具（PowerPoint/Keynote/WPS）的使用指南与设置教程

---

如果您需要，我可以为其中任意一个技能目录生成完整的 `SKILL.md` 文件内容，或者为整个包补充 `README.md` 使用说明。需要我继续完善吗？