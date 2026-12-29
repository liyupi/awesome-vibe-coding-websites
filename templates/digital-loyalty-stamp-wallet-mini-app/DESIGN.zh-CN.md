---
name: "电子会员集章卡与积分钱包小程序"
name_en: "Digital Loyalty Stamp Wallet Mini App"
rounded: "full"
colors:
  cotton_cream_paper: "#F4EEE2"
  cardstock_ivory: "#FBF8F1"
  forest_emerald: "#1B4D3E"
  burnished_brass: "#B6802C"
  terracotta_stamp_ink: "#B84C39"
  roasted_umber_ink: "#271F1B"
  warm_clay_muted: "#6B5F55"
  perforated_sand_rule: "#DDD2BF"
typography:
  artisanal_card_titles_tier_headings_and_stamp_celebration_display: { family: "Fraunces", weights: [500, 600, 700] }
  primary_ui_controls_perk_descriptions_and_ledger_rows: { family: "DM Sans", weights: [400, 500, 600, 700] }
  member_ids_stamp_counters_point_totals_and_voucher_serial_codes: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "小程序内采用紧凑富触感的移动端留白：16px 水平内边距、14px 区块垂直节奏、16px 卡片内边距、每个印章圆槽/兑换按钮/底部导航触控热区 >= 44px，底部保留 88px 滚动安全区。桌面端（>= 641px）采用平衡居中双栏展示舞台（最大宽度 1120px，栏间距 48px），在 1440x900 内舒展呈现。"
radius: "厚磅会员集章卡与电子通行证采用 22px 圆角，权益卡片与账本面板采用 16px 圆角，印章圆槽与筛选胶囊采用 9999px 全圆角，桌面端中性建筑感移动视口框架采用 36px 圆角。"
---

# 电子会员集章卡与积分钱包小程序 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **奶油棉纸底色** `#F4EEE2` — 移动端外壳与桌面端工作台画布的主暖质感棉纸背景
- **象牙厚卡纸** `#FBF8F1` — 带细腻纸纤维肌理的悬浮集章卡、撕票礼券与账本卡片底色
- **森林祖母绿** `#1B4D3E` — 主植萃墨色，用于橡胶印章墨迹、会员通行证卡身、激活导航态与主操作按钮
- **温润古铜黄** `#B6802C` — 辅金属暖调强调色，用于里程碑奖励印章、臻享黄铜等级进度弧、火漆印徽章与礼券角标
- **陶土印泥红** `#B84C39` — 季节限定客座烘焙印章墨色变化与高关注可兑换权益徽标
- **深焙焦褐墨** `#271F1B` — 奶油纸面上的高对比度衬线与无衬线主排版用色（WCAG AAA）
- **暖陶灰** `#6B5F55` — 次级标签、未选中导航图标、副标题与账本说明信息（WCAG AA）
- **砂色齿孔线** `#DDD2BF` — 礼券虚线撕口、未盖章圆孔描边与细腻凸版边框线

## 字体排版
- **手作感卡片主标题、会员等级标题与满卡庆祝展示字** — Fraunces（OFL），字重 500/600/700。请自托管字体文件。
- **核心界面控件、权益说明与到店账本行** — DM Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **会员编号、印章计数、积分余额与礼券序列号** — IBM Plex Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：小程序内采用紧凑富触感的移动端留白：16px 水平内边距、14px 区块垂直节奏、16px 卡片内边距、每个印章圆槽/兑换按钮/底部导航触控热区 >= 44px，底部保留 88px 滚动安全区。桌面端（>= 641px）采用平衡居中双栏展示舞台（最大宽度 1120px，栏间距 48px），在 1440x900 内舒展呈现。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的 SVG 与 CSS 触感工艺：内联 SVG feTurbulence 棉纸纤维颗粒层、手工风格 SVG 橡胶印章图案（浓缩咖啡杯、可颂、茶叶、陶杯、咖啡豆、黄铜奖励星徽、植物花环）、纸券齿孔缺口、确定性 SVG 条形码与二维通行矩阵以及黄铜/祖母绿等级进度环。零外部图片请求。

## 形状与圆角
- 圆角规范：厚磅会员集章卡与电子通行证采用 22px 圆角，权益卡片与账本面板采用 16px 圆角，印章圆槽与筛选胶囊采用 9999px 全圆角，桌面端中性建筑感移动视口框架采用 36px 圆角。（规范档位：`full`）

## 动效语言
- 盖章时呈现橡胶印章落墨物理动效：印章带弹性过冲压入纸面（260ms cubic-bezier(0.22, 1.25, 0.36, 1) 从 scale 1.48 -> 0.93 -> 1.0），伴随同心墨晕扩散与自然微小倾角定格。
- 主要卡纸按钮与权益兑换触发器具备利落按压反馈（translateY 1px，scale 0.985）。
- 会员等级环形进度条采用平滑 SVG stroke-dashoffset 扫掠，会员条码卡具备流动祖母绿光学扫描线动画。
- 兑换礼券与查看等级特权时从底部滑出带撕票齿孔顶边的暖棉纸抽屉面板。
- 严格遵守 prefers-reduced-motion，关闭印章弹跳与扫描线动画，降级为即时利落的状态更新。

## 品牌语气
温润、邻里感、富有触感、匠心质朴且脚踏实地——仿佛在橡木咖啡吧台边递过一张刚盖好墨印的厚磅凸版印章卡。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/digital-loyalty-stamp-wallet-mini-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
