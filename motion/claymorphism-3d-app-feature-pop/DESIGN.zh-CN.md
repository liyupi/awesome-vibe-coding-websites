---
name: "黏土风 3D 应用特性弹跳动效"
name_en: "Claymorphism 3D App Feature Pop"
rounded: "full"
colors:
  warm_matte_cream: "#FBF6F0"
  pistachio_matte_clay: "#A7E3C2"
  coral_matte_clay: "#FF9F89"
  sky_lilac_matte_clay: "#C4B5FD"
  sculpted_ivory_orb: "#FFFDF9"
  cocoa_espresso_ink: "#2A1F1C"
  emerald_clay_check: "#15803D"
typography:
  playful_bold_feature_titles_zero_setup_instant_sync_works_offline: { family: "Nunito", weights: [600, 700, 800, 900] }
  concise_feature_sub_captions_app_pill_controls_popover_capsule_buttons: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  timeline_frame_readout_code_drawer: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "全出血 100vw x 100dvh 暖哑光奶白（#FBF6F0）舞台，零页面滚动与常驻工具栏。1440x900 桌面端居中约 84% 焦点悬浮三枚 310px x 380px（32px 圆角）3D 粉彩黏土特性卡与 78px 立体勾选球；390x844 竖屏移动端转为三枚横向胶囊卡垂直叠排占约 90% 宽（胶囊上方预留 >= 72px 安全净空）。右下角唯一折叠胶囊距边缘 16px（高度 <= 40px）。"
radius: "三张 3D 黏土特性卡 32px 大圆角（移动端 28px）；立体勾选球与右下角悬浮胶囊 999px；控制/导出弹层 18px；输入框、预设与色块 10px。"
---

# 黏土风 3D 应用特性弹跳动效 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖哑光奶白** `#FBF6F0` — 全出血 100dvh 触感摄影棚台面背景，中心泛起温暖柔光晕
- **开心果哑光黏土** `#A7E3C2` — 第 1 张 3D 雕塑黏土卡片（Zero Setup）本体，搭配薄荷柔光高光与鼠尾草暖内阴影
- **珊瑚橙哑光黏土** `#FF9F89` — 第 2 张 3D 雕塑黏土卡片（Instant Sync）本体，搭配蜜桃顶高光与陶土暖内阴影
- **天空紫哑光黏土** `#C4B5FD` — 第 3 张 3D 雕塑黏土卡片（Works Offline）本体，搭配轻盈薰衣草高光与柔紫内阴影
- **雕塑象牙光球** `#FFFDF9` — 超大 3D 立体哑光勾选球、黏土微雕塑图标挂件与温润内缘高光
- **可可浓缩墨棕** `#2A1F1C` — 亲和粗体 Nunito 特性主标、利落微副标，在粉彩黏土上保持高对比 WCAG AA 可读性
- **翡翠黏土勾绿** `#15803D` — 弹出球体内的粗朗立体勾选符号、激活确认微光与代码抽屉复制成功勾选色

## 字体排版
- **俏皮粗体特性主标（Zero Setup、Instant Sync、Works Offline）** — Nunito（OFL），字重 600/700/800/900。请自托管字体文件。
- **精炼卖点微注、应用胶囊、控制弹层与悬浮胶囊按钮** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **时间轴帧号读数与代码抽屉** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：全出血 100vw x 100dvh 暖哑光奶白（#FBF6F0）舞台，零页面滚动与常驻工具栏。1440x900 桌面端居中约 84% 焦点悬浮三枚 310px x 380px（32px 圆角）3D 粉彩黏土特性卡与 78px 立体勾选球；390x844 竖屏移动端转为三枚横向胶囊卡垂直叠排占约 90% 宽（胶囊上方预留 >= 72px 安全净空）。右下角唯一折叠胶囊距边缘 16px（高度 <= 40px）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化高 DPI HTML5 Canvas 2D 雕塑感黏土拟态画面：暖奶白台面（#FBF6F0）、三张 32px 圆角粉彩黏土卡（#A7E3C2 / #FF9F89 / #C4B5FD）配内外双重柔光阴影、3D 黏土图标、立体勾选球与粉彩微珠。零外部 3D 图或真实图标。

## 形状与圆角
- 圆角规范：三张 3D 黏土特性卡 32px 大圆角（移动端 28px）；立体勾选球与右下角悬浮胶囊 999px；控制/导出弹层 18px；输入框、预设与色块 10px。（规范档位：`full`）

## 动效语言
- 严格由流逝秒数 t 驱动的确定性 60fps 6.8 秒无缝循环（408 帧，支持 0.5x–2.0x 变速），经由 renderClayFrame(ctx, w, h, t, config) 计算并暴露 window.__vfSeek(t)，保证浮空、挤压与勾选球弹跳 100% 像素级可复现。
- 关键第 0 帧即刻丰盈生动（0.00s–1.20s）：t = 0.00s 时开心果绿、珊瑚橙与天空紫三张 3D 黏土卡片即已带着完整双层光影与清晰文案错落悬浮，第 1 卡率先启动弹跳。
- 接力弹簧挤压与 3D 勾选球弹跳编排（0.20s–4.60s）：三卡分别于 0.25s、1.95s 与 3.55s 执行 Q 弹挤压形变，弹出超大 3D 象牙勾选球并抛洒 8 枚粉彩黏土微珠。
- 触感悬浮与欢快满勾静驻（4.60s–6.80s）：全程三卡错相正弦浮空，4.60s–5.85s 满勾明朗定格后柔顺回弹至第 0 帧；遵循 prefers-reduced-motion: reduce 时静停于 t = 4.90s。

## 品牌语气
欢快丰润的雕塑触感温度——哑光粉彩软陶黏土、柔和暖阳奶白棚灯、Q 弹弹簧挤压物理与明朗易读的视觉层次。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/claymorphism-3d-app-feature-pop · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
