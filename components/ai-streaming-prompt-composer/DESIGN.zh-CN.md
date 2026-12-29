---
name: "AI 流式提示词输入器"
name_en: "AI Streaming Prompt Composer"
rounded: "full"
colors:
  midnight_canvas: "#080B14"
  electric_mint: "#14F195"
  signal_coral: "#FF6B4A"
  cobalt_mist: "#3B82F6"
  studio_paper: "#F3F5F9"
  cloud_ice: "#F1F5F9"
  steel_muted: "#94A3B8"
typography:
  display_studio_headers: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  composer_input_streaming_prose: { family: "Inter", weights: [400, 500, 600] }
  code_blocks_telemetry_shortcuts: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "首屏优先的聚焦工作台节奏（min-h-dvh 纵向弹性布局，桌面端外边距 24px，390px 移动端 16px，56px 紧凑顶栏，最大宽度 max-w-[680px] 的居中原子输入器舞台留有充裕上下呼吸感，以及最大宽度 max-w-[740px] 的紧凑悬浮控制坞）。"
radius: "主输入器外壳圆角 24px（rounded-3xl），流式回复预览卡片圆角 20px，附件芯片与模型选择胶囊圆角 9999px 全胶囊，悬浮模型菜单 16px，底部代码抽屉顶部圆角 24px。"
---

# AI 流式提示词输入器 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **午夜画布** `#080B14` — 深色工作台主画布与氛围渐变底层底色
- **电光薄荷** `#14F195` — 主高光强调色，用于活跃流式光标、聚焦边缘光晕与实时吞吐遥测
- **信号珊瑚** `#FF6B4A` — 辅助暖色点缀，用于语音录制脉冲点、波形峰值条与停止生成阻尼反馈
- **钴蓝薄雾** `#3B82F6` — 环境氛围辅助光晕与代码语法关键字着色
- **画廊素纸** `#F3F5F9` — 浅色工作台画布底色，搭配高对比石墨深灰文字（#0F172A）
- **云冰白** `#F1F5F9` — 深色与渐变背景上的主高对比正文文字色
- **钢灰柔调** `#94A3B8` — 辅助微标签、Token 计数器与低调快捷键提示

## 字体排版
- **展示与工作台标题** — Plus Jakarta Sans（OFL），字重 500/600/700。请自托管字体文件。
- **输入框与流式回复正文** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **代码块、遥测指标与快捷键** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：首屏优先的聚焦工作台节奏（min-h-dvh 纵向弹性布局，桌面端外边距 24px，390px 移动端 16px，56px 紧凑顶栏，最大宽度 max-w-[680px] 的居中原子输入器舞台留有充裕上下呼吸感，以及最大宽度 max-w-[740px] 的紧凑悬浮控制坞）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 代码绘制的矢量与 Canvas 工作台视觉：几何 [BRAND] 棱镜标志 SVG、图片附件芯片内嵌的微型矢量架构缩略图、32 条动态语音波形可视化、环境光晕与自定义语法高亮代码视图。零外部图片或位图下载。

## 形状与圆角
- 圆角规范：主输入器外壳圆角 24px（rounded-3xl），流式回复预览卡片圆角 20px，附件芯片与模型选择胶囊圆角 9999px 全胶囊，悬浮模型菜单 16px，底部代码抽屉顶部圆角 24px。（规范档位：`full`）

## 动效语言
- 具备触感阻尼的 Cmd+Enter / Ctrl+Enter 提交物理反馈：按下时外框执行细腻的 0.992 弹簧按压微缩并触发一次电光薄荷边框流光扫描，同时发送图标顺滑形变为旋转的停止生成按钮。
- 流畅的逐 Token 客户端模拟流式节奏，由流式速率属性（20–140 tok/s）实时调控并加入轻微自然停顿抖动，配备电光薄荷块状光标与弹簧展开收起的推理轨迹折叠面板。
- 采用 Framer Motion layout 动画的形变模型选择胶囊，切换模型时胶囊宽度、状态圆点色彩与浮层开关自然流畅过渡，零布局跳变。
- 开启模拟语音采集时，32 条程序化 SVG/Canvas 语音波形条通过 requestAnimationFrame 谐波合成平滑律动，提交转写文本时无缝切回输入态。
- 可选细腻的 Web Audio API 代码合成机械音效（Cmd+Enter 键帽阻尼音、流式完成轻柔提示音、预设切换清脆滴答），严格在用户手势后初始化并在顶栏提供醒目静音开关，全面遵守 prefers-reduced-motion。

## 品牌语气
精密 AI 硬件与触感仪表工作台质感——利落、灵敏、通透、克制纯粹。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/ai-streaming-prompt-composer · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
