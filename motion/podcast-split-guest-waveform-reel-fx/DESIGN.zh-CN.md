---
name: "双人播客分屏声波短片动效"
name_en: "Podcast Split Guest Waveform Reel FX"
rounded: "full"
colors:
  broadcast_obsidian_stage: "#080A10"
  acoustic_booth_slate: "#111520"
  tactical_hairline_border: "#232B3E"
  host_signal_amber: "#F59E0B"
  guest_pulse_cyan: "#22D3EE"
  on_air_coral_beacon: "#FB7185"
  broadcast_chalk_white: "#F8FAFC"
  telemetry_silver: "#94A3B8"
  editorial_midnight_slate: "#151B28"
typography:
  kinetic_highlighted_captions_speaker_names_show_header: { family: "Space Grotesk Variable", weights: [600, 700] }
  speaker_roles_control_labels_studio_drawer_inputs: { family: "Inter Variable", weights: [400, 500, 600] }
  channel_telemetry_ch_01_ch_02_db_meters_timecode_code_export: { family: "JetBrains Mono Variable", weights: [500, 600] }
spacing: "全视口锁定零滚动展台画布（`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 pb-20 sm:p-6`）。播客短片画框在安全展台区域内按比例自适应缩放（`max-width` 与 `max-height` 均确保距右下角控制胶囊保留 >= 72px 净空），完整覆盖 16:9 横屏（左右双卡配 20px 中缝 + 底部动态字幕坞）与 9:16 竖屏（上下双卡 + 中部声波桥接 + 底部动态字幕坞）。在 1440x900 桌面端与 390x844 移动端严格保证 0px 横向溢出、零徽章裁切与零胶囊重叠。"
radius: "18px 外层演播短片画框、14px 双人播音间分屏卡片（配战术斜切角饰）、8px 动态当前词高亮胶囊、9999px 右下角暗色磨砂控制胶囊，16px 向上浮现 Studio 抽屉。"
---

# 双人播客分屏声波短片动效 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **演播黑曜展台** `#080A10` — 默认深邃录音棚画布底色，最大化发光发言人边框与声波对比度
- **声学隔音岩灰** `#111520` — 双人分屏播音间卡片与暗色磨砂 Studio 控制胶囊的高阶表面色
- **战术极细描边** `#232B3E` — 利落 1px 结构分隔线、静听卡片描边与细微四角校准刻度
- **主持信号琥珀** `#F59E0B` — 默认 [ACCENT_HEX]，驱动 CH 01 发光激活边框、28 频段波形柱与当前词高亮胶囊
- **嘉宾脉动冰青** `#22D3EE` — 第二声道发光激活边框、CH 02 频谱声波与嘉宾字幕高亮胶囊
- **在播珊瑚信号** `#FB7185` — 演播室录制指示圆点与顶部电平表高电平峰值刻度
- **广播粉笔白** `#F8FAFC` — 高对比度发言人姓名、动态编辑字幕文字与利落控件图标
- **遥测银灰** `#94A3B8` — 通道编号（CH 01 / CH 02）、分贝读数、未激活字幕词与 Studio 抽屉标签
- **编辑午夜暗岩** `#151B28` — 除黑曜暗黑与透明 Alpha 外的可选高质感编辑暗岩展台预设

## 字体排版
- **动态高亮字幕、发言人姓名与节目抬头** — Space Grotesk Variable（OFL），字重 600/700。请自托管字体文件。
- **发言人身份、控制标签与 Studio 抽屉输入框** — Inter Variable（OFL），字重 400/500/600。请自托管字体文件。
- **声道遥测（CH 01 / CH 02）、分贝电平表、时间码与代码导出** — JetBrains Mono Variable（OFL），字重 500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全视口锁定零滚动展台画布（`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 pb-20 sm:p-6`）。播客短片画框在安全展台区域内按比例自适应缩放（`max-width` 与 `max-height` 均确保距右下角控制胶囊保留 >= 72px 净空），完整覆盖 16:9 横屏（左右双卡配 20px 中缝 + 底部动态字幕坞）与 9:16 竖屏（上下双卡 + 中部声波桥接 + 底部动态字幕坞）。在 1440x900 桌面端与 390x844 移动端严格保证 0px 横向溢出、零徽章裁切与零胶囊重叠。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化高清 HTML5 Canvas 2D 广播动态图形：带微点吸音板纹理的双人声学播音卡片、逆光氛围光环、配监听耳机与悬臂电容麦的干净几何编辑风嘉宾半身插画、战术四角准星刻度、带峰值保持的双 28 频段音频频谱柱，以及逐词高亮动态字幕条。零外部图片。

## 形状与圆角
- 圆角规范：18px 外层演播短片画框、14px 双人播音间分屏卡片（配战术斜切角饰）、8px 动态当前词高亮胶囊、9999px 右下角暗色磨砂控制胶囊，16px 向上浮现 Studio 抽屉。（规范档位：`full`）

## 动效语言
- 确定性 60fps renderAt(ctx, width, height, tSeconds, config) 无缝 8.0 秒双人对话循环并挂载至 window.__VF_RENDER_AT__(t)。实时页面立即自 t = 0.50s 起播，确保首帧呈现即拥有清晰居中、光芒饱满的双人播音卡片、发光主持边框、跃动双声波与段中高亮字幕（零空白首帧、零循环黑屏）。启用 prefers-reduced-motion 时静态定格于 t = 0.50s。
- 发言人发光边框交替交接：CH 01（主持人）在 t = 0.0s..3.85s 保持聚焦，具备多层琥珀外发光、2px 亮边及沿卡片轮廓游走的高光彗星；t = 3.85s..4.20s 以顺滑三次缓动交叉淡变将焦点移交至 CH 02（嘉宾），在 t = 4.20s..7.70s 亮起鲜明冰青光边，随后于 t = 7.70s..8.0s 平滑交回 CH 01，令 t = 8.0s 与 t = 0.0s 首尾严丝合缝。
- 同步双 28 频段频率波形：每张发言人卡片内置独立立体声镜像柱状频谱与悬浮峰值保持刻度，由锁定发音音节的确定性谐波驱动（活跃通道动态饱满、静听通道呈沉静声学底噪），并联动实时分贝遥测读数。
- 逐词高亮动态编辑字幕：采用预折行均衡多行排版稳固锚定于字幕坞内（零垂直跳行），一枚插值发光高亮胶囊平滑滑过当前发音词汇（辅以 `scale(1.04)` 轻微弹起与高对比字色），交接时同步切换发言人色标。

## 品牌语气
战术广播编辑风：黑曜录音棚声学景深、利落战术角标刻度、暖琥珀与冷冰青双声道区分，以及干练醒目的动态杂志字幕排版。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/podcast-split-guest-waveform-reel-fx · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
