---
name: "3D 香槟塔午夜举杯交互工坊"
name_en: "3D Champagne Tower Midnight Toast Toy"
rounded: "full"
colors:
  deep_midnight_obsidian: "#070910"
  smoked_crystal_glass: "#131722"
  luminous_champagne_gold: "#F2CA6B"
  effervescent_amber_fizz: "#E5A63E"
  refractive_ice_crystal: "#E8F1FA"
  festive_velvet_crimson: "#B62D38"
  ivory_ballroom_ink: "#F8F4EC"
  silver_slate_telemetry: "#9DA7BC"
typography:
  opulent_editorial_serif_for_brand_masthead_toast_card_headline_bottle_crest_and_2x_keepsake_poster: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  expressive_calligraphic_script_for_personal_host_signatures_and_warm_toast_flourishes: { family: "Caveat", weights: [500, 600, 700] }
  crisp_geometric_sans_for_hud_controls_drawer_inputs_cuv_e_selectors_and_mobile_sheets: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  tabular_monospace_for_dynamic_midnight_countdown_numerals_tier_fill_meter_and_webm_recording_timer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全屏铺满 100vw x 100dvh 3D 宴会厅香槟塔舞台，桌面端 HUD 外边距 16px（390px 移动端 12px），悬浮磨砂水晶顶栏高 52px，右侧可折叠祝酒工坊抽屉宽 376px，展开时的优雅祝酒贺卡宽 368px，移动端触控目标 >= 44px。"
radius: "磨砂水晶 HUD 胶囊、祝酒贺卡与工坊抽屉采用 16px 柔滑圆角；机位胶囊与欢庆主触发按钮采用 9999px 胶囊圆角；特酿色卡与表单输入框采用 8px 圆角。"
---

# 3D 香槟塔午夜举杯交互工坊 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **深邃午夜黑曜** `#070910` — 烛光宴会厅主视口背景、底座核心与深暗奢华暗角衬底。
- **烟熏水晶玻璃** `#131722` — 半透明磨砂玻璃 HUD 顶栏、祝酒操作坞、祝酒贺卡与可折叠工坊抽屉底色。
- **璀璨香槟金** `#F2CA6B` — 主体香槟酒液高光、黄铜瓶塞铁丝、激活态细线描边与金色箔片彩纸。
- **微泡琥珀金** `#E5A63E` — 浓郁倾泻酒液丝带、暖调吊灯光斑高光与塔底焦散流光。
- **折射冰晶白** `#E8F1FA` — 利落切面水晶杯口菲涅尔高光、碰杯星芒闪耀与细腻泡沫光点。
- **节日丝绒深红** `#B62D38` — 酒瓶纹章印记点缀、深红金箔彩纸丝带与「午夜齐敬」欢庆暖红强调。
- **象牙宴会白** `#F8F4EC` — 高对比主展示衬线标题、倒计时数字与清晰可读的 HUD 文案。
- **银灰遥测石板** `#9DA7BC` — 次级状态说明、特酿风味标签与非激活态控件文字，保持 WCAG AA 级对比度。

## 字体排版
- **品牌主标、祝酒贺卡标题、酒瓶徽标与 2x 典藏海报奢华衬线体** — Cormorant Garamond（OFL），字重 500/600/700。请自托管字体文件。
- **东道主个人署名与温暖祝酒花体手写体** — Caveat（OFL），字重 500/600/700。请自托管字体文件。
- **HUD 控件、抽屉表单、特酿选择器与移动端面板现代无衬线体** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **动态午夜倒计时数字、塔层注满进度与 WebM 录制计时等宽体** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全屏铺满 100vw x 100dvh 3D 宴会厅香槟塔舞台，桌面端 HUD 外边距 16px（390px 移动端 12px），悬浮磨砂水晶顶栏高 52px，右侧可折叠祝酒工坊抽屉宽 376px，展开时的优雅祝酒贺卡宽 368px，移动端触控目标 >= 44px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化 Three.js 精雕 30 杯四层水晶香槟塔、祖母绿香槟瓶与 Canvas2D 浮雕羊皮纸酒标、自定义 GLSL 金色酒液倾泻与微气泡 Shader、吊灯光斑反射、金箔彩纸及 Lucide / SVG 纹饰——零外部媒体 URL。

## 形状与圆角
- 圆角规范：磨砂水晶 HUD 胶囊、祝酒贺卡与工坊抽屉采用 16px 柔滑圆角；机位胶囊与欢庆主触发按钮采用 9999px 胶囊圆角；特酿色卡与表单输入框采用 8px 圆角。（规范档位：`full`）

## 动效语言
- 交互式向上拖拽开塞物理，具备弹性铁丝笼阻力、升腾气压微雾、旋转冲天飞塞、增压泡沫喷溅与 160+ 片飘落 3D 金箔彩纸丝带。
- 精细编排的四层鎏金香槟倾泻瀑布：平滑倾瓶引导金流自第 1 层（1 杯）→ 第 2 层（4 杯）→ 第 3 层（9 杯）→ 第 4 层（16 杯）逐级漫溢，抬升发光液面并令 600+ 颗实例化微气泡持续上涌。
- 高触感 Clink Glasses 举杯碰杯动效，两只前景满盈水晶杯轻盈碰击，绽放折射星芒、晃动液面涟漪与金色火花。
- 一气呵成的 5 秒 Midnight Toast 倒计时盛典，同步衔接开塞、四层满斟倾泻、金箔彩纸雨与水晶碰杯高潮。
- Tower Hero、Cork & Apex、Crystal Cascade、Banquet Orbit 四机位间 1.2s 阻尼缓动过渡；完整遵循 prefers-reduced-motion。

## 品牌语气
华丽午夜黑领结盛宴：璀璨切面水晶折射、温润香槟金起泡光泽、烛光黑曜石纵深、清脆声学愉悦与从容欢愉的盛典格调。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-champagne-tower-midnight-toast-toy · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
