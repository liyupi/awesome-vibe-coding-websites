---
name: "奢华新年晚宴邀请函与电子 RSVP"
name_en: "Luxury New Year Gala RSVP Invitation"
rounded: "none"
colors:
  obsidian_velvet: "#0A0908"
  espresso_lacquer: "#151210"
  champagne_foil: "#D8B872"
  burnished_brass: "#8E6E36"
  crimson_wax: "#7A1F2B"
  parchment_ivory: "#F4ECE0"
  warm_linen: "#B5A896"
typography:
  display_headings_monogram_crests_and_formal_invitation_titles: { family: "Cormorant Garamond", weights: [400, 500, 600] }
  editorial_body_prose_navigation_rsvp_inputs_and_lookbook_notes: { family: "Plus Jakarta Sans", weights: [400, 500, 600] }
  countdown_digits_seat_table_codes_pass_serial_numbers_and_venue_coordinates: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "疏朗建筑感编辑韵律：居中容器 max-w-6xl（1152px），移动端 24px / 桌面端 48px 水平内边距，区块垂直节奏 96px 至 128px，章节之间以 1px 复古黄铜极细横线分隔。"
radius: "利落纸品几何形态：请柬卡片、折页与按钮采用 2px 至 4px 锐利微圆角；9999px 全圆角严格限定于圆形绯红火漆印章、音效切换徽章与面料色卡圆点。"
---

# 奢华新年晚宴邀请函与电子 RSVP — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **黑曜天鹅绒** `#0A0908` — 主页面画布与深邃夜宴底色
- **浓缩漆木** `#151210` — 抬升层请柬折页、流程卡片、场地面板与 RSVP 表单容器表面
- **香槟金箔** `#D8B872` — 主金属烫金强调色、线雕边框、火漆高光与激活态标识
- **复古黄铜** `#8E6E36` — 极细建筑分割线、次级装帧角饰与微妙网格标尺
- **绯红火漆** `#7A1F2B` — 深酒红仪式火漆印章、丝绒缎带标签与首屏第二奢华对比色
- **羊皮象牙** `#F4ECE0` — 主编辑标题、请柬棉纸对比层与高对比度正文文字
- **暖调亚麻** `#B5A896` — 次级说明文字、流程时间戳与克制礼宾注脚（在黑曜底色上满足 WCAG AA 对比度）

## 字体排版
- **展示标题、花押徽章与正式请柬抬头** — Cormorant Garamond（OFL），字重 400/500/600。请自托管字体文件。
- **编辑正文、顶部导航、RSVP 输入控件与图鉴注释** — Plus Jakarta Sans（OFL），字重 400/500/600。请自托管字体文件。
- **倒计时数字、席位桌号代码、通行证编号与场地坐标** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：疏朗建筑感编辑韵律：居中容器 max-w-6xl（1152px），移动端 24px / 桌面端 48px 水平内边距，区块垂直节奏 96px 至 128px，章节之间以 1px 复古黄铜极细横线分隔。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：零外部图库照片。全站所有视觉锚点均由代码原生精雕：首屏高细节 3D 多层黑棉纸烫金信封与绯红浮雕火漆印章、着装图鉴中的原创铜版线雕风格 SVG 礼服插画、每一幕流程专属的金色矢量徽记、可交互线雕街区抵达地图与宴会厅平面蓝图，以及视网膜级清晰度的程序化二维码晚宴通行证。

## 形状与圆角
- 圆角规范：利落纸品几何形态：请柬卡片、折页与按钮采用 2px 至 4px 锐利微圆角；9999px 全圆角严格限定于圆形绯红火漆印章、音效切换徽章与面料色卡圆点。（规范档位：`none`）

## 动效语言
- 首屏烫金信封具备仪式感 3D 透视启封过渡（信封顶盖以 rotateX -165deg 历时 700ms cubic-bezier(0.22, 1, 0.36, 1) 优雅翻开，同时压纹象牙请柬卡自封袋平滑升起）；初始加载即呈精美启封展示态，并配有醒目的封缄 / 启封请柬按钮，既不遮挡首屏可读内容，又可随时反复体验火漆启封仪式。
- 首屏信封与实时二维码通行证配备柔和 CSS 金箔流光扫掠及轻盈 3D 指针微倾效果（最大 ±4deg）。
- 首屏背景以 60fps 缓慢飘浮低密度 HTML5 Canvas 香槟微光金尘粒子，在 prefers-reduced-motion 环境下自动停用。
- 切换晚宴流程幕次或点击宴会厅平面图分区时，黄铜下划线与详情折页在 260ms 内顺滑过渡呈现。
- 确认提交 RSVP 时，已签发的通行证四周绽放轻盈 Canvas 香槟星辉微粒，并在音效开启时奏响柔和的 Web Audio 大九和弦水晶清音。

## 品牌语气
庄重仪式感、静谧雅致的款待气质、从容克制的编辑排版与温润礼宾格调。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/luxury-new-year-gala-rsvp-invitation · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
