---
name: "移动端金属箔刮刮卡中奖揭晓"
name_en: "Mobile Scratch Card Prize Reveal"
rounded: "full"
colors:
  warm_ivory_stage: "#F6F3EC"
  cotton_cardstock: "#FDFBF6"
  parchment_well: "#F6EFE2"
  vellum_hairline: "#E4DAC9"
  espresso_ink: "#1F1A15"
  warm_umber: "#6E6254"
  brushed_foil_gold: "#D4A84B"
  burnished_brass: "#9C6E1E"
  oxblood_stamp: "#9F2D2D"
  atelier_sage: "#2F6F55"
typography:
  editorial_ticket_title_prize_display: { family: "Fraunces", weights: [600, 700] }
  body_copy_buttons_controls: { family: "DM Sans", weights: [400, 500, 600] }
  voucher_codes_serial_code_drawer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "居中展台移动端 16px / 桌面端 24px 外边距；独立编辑票券最大宽度 392px（390px 视口 0px 横向溢出），内部留白 22px，188px 高专属刮擦 Canvas 视窗，底部操作按钮触控区 >= 44px。"
radius: "票券主卡 26px 圆角，内凹金属箔刮擦视窗 18px 圆角，复制与换卡按钮 14px 圆角，角落控制胶囊与序列徽章 9999px 全圆角。"
---

# 移动端金属箔刮刮卡中奖揭晓 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖象牙展台** `#F6F3EC` — 纯净全屏展台画布底色及票面左右同色齿孔缺口。
- **棉纸票卡面** `#FDFBF6` — 厚实温润的编辑风重磅棉质礼遇券主体表面。
- **羊皮纸凹槽** `#F6EFE2` — 隐藏奖品揭晓底槽与内嵌兑换码胶囊底色。
- **犊皮纸细描边** `#E4DAC9` — 编辑风双细线边框、虚线撕票齿孔与卡片微细描边。
- **深焙墨黑** `#1F1A15` — 编辑衬线标题、奖品大字与主复制按钮色。
- **暖棕褐灰** `#6E6254` — 票面序列编号、辅助引导语与刮除进度读数色。
- **拉丝箔金** `#D4A84B` — 程序化金属刮箔主高光与浮雕反光基调。
- **锻铜古金** `#9C6E1E` — 金属箔暗部纹理、防伪扭索细纹与进度条填充色。
- **赭红印章** `#9F2D2D` — 编辑风奖品印章微标、边角点缀与彩带强调色。
- **工坊鼠尾草** `#2F6F55` — 已揭晓状态徽章、复制成功勾选与彩带点缀色。

## 字体排版
- **编辑票面标题与奖品大字** — Fraunces（OFL），字重 600/700。请自托管字体文件。
- **正文、按钮与控制面板** — DM Sans（OFL），字重 400/500/600。请自托管字体文件。
- **兑换码、序列号与代码抽屉** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：居中展台移动端 16px / 桌面端 24px 外边距；独立编辑票券最大宽度 392px（390px 视口 0px 横向溢出），内部留白 22px，188px 高专属刮擦 Canvas 视窗，底部操作按钮触控区 >= 44px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化 HTML5 Canvas 拉丝金属箔、金属碎屑粒子层、彩带画布、内联 SVG 凸版角花与 Lucide 图标；零外部位图与零网络请求。

## 形状与圆角
- 圆角规范：票券主卡 26px 圆角，内凹金属箔刮擦视窗 18px 圆角，复制与换卡按钮 14px 圆角，角落控制胶囊与序列徽章 9999px 全圆角。（规范档位：`full`）

## 动效语言
- 程序化 HTML5 Canvas 金属箔层绘制拉丝金属纹路、防伪斜格与压印徽章，刮擦前呈现轻柔 CSS 斜向扫光。
- 鼠标或触控滑动通过插值 destination-out 笔触顺滑擦除涂层，并从顶层粒子画布抛洒受重力坠落的金属微屑。
- 刮除比例达到 55% 自动触发 420ms 金属消融、60fps 多形状彩带绽放并弹性解锁底部兑换码票根。
- 点击「换一张新卡」以利落发牌弹簧动效铺满新金属箔并切换至下一档奖品。
- 尊重 prefers-reduced-motion，停用扫光与飞屑粒子，保留完整刮擦交互与即时阈值揭晓。

## 品牌语气
温暖、富有纸感、编辑精致且具仪式感——仿佛一张厚实棉质凸版印艺配烫金覆膜的实体礼遇券。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/mobile-scratch-card-prize-reveal · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
