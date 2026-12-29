---
name: "桌游馆包间预约与拼桌大厅小程序"
name_en: "Boardgame Cafe Table Lobby Mini-App"
rounded: "full"
colors:
  warm_linen_parchment: "#F6EFE4"
  tactile_ivory_cardstock: "#FFFDF9"
  oakwood_border_hairline: "#DFD1BE"
  espresso_walnut_ink: "#241B15"
  toasted_umber_slate: "#6B5A4C"
  baize_forest_green: "#1D5C47"
  terracotta_die_vermilion: "#C85032"
  brass_ochre_accent: "#C58928"
typography:
  editorial_display_headings_game_titles_and_booth_names: { family: "Fraunces", weights: [500, 600, 700] }
  ui_copy_filter_chips_descriptions_and_buttons: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  booth_timer_countdown_shelf_coordinates_seat_ratios_and_menu_prices: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "390px 移动外壳内遵循温暖触感 4px 间距体系：页面左右留白 16px，卡片垂直间距 12px，卡片内边距 14px，可按压卡片配 2px 底部阴影厚度，所有占座按钮、筛选胶囊、加减器与导航项触控热区 >=44px。桌面端（>640px）保留 40px 舞台外边距，将 410px 编辑侧栏与 390px 移动展台以 52px 间距居中并排。"
radius: "触感卡纸与包间面板 18px，几何桌游盒徽章与筛选标签 12px，空位状态胶囊与悬浮送餐胶囊 9999px，上滑抽屉顶部圆角 24px，桌面展台极简外框圆角 36px。"
---

# 桌游馆包间预约与拼桌大厅小程序 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖麻羊皮纸** `#F6EFE4` — 移动画布与桌面展示背景的温暖人文底色
- **触感象牙卡纸** `#FFFDF9` — 带 1px/2px 橡木底边厚度的悬浮桌游卡、拼桌票据与抽屉面板
- **橡木细描边** `#DFD1BE` — 利落的触感卡片描边、压纹纸分隔线与建筑感展台边框
- **浓缩胡桃墨** `#241B15` — 主衬线标题、桌游名、计时器数字与高对比正文墨色
- **焙茶褐石板** `#6B5A4C` — 次级元信息、书架编号、局主简介与未选中标签
- **桌布森林绿** `#1D5C47` — 核心牌桌强调色，用于激活导航、占座按钮、当前包间卡与已确认状态
- **陶土骰子朱红** `#C85032` — 第二编辑强调色，用于空位提示徽章、悬浮送餐胶囊与发起拼桌按钮
- **黄铜赭金** `#C58928` — 暖琥珀高光，用于重度圆点、包间倒计时进度弧与规则主持呼叫徽章

## 字体排版
- **杂志感展示标题、桌游名称与包间标题** — Fraunces（OFL），字重 500/600/700。请自托管字体文件。
- **界面文案、筛选胶囊、简介与按钮** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **包间倒计时、书架坐标、座位数比例与菜单标价** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：390px 移动外壳内遵循温暖触感 4px 间距体系：页面左右留白 16px，卡片垂直间距 12px，卡片内边距 14px，可按压卡片配 2px 底部阴影厚度，所有占座按钮、筛选胶囊、加减器与导航项触控热区 >=44px。桌面端（>640px）保留 40px 舞台外边距，将 410px 编辑侧栏与 390px 移动展台以 52px 间距居中并排。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的杂志感矢量插画与 Lucide 图标，零外部图片请求。包含 [BRAND] 专属雕刻橡木骰子 SVG 标识、8 枚风格各异的中世纪现代风几何桌游盒徽章（各具独立图腾、色块与题名印章）、木质米宝座位图标、黄铜与绿绒包间圆形计时环、可交互六面木骰 SVG 以及极简咖啡杯与碱水球矢量徽章。

## 形状与圆角
- 圆角规范：触感卡纸与包间面板 18px，几何桌游盒徽章与筛选标签 12px，空位状态胶囊与悬浮送餐胶囊 9999px，上滑抽屉顶部圆角 24px，桌面展台极简外框圆角 36px。（规范档位：`full`）

## 动效语言
- 按压触感卡片或占座按钮时在 140ms 内产生干脆的 1px 纵向位移与底影压缩物理按压感。
- 认领空位后，木质米宝 SVG 座位圆点在 220ms 内以森林绿弹性填充，并伴随轻柔的合成木质敲击音。
- 在包间页点击先手骰子时，SVG 骰面在 480ms 内平滑翻滚，并配合 Web Audio 合成木骰轻响。
- 底部悬浮的送餐到桌胶囊在 240ms cubic-bezier(0.22, 1, 0.36, 1) 内向上展开为餐盘抽屉，背景泛起温暖暗纱。
- 所有动画均严格遵循 prefers-reduced-motion: reduce，降级为利落的即时状态切换。

## 品牌语气
温暖、富有纸墨与木质触感、杂志编辑质感、友好亲切，宛如一间精心策展的木质桌面客厅。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/boardgame-cafe-table-lobby-mini-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
