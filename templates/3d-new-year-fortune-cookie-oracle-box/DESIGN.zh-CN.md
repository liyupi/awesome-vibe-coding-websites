---
name: "3D 新年幸运饼干与黄铜灵签礼盒"
name_en: "3D New Year Fortune Cookie Oracle Box"
rounded: "full"
colors:
  warm_obsidian_lacquer: "#0E0B0A"
  smoked_walnut_glass: "#1C1513"
  warm_mulberry_paper: "#F5EAD6"
  champagne_gold_leaf: "#E8C476"
  toasted_biscuit_amber: "#D9933B"
  festive_crimson_wax: "#B8322E"
  ivory_silk_ink: "#F9F3E8"
  charcoal_espresso_ink: "#231A16"
typography:
  editorial_luxury_serif_for_brand_masthead_fortune_slip_headlines_voucher_title_and_2x_keepsake_poster_display: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  warm_handwritten_signature_script_for_sender_sign_offs_and_personal_gift_dedication_accents: { family: "Caveat", weights: [500, 600, 700] }
  refined_ui_sans_for_studio_controls_gift_customizer_fields_ritual_mode_pills_and_mobile_sheets: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  tabular_monospace_for_fortune_seal_numerals_lucky_hex_palette_badges_voucher_redemption_code_and_recording_timer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全屏铺满 100vw x 100dvh 3D 烛光礼桌舞台，桌面端 HUD 外边距 16px（390px 移动端 12px），悬浮顶栏高 52px，右侧可折叠礼盒定制抽屉宽 376px，展开后的暖纸签文卡片宽 380px 并优雅停靠于右侧/中下方，移动端触控目标 >= 44px。"
radius: "磨砂玻璃 HUD 胶囊与定制抽屉采用 14px 柔润圆角，展开的暖桑皮纸签文卡片采用 4px 利落信笺边缘，仪式模式与机位胶囊采用 9999px 胶囊圆角，饰面色块芯片采用 8px 圆角。"
---

# 3D 新年幸运饼干与黄铜灵签礼盒 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖曜黑漆面** `#0E0B0A` — 烛光影棚主背景、漆面桌台基底与深邃暗角衬底。
- **烟熏胡桃玻璃** `#1C1513` — 半透明磨砂 HUD 顶栏、仪式控制坞与可折叠定制抽屉表面。
- **暖桑皮纸** `#F5EAD6` — 展开后的高触感签文卡片、秘密礼券纸面与 2x 典藏海报衬底。
- **香槟金箔** `#E8C476` — 拉丝黄铜签筒高光、饼干金箔点缀、激活态细边框与欢庆星芒。
- **焦糖饼干琥珀** `#D9933B` — 烘焙幸运饼干酥脆表皮色调、摇曳烛焰核心与飞散饼屑高光。
- **节日朱砂火漆** `#B8322E` — 浮雕火漆印章、织锦丝绸桌旗滚边与主操作「掰开 / 摇签」按钮暖色强调。
- **象牙丝绸白** `#F9F3E8` — 深色玻璃 HUD 上的高对比主文案、品牌徽标与激活态控件文字。
- **炭焙浓缩墨** `#231A16` — 印于暖桑皮纸签文与典藏海报上的高对比衬线标题与正文油墨色。

## 字体排版
- **品牌主标、签文大标题、礼券标题与 2x 典藏海报展示衬线体** — Cormorant Garamond（OFL），字重 500/600/700。请自托管字体文件。
- **赠礼人落款与个人寄语点缀手写体** — Caveat（OFL），字重 500/600/700。请自托管字体文件。
- **工坊控件、礼盒定制表单、模式切换胶囊与移动端抽屉无衬线体** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **签号编号、幸运色卡 HEX 标签、礼券核销码与录制计时等宽体** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全屏铺满 100vw x 100dvh 3D 烛光礼桌舞台，桌面端 HUD 外边距 16px（390px 移动端 12px），悬浮顶栏高 52px，右侧可折叠礼盒定制抽屉宽 376px，展开后的暖纸签文卡片宽 380px 并优雅停靠于右侧/中下方，移动端触控目标 >= 44px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化 Three.js 精雕 3D 幸运饼干双半壳、凹槽拉丝黄铜签筒、18 支竹制灵签、烛光胡桃漆面托盘、Canvas2D 烘焙气孔凹凸/粗糙度与织锦丝绸贴图、程序化影棚反射环境及内联 SVG 火漆印章 + Lucide 图标——零外部媒体 URL。

## 形状与圆角
- 圆角规范：磨砂玻璃 HUD 胶囊与定制抽屉采用 14px 柔润圆角，展开的暖桑皮纸签文卡片采用 4px 利落信笺边缘，仪式模式与机位胶囊采用 9999px 胶囊圆角，饰面色块芯片采用 8px 圆角。（规范档位：`full`）

## 动效语言
- 3D 幸运饼干支持指针横向拉扯张力物理：水平拖拽拉伸折缝时呈现阻尼弹性形变、暖琥珀裂缝微光，越过阈值后干脆折断并释放翻滚饼干半壳与 48+ 枚弹跳金色饼屑。
- 浮雕拉丝黄铜签筒支持拖拽摇晃弹簧振荡，18 支竹制鎏金灵签随摇动产生真实碰撞起伏，直至选中朱砂金顶灵签优雅弧线落于丝绸托盘。
- 持续 60fps 有机烛焰 Shader 调制，细腻带动拉丝黄铜、金箔与织锦丝绸上的高光流动。
- 触感十足的 320ms 暖纸丝绸签文舒展动画与可点击朱砂火漆破封动效，顺滑展开隐藏赠礼人礼券。
- Tabletop Hero、Macro Biscuit、Candlelit Orbit、Overhead Tray 四视角间 1.2s 阻尼缓动过渡；完整支持 prefers-reduced-motion，平稳收敛烛火抖动、浮尘与转场。

## 品牌语气
暖调烛光传世奢华：焙烤金箔触感、拉丝黄铜包浆、手作桑皮纸温润、节日朱砂火漆与从容雅致的欢庆仪式感。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-new-year-fortune-cookie-oracle-box · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
