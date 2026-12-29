---
name: "新年情侣回忆棉纸明信片工坊"
name_en: "New Year Couple Memory Postcard Atelier"
rounded: "full"
colors:
  heirloom_linen_desk: "#F3ECE1"
  600gsm_warm_cotton_stock: "#FBF8F1"
  charcoal_letterpress_ink: "#231B16"
  embossed_champagne_foil: "#B88A3E"
  venetian_wax_crimson: "#A5382F"
  prussian_airmail_blue: "#2D4C64"
  botanical_pine_olive: "#4D6352"
  sepia_correspondence_slate: "#6A5B4F"
typography:
  refined_editorial_letterpress_serif_for_atelier_wordmark_gold_foil_postcard_front_title_and_print_sheet_headings: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  expressive_fountain_pen_handwriting_for_salutation_personal_correspondence_letter_and_sender_signature: { family: "Caveat", weights: [500, 600, 700] }
  clean_warm_geometric_sans_for_hud_buttons_atelier_drawer_controls_stamp_picker_labels_and_mobile_bottom_sheet: { family: "DM Sans", weights: [400, 500, 600, 700] }
  engraved_postal_monospace_for_circular_city_postmarks_airmail_registry_codes_and_2x_print_dimension_readouts: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全屏 100vw x 100dvh 暖阳亚麻写信书桌舞台，桌面端 HUD 外边距 16px（390px 移动端 12px），顶部 52px 暖棉纸导航栏，中央舒展呈现 3:2 实体明信片（桌面端最大宽 740px，390px 移动端保留 16px 边距完整铺展），底部居中触感操作坞，右侧 392px 可折叠工坊抽屉，移动端触控目标 >= 44px。"
radius: "HUD 顶栏与工坊抽屉采用 12px 暖纸编辑圆角；600gsm 棉纸明信片采用 3px 精密活版直角（启用毛边手工纸时使用细腻锯齿 SVG 边缘蒙版）；视图胶囊与主操作按钮采用 9999px 圆润胶囊。"
---

# 新年情侣回忆棉纸明信片工坊 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **传世亚麻书桌** `#F3ECE1` — 沐浴暖阳的温暖写信书桌背景，附带细腻织纹亚麻纸肌理。
- **600gsm 暖棉纸** `#FBF8F1` — 实体双面重磅棉纸明信片底材、工坊抽屉主体与打印版面纸基。
- **炭黑活版墨** `#231B16` — 高对比度编辑衬线标题、工整邮资细线与清晰正文墨色（WCAG AAA）。
- **压纹香槟金箔** `#B88A3E` — 带倾斜高光流动感的烫金正面标题、明信片描金细线与黄铜顶栏边框。
- **威尼斯封蜡红** `#A5382F` — 经典航空红白滚边、立体封蜡徽章、复古邮票细节与主触感按钮强调色。
- **普鲁士航空蓝** `#2D4C64` — Par-avion 斜纹航空边饰、钢笔蓝墨色选项与雕版圆形邮戳墨环。
- **冬日松针橄榄绿** `#4D6352` — 植物版画点缀、典藏邮票墨色与操作完成确认徽标。
- **怀旧褐灰墨** `#6A5B4F` — 书信虚线格、First Issue 典藏微印及次级界面说明，保持 >= 5.2:1 的 WCAG AA 可读性。

## 字体排版
- **精致活版编辑衬线体，用于工坊徽标、明信片正面烫金标题与打印页眉** — Cormorant Garamond（OFL），字重 500/600/700。请自托管字体文件。
- **表现力钢笔手写体，用于信笺称呼、个人回忆正文与寄件人签名** — Caveat（OFL），字重 500/600/700。请自托管字体文件。
- **温润几何无衬线体，用于 HUD 按钮、工坊抽屉控件、邮票选择器标签与移动端抽屉** — DM Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **雕版邮政等宽体，用于圆形城市邮戳文字、航空编码与 2x/打印尺寸读数** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全屏 100vw x 100dvh 暖阳亚麻写信书桌舞台，桌面端 HUD 外边距 16px（390px 移动端 12px），顶部 52px 暖棉纸导航栏，中央舒展呈现 3:2 实体明信片（桌面端最大宽 740px，390px 移动端保留 16px 边距完整铺展），底部居中触感操作坞，右侧 392px 可折叠工坊抽屉，移动端触控目标 >= 44px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 原创内联 SVG 博物馆级编辑艺术版画（5 幅夜色与冬日主题构图）、6 枚雕刻锯齿 SVG 邮票、程序化圆形墨水邮戳与波浪销票线、立体 SVG 封蜡徽章、细腻 CSS 棉纤维噪点纹理、可选本地浏览器照片装裱与 Lucide 图标 —— 零外部媒体链接。

## 形状与圆角
- 圆角规范：HUD 顶栏与工坊抽屉采用 12px 暖纸编辑圆角；600gsm 棉纸明信片采用 3px 精密活版直角（启用毛边手工纸时使用细腻锯齿 SVG 边缘蒙版）；视图胶囊与主操作按钮采用 9999px 圆润胶囊。（规范档位：`full`）

## 动效语言
- 实体分量 3D 透视明信片翻转（720ms cubic-bezier(0.22, 1, 0.36, 1)），伴随轻微抬升高度、90 度中程加深的桌面投影与同步 Web Audio 棉纸划空声。
- 指针追踪的柔和 3D 卡片微倾（±7 deg），实时牵引一道对角香槟金箔流光掠过正面压纹标题与描金边缘。
- 物理橡皮邮戳盖印动效：短促下压回弹、带自然微偏角度（-7 deg 至 +6 deg）的新鲜油墨颗粒浮现与同步 Web Audio 橡胶章闷响。
- 触感封蜡压印脉动及切换邮票时的齿孔贴附轻弹过渡。
- 遵循 prefers-reduced-motion，将 3D 弹簧倾斜与翻转过冲降级为利落直接的平滑切换。

## 品牌语气
温暖的传世编辑文具美学：600gsm 触感重磅棉纸、香槟烫金流光、钢笔手写的真挚温度、复古欧式航空信怀旧感与静谧的新年浪漫。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/new-year-couple-memory-postcard-atelier · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
