---
name: "移动端语音波形与音频裁剪气泡"
name_en: "Mobile Audio Trim Voice Note Bubble"
rounded: "full"
colors:
  studio_porcelain: "#F5F7FA"
  frosted_bubble_glass: "#FFFFFF"
  calm_mist_well: "#EEF2F7"
  glass_hairline_border: "#E2E8F0"
  daylight_cobalt: "#2563EB"
  calm_emerald: "#059669"
  soft_iris: "#6366F1"
  unplayed_waveform_mist: "#CBD5E1"
  workspace_carbon_ink: "#0F172A"
  calm_graphite_meta: "#64748B"
typography:
  speaker_name_note_caption_drawer_headings: { family: "Plus Jakarta Sans Variable", weights: [500, 600, 700] }
  channel_subtitle_transcript_copy_toggle_pills_controls_ui: { family: "Inter Variable", weights: [400, 500, 600] }
  elapsed_total_duration_timer_scrub_tooltip_trim_range_speed_badge_code_snippets: { family: "JetBrains Mono Variable", weights: [400, 500, 600] }
spacing: "全视口居中零装饰磨砂日光舞台（min-h-[100dvh] w-full flex items-center justify-center px-3.5 py-5 sm:p-8），在 390x844 移动端与 1440x900 桌面端严格 0px 水平溢出。居中语音气泡卡片限宽 w-full max-w-[396px]、均衡 18px–20px 外内边距，内含 56px 高的 44 根波形轨道，左右分别配 46px 圆形播放/暂停按钮与 44px 宽倍速胶囊，纵向保持 12px–14px 清晰韵律与不小于 40px 的舒适触控控件。"
radius: "外层磨砂语音气泡 28px（rounded-[28px]）并带微收对话角细节（rounded-bl-[10px]），播放/暂停按钮正圆（9999px），波形柱全圆角胶囊（9999px），倍速循环/裁剪/静音胶囊全胶囊（9999px），内部转写预览盒 16px（rounded-2xl），右下角悬浮 Controls/Code 胶囊全胶囊（9999px）。"
---

# 移动端语音波形与音频裁剪气泡 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **工作室白瓷** `#F5F7FA` — 纯净明亮的零装饰工作室舞台画布，托衬居中磨砂语音气泡
- **磨砂气泡玻璃** `#FFFFFF` — 带利落镜面描边的清透磨砂日光玻璃卡片表面
- **静谧雾槽灰** `#EEF2F7` — 内凹波形轨道胶囊、未激活倍速/裁剪胶囊与转写预览卡片底面
- **玻璃微距边框** `#E2E8F0` — 勾勒语音气泡、裁剪胶囊与角落悬浮控制条的 1px 建筑级描边
- **日光钴蓝** `#2563EB` — 默认 [ACCENT_HEX] 播放/暂停圆形主按钮、已播高亮波形条与激活裁剪手柄色
- **沉静翡翠** `#059669` — 可选沉静工作区强调色预设以及实时音频合成就绪指示微点色
- **柔雾鸢尾** `#6366F1` — 可选玻璃态强调色预设以及舞台背景极细微的日光径向环境光色
- **未播波形雾灰** `#CBD5E1` — 未播放波形柱体底色，与已播高亮柱体形成清爽分明的图底对比
- **工作区炭墨黑** `#0F172A` — 高对比度发言人姓名、实时已播计时、倍速数字与当前朗读高亮转写文案色
- **沉静石墨灰** `#64748B` — 频道副标题、总时长分母、未播转写淡化文字以及裁剪区间外波形柱态色

## 字体排版
- **发言人姓名、主题摘要与抽屉标题** — Plus Jakarta Sans Variable（OFL），字重 500/600/700。请自托管字体文件。
- **频道副标、转写文本、开关胶囊与控制面板文案** — Inter Variable（OFL），字重 400/500/600。请自托管字体文件。
- **已播/总时长计时器、擦洗提示、裁剪区间、倍速微标与代码片段** — JetBrains Mono Variable（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全视口居中零装饰磨砂日光舞台（min-h-[100dvh] w-full flex items-center justify-center px-3.5 py-5 sm:p-8），在 390x844 移动端与 1440x900 桌面端严格 0px 水平溢出。居中语音气泡卡片限宽 w-full max-w-[396px]、均衡 18px–20px 外内边距，内含 56px 高的 44 根波形轨道，左右分别配 46px 圆形播放/暂停按钮与 44px 宽倍速胶囊，纵向保持 12px–14px 清晰韵律与不小于 40px 的舒适触控控件。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的磨砂日光玻璃界面，集成 44 根雕塑感交互说话节奏波形擦洗条、可拖拽裁剪括号手柄、极简几何 SVG 发言人字母徽标与 Lucide React 图标。零位图、零外部音频文件与 URL。

## 形状与圆角
- 圆角规范：外层磨砂语音气泡 28px（rounded-[28px]）并带微收对话角细节（rounded-bl-[10px]），播放/暂停按钮正圆（9999px），波形柱全圆角胶囊（9999px），倍速循环/裁剪/静音胶囊全胶囊（9999px），内部转写预览盒 16px（rounded-2xl），右下角悬浮 Controls/Code 胶囊全胶囊（9999px）。（规范档位：`full`）

## 动效语言
- 圆形播放/暂停按钮通过 Motion AnimatePresence 弹簧丝滑形变（scale 0.72 -> 1.0、rotate -18deg -> 0deg，stiffness 520、damping 28），附带 0.93 whileTap 按压阻尼，播放时外缘荡漾柔和同心呼吸光环
- 波形柱对指针捕获点击/拖拽擦洗提供 1:1 零延迟响应；位于当前播放头或指针正下方的柱体轻柔拔高缩放，悬浮等宽擦洗时间戳气泡同步顺滑跟随
- 播放倍速胶囊按 1x -> 1.5x -> 2x -> 1x 循环切换，配利落纵向数字弹出过渡（AnimatePresence 160ms 滑移淡变），并即时同步调整进度推进速率与 Web Audio 合成节拍
- 开启裁剪模式后，磨砂起止（In/Out）裁剪手柄以弹簧滑入波形上方（stiffness 420、damping 32），拖拽手柄时区间外的波形柱平滑淡隐至 0.28 透明度
- 同步转写预览抽屉采用平滑高度/透明度展开，并随播放越过时间点自然过渡当前发言短句的透明度与字重；所有动效严格遵循 prefers-reduced-motion

## 品牌语气
磨砂日光玻璃质感、沉静工作空间澄明秩序、精密音频器物触感，温和而克制。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/mobile-audio-trim-voice-note-bubble · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
