---
name: "爆款聊天气泡输入故事动效"
name_en: "Viral Chat Bubble Typing Story FX"
rounded: "full"
colors:
  pearl_mist_studio: "#EEF3FB"
  frosted_porcelain_bubble: "#FFFFFF"
  electric_cobalt_glass: "#2563EB"
  tangerine_coral_pop: "#F97316"
  mint_signal_active: "#10B981"
  deep_ink_slate: "#0F172A"
  muted_whisper_gray: "#64748B"
  midnight_smoked_glass: "#090D16"
typography:
  thread_header_title_speaker_monograms_reaction_counts: { family: "Plus Jakarta Sans Variable", weights: [600, 700] }
  incoming_outgoing_chat_bubble_message_copy_controls_ui: { family: "Inter Variable", weights: [400, 500, 600] }
  live_status_tags_read_metadata_timecode_code_export: { family: "JetBrains Mono Variable", weights: [500, 600] }
spacing: "全视口锁定零滚动影棚画布（`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-4 pb-20 sm:p-8 sm:pb-24`），确保右下角控制胶囊始终稳居外侧空白区且绝不触碰 16:9 / 9:16 画布边框。16:9 模式悬浮居中玻璃会话容器（约 66% 宽 × 84% 高、18px 气泡间距）；9:16 竖屏以 7% 左右留白舒适排布顶栏、4 条清晰气泡（390px 视口正文 `>= 13.5 CSS px`）与底部三点跳动输入中胶囊，零裁切。"
radius: "悬浮磨砂玻璃会话容器 24px，雕塑感药丸气泡 20px 配 6px 方向尾角，三点输入胶囊与回应徽章 9999px 全圆角，右下角胶囊 9999px，弹出抽屉 16px。"
---

# 爆款聊天气泡输入故事动效 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **珍珠晨雾影棚** `#EEF3FB` — 默认浅色玻璃零边框舞台底色，辅以柔和钴蓝与珊瑚橘环境极光光晕
- **磨砂瓷白气泡** `#FFFFFF` — 半透明清透白色收件消息气泡与输入中胶囊，配柔和投影与清晰 1px 玻璃高光边
- **电光钴蓝玻璃** `#2563EB` — 默认 [ACCENT_COLOR]，鲜明通透的发件消息气泡底色，叠加顶部光泽渐变与高对比纯白字色
- **橘红珊瑚点睛** `#F97316` — 活泼温暖的第二核心强调色，用于 [SPEAKER_A] 几何头像环与矢量火焰回应徽章
- **薄荷活跃信号** `#10B981` — 会话在线状态光点、正向指标点缀以及星芒回应徽章高光
- **深邃墨岩灰** `#0F172A` — 浅色玻璃气泡内与顶栏标题的高对比度易读正文墨色
- **轻语雾灰** `#64748B` — 说话人姓名、中性状态标签（「已送达」/「已读」，绝无公历日期）与输入中跳动圆点
- **午夜烟熏玻璃** `#090D16` — 可选深色玻璃影棚舞台底色，衬托烟熏半透收件气泡（#151E30）与通透钴蓝发件气泡

## 字体排版
- **会话顶栏标题、说话人字母徽章与回应计数** — Plus Jakarta Sans Variable（OFL），字重 600/700。请自托管字体文件。
- **收发聊天气泡消息正文与控制面板界面** — Inter Variable（OFL），字重 400/500/600。请自托管字体文件。
- **在线状态标签、已读回执元信息、时间码与代码导出** — JetBrains Mono Variable（OFL），字重 500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全视口锁定零滚动影棚画布（`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-4 pb-20 sm:p-8 sm:pb-24`），确保右下角控制胶囊始终稳居外侧空白区且绝不触碰 16:9 / 9:16 画布边框。16:9 模式悬浮居中玻璃会话容器（约 66% 宽 × 84% 高、18px 气泡间距）；9:16 竖屏以 7% 左右留白舒适排布顶栏、4 条清晰气泡（390px 视口正文 `>= 13.5 CSS px`）与底部三点跳动输入中胶囊，零裁切。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化高 DPI HTML5 Canvas 2D 磨砂玻璃对话图形：双球极光影棚底色、悬浮玻璃会话容器、圆角收发玻璃气泡、几何字母头像、正弦三点跳动输入指示器、定制矢量火焰/闪电/星芒回应徽章与动态双勾已读回执，零外部图片。

## 形状与圆角
- 圆角规范：悬浮磨砂玻璃会话容器 24px，雕塑感药丸气泡 20px 配 6px 方向尾角，三点输入胶囊与回应徽章 9999px 全圆角，右下角胶囊 9999px，弹出抽屉 16px。（规范档位：`full`）

## 动效语言
- 确定性 60fps renderAt(ctx, width, height, tSeconds, config) 7.2 秒无缝循环，同步挂载 window.__VF_RENDER_AT__(t)。默认加载与 prefers-reduced-motion 均直接定格/起播于 t = 5.30s 高光峰值帧（同屏清晰展示全部 4 条气泡、3 枚矢量回应徽章、双勾已读回执与跳动三点输入中胶囊）。
- 阶段 1（t = 0.00s 至 2.10s — 开场钩子锚定与首条发件变形）：消息 1 自 t = 0.00s 即呈现，[SPEAKER_B] 的三点输入胶囊跳动（0.30s -> 1.05s）并弹簧变形（1.05s -> 1.45s，4% 过冲回弹）为发件消息 2，点亮双勾回执（1.55s）并弹出矢量火焰徽章（1.80s）。
- 阶段 2（t = 2.10s 至 3.70s — 收件回复变形与闪电回应）：[SPEAKER_A] 的三点输入胶囊错峰跳动（2.10s -> 2.75s）后弹簧变形（2.75s -> 3.15s）为收件消息 3，矢量闪电回应徽章弹出到位（3.40s）。
- 阶段 3（t = 3.70s 至 6.45s — 爆点收尾变形、星芒弹出与实时输入悬念）：[SPEAKER_B] 的输入胶囊（3.70s -> 4.25s）变形为发件消息 4，双勾回执（4.65s）与矢量星芒徽章（4.80s）弹出；4.90s -> 6.45s 期间 [SPEAKER_A] 的三点输入胶囊在下方灵动跳动。
- 阶段 4（t = 6.45s 至 7.20s — 柔和玻璃复位）：消息 2 至 4 与输入悬念胶囊柔和上滑淡出，消息 1 平滑归位，无黑闪无缝衔接 t = 7.20s === 0.00s。

## 品牌语气
清脆灵动的磨砂玻璃美学：透亮珍珠晨雾影棚光效、明快电光钴蓝与橘红珊瑚点缀、富有弹性的弹簧形变物理、极易辨识的现代无衬线排版以及克制的极简平衡感。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/viral-chat-bubble-typing-story-fx · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
