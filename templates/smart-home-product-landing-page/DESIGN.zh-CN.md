---
name: "智能家居产品落地页"
name_en: "Smart Home Product Landing Page"
colors:
  cream: "#FAF6EF"
  shell: "#F4EDE2"
  panel: "#FFFFFF"
  sand: "#EFE7DA"
  line: "#E5DACB"
  line_strong: "#D6C7B0"
  ink: "#2C2620"
  muted: "#6E655A"
  faint: "#9C9184"
  teal: "#0F8A85"
  teal_deep: "#0B6B67"
  teal_tint: "#DCEFEC"
typography:
  display_h1_clamp_38px_4_6vw_62px_line_height_1_08_letter_spacing_0_02em_weight_800_h2_clamp_30px_3_4vw_44px_weight_800_card_titles_20_22px_weight_700: { family: "Nunito Variable", weights: [600, 700, 800] }
  text_body_16px_1_65_subheads_17_18px_nav_14px_buttons_15px_weight_600: { family: "Figtree Variable", weights: [400, 500, 600, 700] }
  mono_device_chips_spec_chips_section_labels_11_12px_letter_spacing_0_12em_uppercase_prices_house_caption: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "8px 基准。容器最大宽度 1160px，左右内边距 24px（640px 以下 20px）。区块上下内边距桌面端 104px、移动端 72px。区块头部下方留 48px。普通卡片内边距 24–28px；房屋卡片内边距 20px。"
radius: "房屋卡片 28px；普通卡片与套装卡片 24px；内嵌面板与手机 App 卡片 16px；参数芯片 10px；输入框 12px；所有按钮与开关为全圆角胶囊（999px）；手机样机外壳 44px、内屏圆角 34px。"
---

# 智能家居产品落地页 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **奶油暖白** `#FAF6EF` — 全站页面主背景色，柔和暖白
- **贝壳米色** `#F4EDE2` — 交替区块背景色与手机屏幕底色
- **纯白面板** `#FFFFFF` — 普通卡片、剖面房屋卡片与套装卡片底色
- **细沙浅棕** `#EFE7DA` — 标签芯片、内嵌面板与房屋 SVG 家具填充色
- **浅米细线** `#E5DACB` — 细边框与分隔线
- **暖棕强线** `#D6C7B0` — 房屋 SVG 墙体、地平线与强化边框
- **暖墨深棕** `#2C2620` — 主文字色与手机机身颜色
- **柔灰棕** `#6E655A` — 正文文案与导航链接色
- **浅褐灰** `#9C9184` — 图注、等宽标签与脚注色
- **青绿强调** `#0F8A85` — 全站唯一强调色：房间高亮、标点、主按钮、开启态开关与勾选图标
- **深青绿** `#0B6B67` — 青绿元素的悬停与按压状态色
- **浅青绿底** `#DCEFEC` — 选中房间填充色与柔和强调背景

## 字体排版
- **展示字体：H1 clamp(38px, 4.6vw, 62px) 行高 1.08 字距 -0.02em 字重 800；H2 clamp(30px, 3.4vw, 44px) 字重 800；卡片标题 20–22px 字重 700** — Nunito Variable（OFL），字重 600/700/800。请自托管字体文件。
- **正文字体：正文 16px/1.65，副标题 17–18px，导航 14px，按钮 15px 字重 600** — Figtree Variable（OFL），字重 400/500/600/700。请自托管字体文件。
- **等宽字体：设备芯片、参数芯片、区块眉标（11–12px 字距 0.12em 全大写）、价格与房屋图注** — IBM Plex Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：8px 基准。容器最大宽度 1160px，左右内边距 24px（640px 以下 20px）。区块上下内边距桌面端 104px、移动端 72px。区块头部下方留 48px。普通卡片内边距 24–28px；房屋卡片内边距 20px。
- 圆角：房屋卡片 28px；普通卡片与套装卡片 24px；内嵌面板与手机 App 卡片 16px；参数芯片 10px；输入框 12px；所有按钮与开关为全圆角胶囊（999px）；手机样机外壳 44px、内屏圆角 34px。

## 动效语言
- 房间切换：选中房间填充色在 300ms 内平滑过渡为 teal-tint；新选中房间的设备标点以弹簧动效弹出（scale 0.8 -> 1，stiffness 320，damping 22，逐个错开 60ms）；未选中房间标点降至 45% 不透明度。
- 设备阵容：悬停或聚焦设备卡片时，迷你地图中对应圆点循环脉动（scale 1 -> 1.35，900ms ease-in-out 循环），其余圆点淡至 35%。
- 手机场景：第二台手机可见达 60% 时，四个步骤间隔 500ms 依次勾选完成，进度条同步推进，顶栏状态由运行中切为已就绪；点击「再演一次」可重播。
- 滚动显现：上浮 20px 淡入，时长 0.6s，缓动 [0.22, 1, 0.36, 1]，仅触发一次，子项错开 0.06–0.1s。
- 悬停微浮：卡片在 220ms 内上移 3px 并显现 lift 阴影；开关圆钮滑动 180ms。
- prefers-reduced-motion：取消标点弹出、圆点脉动、分步播放与滚动显现；场景手机静态展示全部已勾选完成状态，各处保持完整对比度。

## 视觉与图像风格
全部元素纯代码绘制：剖面房屋、迷你地图、设备图标、手机样机、品牌标识与 favicon 均按本规范坐标用 SVG/CSS 实现，不含照片、人物或任何外部图片文件。暖白与细沙色撑起建筑主体，青绿色仅用于交互强调（标点、高亮、主按钮）。

## 品牌语气
温暖、从容且言之有物。短句为主，动词平实，给出具体数字（流明、电池续航月数、示例售价）。略带轻快感但绝不刻意卖萌；拒绝浮夸热词，不堆叠感叹号。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/smart-home-product-landing-page · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
