---
name: "移动端悬浮 AI 语音光球交互栏"
name_en: "Mobile Floating AI Assistant Orb Bar"
rounded: "full"
colors:
  obsidian_stage: "#090A0E"
  deep_glass_chassis: "#111520"
  elevated_chip_slate: "#1A2030"
  specular_rim: "#2A344B"
  iridescent_cyan: "#38E8FF"
  luminous_violet: "#8B5CF6"
  aurora_magenta: "#F472B6"
  mint_signal: "#34D399"
  frost_white: "#F8FAFC"
  muted_mist: "#94A3B8"
typography:
  streaming_transcript_chip_labels_assistant_ui: { family: "Plus Jakarta Sans Variable", weights: [400, 500, 600, 700] }
  audio_telemetry_readouts_latency_badge_code_drawer: { family: "JetBrains Mono Variable", weights: [400, 500, 600] }
spacing: "全视口居中弹性陈列舞台（min-h-[100dvh]，390px 移动端 px-4 py-6，1440px 桌面端 p-8），严格 0px 水平溢出。独立助手组件限宽 max-w-[404px] w-full，卡片内边距 18px，胶囊声波栏高 64px，建议芯片高 36px，主光球与核心操作按钮触控热区不小于 44px。"
radius: "展开态转写面板 28px（rounded-[28px]），变形声波栏全胶囊圆角（9999px），紧凑悬浮光球正圆（9999px），建议芯片全胶囊圆角（9999px），角落 Controls/Code 胶囊全胶囊圆角（9999px）。"
---

# 移动端悬浮 AI 语音光球交互栏 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **曜石舞台黑** `#090A0E` — 纯净零装饰暗黑陈列舞台背景
- **深海磨砂玻璃** `#111520` — 展开态助手面板与磨砂声波栏主体底色
- **浮起芯片岩灰** `#1A2030` — 快捷建议芯片与内联键盘输入框底面
- **镜面高光描边** `#2A344B` — 1px 炫光玻璃外框与细微内缘高光
- **虹彩电光青** `#38E8FF` — 核心等离子光球光带、活跃声波峰值与实时脉动指示
- **幻光星云紫** `#8B5CF6` — 次级虹彩网格核心与中频均衡器渐变色
- **极光洋红** `#F472B6` — 呼吸光球边缘的暖色色散折射高光
- **薄荷就绪绿** `#34D399` — 回复就绪状态圆点与复制成功确认微光
- **霜雪纯白** `#F8FAFC` — 流式转写正文、主操作图标与核心指标高亮文字
- **轻雾静灰** `#94A3B8` — 次级状态标签、建议芯片静息文字与输入框占位符

## 字体排版
- **流式转写、建议芯片与助手界面** — Plus Jakarta Sans Variable（OFL），字重 400/500/600/700。请自托管字体文件。
- **音频遥测读数、延迟徽标与代码抽屉** — JetBrains Mono Variable（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全视口居中弹性陈列舞台（min-h-[100dvh]，390px 移动端 px-4 py-6，1440px 桌面端 p-8），严格 0px 水平溢出。独立助手组件限宽 max-w-[404px] w-full，卡片内边距 18px，胶囊声波栏高 64px，建议芯片高 36px，主光球与核心操作按钮触控热区不小于 44px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的暗黑光学玻璃与程序化炫光等离子球体，采用 HTML Canvas/CSS 锥形渐变、细腻镜面边缘阴影、动态 SVG/CSS 声波均衡条与 Lucide 矢量图标。零位图与零外部文件。

## 形状与圆角
- 圆角规范：展开态转写面板 28px（rounded-[28px]），变形声波栏全胶囊圆角（9999px），紧凑悬浮光球正圆（9999px），建议芯片全胶囊圆角（9999px），角落 Controls/Code 胶囊全胶囊圆角（9999px）。（规范档位：`full`）

## 动效语言
- 虹彩光球通过 HTML Canvas（或 GPU 合成模糊渐变层）渲染多层旋转等离子光带，静息态以 0.28Hz 柔和呼吸，进入活跃聆听模式后平滑加速至 0.85Hz 并伴随细腻径向脉冲
- 点击光球时通过 Motion 布局弹簧（stiffness 380、damping 30、mass 0.8）在 72px 紧凑悬浮光球胶囊与 404px 全宽活跃声波栏之间丝滑变形
- 18 根对称竖向声波均衡条在聆听模式下以多正弦有机振幅包络实现 60fps 流畅律动，思考阶段收缩为舒缓波纹涟漪，回复完成后自然回落静息
- 模拟语音转写与助手回复以 48ms 间隔逐词流式输出并配柔和电光青光标淡闪，建议芯片以 40ms 阶梯依次错峰入场
- 全部动效严格遵循 prefers-reduced-motion，在减弱动效偏好下暂停光球旋转与声波振荡，同时保留干脆利落的即时状态切换

## 品牌语气
炫光通透、克制沉静、触感灵敏、响应果断、零冗余干扰。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/mobile-floating-ai-assistant-orb-bar · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
