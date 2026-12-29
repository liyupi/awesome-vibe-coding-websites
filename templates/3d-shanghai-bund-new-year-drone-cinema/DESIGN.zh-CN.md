---
name: "3D 上海外滩新年无人机光影剧场"
name_en: "3D Shanghai Bund New Year Drone Cinema"
rounded: "full"
colors:
  warm_obsidian_sky: "#070911"
  twilight_slate_glass: "#111626"
  champagne_gold: "#F2CF7E"
  festive_vermilion: "#D9383A"
  amber_candlelight: "#F5A142"
  silk_ivory: "#F6EFE2"
  river_mist_silver: "#A9B4C7"
  hairline_gilt_border: "#2A3248"
typography:
  display_serif_for_brand_masthead_celebration_toast_titles_and_keepsake_poster_headline: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  interface_sans_for_controls_studio_drawer_forms_pills_and_keepsake_wish_notes: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  tabular_monospace_for_dynamic_midnight_countdown_drone_telemetry_count_and_export_timer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全屏满幅 100vw x 100dvh 3D 视口画布，桌面端外侧 HUD 留白 16px（390px 移动端 12px），顶栏高度 52px，右侧可收起工作室抽屉宽度 360px，移动端可点控件触控区不小于 44px。"
radius: "HUD 玻璃卡片与抽屉容器使用克制的 12px 建筑感圆角，阵型与机位胶囊按钮使用 9999px 全圆胶囊，输入框与导出操作按钮使用 8px 圆角。"
---

# 3D 上海外滩新年无人机光影剧场 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖黑曜石夜空** `#070911` — 主夜空画布、深邃江面底色与视口基础背景。
- **暮色板岩玻璃** `#111626` — 半透明磨砂 HUD 面板、工作室抽屉表面与底部胶囊托盘底色。
- **香槟鎏金** `#F2CF7E` — 主品牌发光强调色、无人机核心亮度、建筑洗墙暖光与激活态高亮。
- **节庆朱砂** `#D9383A` — 辅助节庆点睛色，用于宫灯丝绸内光、金凤尾羽渐变与「预演零点」主按钮辉光。
- **琥珀烛火** `#F5A142` — 滨江复古路灯、历史建筑暖窗、游船江面倒影与烟花余烬光色。
- **丝绒象牙白** `#F6EFE2` — 标题、倒计时数字与激活态控件的高对比度主文字色。
- **江雾银灰** `#A9B4C7` — 满足 WCAG AA 对比度的辅助标签、机位遥测信息与非激活态控件文字。
- **细线鎏金描边** `#2A3248` — 勾勒玻璃 HUD 控件、抽屉区块分隔与输入框的 1px 精致细边框。

## 字体排版
- **品牌刊头、庆典飘带标题与纪念海报主标题展示衬线体** — Cormorant Garamond（OFL），字重 500/600/700。请自托管字体文件。
- **交互控件、抽屉表单、阵型胶囊与祝福语界面无衬线体** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **动态零点倒计时、无人机编队计数与录屏计时等宽字体** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全屏满幅 100vw x 100dvh 3D 视口画布，桌面端外侧 HUD 留白 16px（390px 移动端 12px），顶栏高度 52px，右侧可收起工作室抽屉宽度 360px，移动端可点控件触控区不小于 44px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化 WebGL Three.js 建筑几何、自定义 GLSL 江面与摩天楼灯光着色器、程序化 Canvas 径向光晕精灵、实例化 500 无人机光学矩阵与 SVG 图标——零外部图片或视频文件。

## 形状与圆角
- 圆角规范：HUD 玻璃卡片与抽屉容器使用克制的 12px 建筑感圆角，阵型与机位胶囊按钮使用 9999px 全圆胶囊，输入框与导出操作按钮使用 8px 圆角。（规范档位：`full`）

## 动效语言
- 每当 500 架无人机在倒计时、翔凤、宫灯、锦绣牡丹与定制 3D 天幕字之间切换时，执行带错峰相位盘旋的临界阻尼 3D 弹簧变阵（1.8s–2.4s）。
- 4 组导演机位之间采用平滑三次贝塞尔缓动切换（1.4s），叠加细腻电影手持微飘感并允许用户随时通过 OrbitControls 接管视角。
- 自定义 GLSL 动态江面波纹反射着色器，带菲涅尔夜空倒影与沿样条航道连续滑行的暖光游船尾迹。
- 10 秒「预演零点」高潮序列与 3D 无人机倒数数字、呼吸脉动光环、掠空金色探照灯、垂柳星雨粒子及摩天楼光波涌动严格同步。
- 全面尊重 prefers-reduced-motion，在减弱动效模式下抑制机位漂移、放缓粒子盘旋速度并以利落透明度渐变切换面板。

## 品牌语气
建筑级暗夜奢华：沉静、璀璨、富有仪式感与电影张力——黑曜石暮色的静谧被香槟金、朱砂丝绸与共鸣青铜钟声温柔点亮。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-shanghai-bund-new-year-drone-cinema · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
