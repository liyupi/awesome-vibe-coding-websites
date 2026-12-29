---
name: "中世纪黑胶旋转片头动效"
name_en: "Mid-Century Vinyl Spin Intro"
rounded: "full"
colors:
  linen_cream_paper: "#F6F1E5"
  walnut_plinth_brown: "#5C3D2E"
  mustard_ochre_gold: "#D99B26"
  burnt_orange_print: "#D45B2A"
  deep_espresso_vinyl: "#211713"
  brushed_brass_platter: "#C8A04A"
  avocado_studio_olive: "#6B7F4E"
typography:
  bold_mid_century_sleeve_headline_golden_groove_editorial_numerals: { family: "Fraunces", weights: [500, 600, 700, 800] }
  side_badge_side_a_record_center_label_controls_popover_capsule_buttons: { family: "DM Sans", weights: [400, 500, 600, 700] }
  catalog_pressing_specs_timecode_code_drawer: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "全出血 100vw x 100dvh 亚麻奶白（#F6F1E5）舞台，零页面滚动与常驻工具栏。1440x900 桌面端居中约 84% 焦点双联排布 480px 胡桃木拉丝黄铜黑胶唱盘与 540px 原子星芒封套；390x844 竖屏移动端洁净上下堆叠占约 90% 宽（胶囊上方预留 >= 72px 安全净空）。右下角唯一折叠胶囊距边缘 16px（高度 <= 40px）。"
radius: "胡桃木底座 18px 倒角；唱片封套 8px 挺括卡纸角；右下角悬浮胶囊 999px 全胶囊圆角；控制/导出弹层 14px；输入框、预设与色块 8px。"
---

# 中世纪黑胶旋转片头动效 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **亚麻奶白底纸** `#F6F1E5` — 全出血 100dvh 温润典藏亚麻织纹舞台背景，环抱唱机与唱片封套
- **胡桃木底座棕** `#5C3D2E` — 擦油实木唱机底座、利落中世纪封套边框线与主要印墨
- **芥末赭黄金** `#D99B26` — 旋转中的 LP 中心圆标、八角原子星芒几何纹饰与声波涟漪弧
- **焦橙印刷红** `#D45B2A` — 中世纪封套几何色块、唱针落槽指示灯与悬浮胶囊激活高亮
- **深焙黑胶墨** `#211713` — 高光微纹黑胶 LP 盘体、醒目封套主标文字与深沉明暗对比
- **拉丝黄铜盘** `#C8A04A` — 精工拉丝金属转盘斜边、S 形唱臂管体与中心主轴帽
- **鳄梨工作室绿** `#6B7F4E` — 唱片封套克制复古几何徽点与代码抽屉复制成功勾选色

## 字体排版
- **醒目中世纪封套主标（GOLDEN GROOVE）与编辑体序号** — Fraunces（OFL），字重 500/600/700/800。请自托管字体文件。
- **面次徽标（SIDE A）、唱片中心标、控制弹层与胶囊按钮** — DM Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **压片规格参数、时间码与代码抽屉** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：全出血 100vw x 100dvh 亚麻奶白（#F6F1E5）舞台，零页面滚动与常驻工具栏。1440x900 桌面端居中约 84% 焦点双联排布 480px 胡桃木拉丝黄铜黑胶唱盘与 540px 原子星芒封套；390x844 竖屏移动端洁净上下堆叠占约 90% 宽（胶囊上方预留 >= 72px 安全净空）。右下角唯一折叠胶囊距边缘 16px（高度 <= 40px）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化高 DPI HTML5 Canvas 2D 中世纪现代高保真画面：织纹亚麻奶白底纸（#F6F1E5）、胡桃木纹唱机底座（#5C3D2E）、拉丝黄铜转盘、48 纹高光黑胶 LP 与芥末黄圆标（#D99B26）、S 形黄铜唱臂及焦橙（#D45B2A）原子星芒唱片封套。零外部图片或品牌商标。

## 形状与圆角
- 圆角规范：胡桃木底座 18px 倒角；唱片封套 8px 挺括卡纸角；右下角悬浮胶囊 999px 全胶囊圆角；控制/导出弹层 14px；输入框、预设与色块 8px。（规范档位：`full`）

## 动效语言
- 严格由流逝秒数 t 驱动的确定性 60fps 7.2 秒无缝循环（432 帧，支持 0.5x–2.0x 变速），经由 renderVinylFrame(ctx, w, h, t, config) 计算并暴露 window.__vfSeek(t)，确保旋转、高光与唱臂 100% 像素级可复现。
- 关键第 0 帧即刻饱满呈现（0.00s–1.20s）：t = 0.00s 时微纹黑胶 LP 已在拉丝黄铜盘上顺滑旋转，SIDE A · GOLDEN GROOVE 原子星芒封套清晰锐利，唱臂悬停外缘导槽。
- 丝滑唱臂落针与音轨啮合（0.00s–1.40s）：开篇 1.40s 内 S 形黄铜唱臂优雅内旋 14 度稳落音轨，焦橙频闪点温暖亮起。
- 金色律动声波脉动与原子星芒微闪（1.40s–5.80s）：黑胶匀速完成 4 整圈旋转，针尖荡开金色声波弧，原子星芒错相微闪且暖阳微尘轻漂。
- 优雅回臂抬升与无痕回环（5.80s–7.20s）：唱臂轻柔回旋 14 度回归第 0 帧待机姿态而盘面始终不停转；遵循 prefers-reduced-motion: reduce 时静停于 t = 2.40s。

## 品牌语气
黄金年代中世纪高保真温度——织纹亚麻奶白、擦油胡桃木、拉丝古董黄铜、芥末赭黄原子星芒与笃定利落的焦橙平面印刷工艺。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/mid-century-vinyl-spin-intro · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
