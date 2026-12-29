---
name: "AI 对话与智能体 UI 组件套件"
name_en: "AI Chat & Agent UI Kit"
rounded: "full"
colors:
  porcelain_workspace: "#F8FAFC"
  obsidian_terminal: "#090D14"
  graphite_text: "#0F172A"
  agent_emerald: "#10B981"
  reasoning_violet: "#6366F1"
  diff_rose: "#F43F5E"
typography:
  display: { family: "Inter", weights: [600, 700] }
  body: { family: "Inter", weights: [400, 500] }
  mono: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "24px 双栏网格间距与 20px 消息卡片内边距。"
radius: "组件卡片圆角 16px，输入编写器与代码块圆角 12px，模型/引用胶囊圆角 999px。"
---

# AI 对话与智能体 UI 组件套件 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **瓷白工作台** `#F8FAFC` — 浅色模式 AI 工作区画布背景
- **曜黑终端** `#090D14` — 暗黑模式 AI 工作区画布背景
- **石墨深灰** `#0F172A` — Markdown 正文与主标题文字色
- **智能体翠绿** `#10B981` — 工具调用成功、Diff 新增行与运行中状态
- **推理靛紫** `#6366F1` — 思考过程胶囊与引用来源徽章
- **差异玫瑰红** `#F43F5E` — 代码 Diff 删除行高亮色

## 字体排版
- **展示标题** — Inter（OFL），字重 600/700。请自托管字体文件。
- **正文内容** — Inter（OFL），字重 400/500。请自托管字体文件。
- **等宽数据** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：24px 双栏网格间距与 20px 消息卡片内边距。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：纯粹利落的代码块、语义状态徽章、Diff 边栏标尺与微型图表；零外部图片。

## 形状与圆角
- 圆角规范：组件卡片圆角 16px，输入编写器与代码块圆角 12px，模型/引用胶囊圆角 999px。（规范档位：`full`）

## 动效语言
- 丝滑的 Token 流式逐字显现，以及活跃工具调用步骤的微弱呼吸脉冲
- 推理链路与 JSON 载荷折叠面板的利落高度展开动效

## 品牌语气
沉静、超高可读性的 AI 工作台设计：纤细发丝级边框、克制单色画布与翠绿/靛蓝语义状态指示点。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/ai-chat-agent-ui-kit · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
