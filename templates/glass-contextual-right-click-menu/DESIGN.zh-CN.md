---
name: "液态玻璃右键上下文菜单"
name_en: "Glass Contextual Right-Click Menu"
rounded: "full"
colors:
  midnight_obsidian_stage: "#090B10"
  smoked_refractive_glass: "#131722"
  frosted_hover_lift: "#1E2536"
  specular_fresnel_rim: "#D8E4FF"
  glass_hairline_rule: "#273046"
  pure_frost_ink: "#F4F7FF"
  slate_mist_ink: "#8D99B5"
  prism_sky_accent: "#60A5FA"
  spectral_violet_dot: "#A78BFA"
  crimson_destructive_ink: "#F43F5E"
typography:
  menu_action_labels_target_header_submenu_titles_drawer_headings: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  submenu_format_subtitles_action_feedback_controls_ui: { family: "Inter", weights: [400, 500, 600] }
  keyboard_shortcuts_c_d_e_coordinates_tsx_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全屏 100dvh 居中弹性舞台，首屏将一枚锐利折射玻璃右键菜单正中呈现于充裕的 #090B10 午夜黑曜石留白之中。桌面端主菜单宽 280px（内边距 6px，行高 36px-38px），嵌套玻璃子菜单宽 212px 配 8px 间距与宽容悬停桥；390x844 手机端宽 min(312px, calc(100vw - 24px))、子菜单卡内展开、0px 水平溢出；右下角控制胶囊固定于 16px 边距（bottom-4 right-4）。"
radius: "主菜单与二级菜单折射玻璃外壳 16px 圆角配 1px 菲涅耳镜面边；悬停行高亮胶囊 10px 圆角；等宽快捷键键帽 6px 圆角；宝石色彩标签圆点、反馈微徽章与右下角控制胶囊均为 9999px 全圆角。"
---

# 液态玻璃右键上下文菜单 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **午夜黑曜石画布** `#090B10` — 默认 100dvh 均匀纯色舞台背景
- **烟熏折射玻璃** `#131722` — 半透明玻璃主菜单与子菜单核心底色（叠加 84% 透明度与背景模糊）
- **磨砂悬停浮层** `#1E2536` — 悬停与键盘聚焦菜单行胶囊底色及细腻内高光
- **镜面菲涅耳高光边** `#D8E4FF` — 极细 1px 左上玻璃镜面边反光与聚焦微光
- **玻璃细线分隔** `#273046` — 精致 1px 水平操作分组分隔线与快捷键键帽描边
- **冰霜明澈白** `#F4F7FF` — 主菜单项文字、目标栏标题与激活态图标（对比度 >15:1）
- **雾蓝板岩灰** `#8D99B5` — 等宽快捷键字符（⌘C、⌘D、⇧⌘E）、格式副标与标签栏标题（对比度 >6.1:1）
- **棱镜天蓝强调色** `#60A5FA` — 默认选中色彩标签圆点、激活勾选与子菜单焦点强调色
- **光谱紫罗兰圆点** `#A78BFA` — 次级宝石色彩标签圆点与顶缘微妙折射高光
- **绯红警示主色** `#F43F5E` — 危险操作悬停文字、图标高亮与半透明玫瑰悬停底晕

## 字体排版
- **菜单操作项、目标顶栏、子菜单项与抽屉标题** — Plus Jakarta Sans（OFL），字重 500/600/700。请自托管字体文件。
- **子菜单格式副标、操作反馈与 Controls 界面** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **快捷键字符（⌘C、⌘D、⇧⌘E）、坐标与 TSX 代码** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全屏 100dvh 居中弹性舞台，首屏将一枚锐利折射玻璃右键菜单正中呈现于充裕的 #090B10 午夜黑曜石留白之中。桌面端主菜单宽 280px（内边距 6px，行高 36px-38px），嵌套玻璃子菜单宽 212px 配 8px 间距与宽容悬停桥；390x844 手机端宽 min(312px, calc(100vw - 24px))、子菜单卡内展开、0px 水平溢出；右下角控制胶囊固定于 16px 边距（bottom-4 right-4）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码半透明折射玻璃表面、极细菲涅耳高光边、宝石色彩标签圆点、等宽快捷键帽与 Lucide 矢量图标——零位图图片、外部字体或远程 URL。

## 形状与圆角
- 圆角规范：主菜单与二级菜单折射玻璃外壳 16px 圆角配 1px 菲涅耳镜面边；悬停行高亮胶囊 10px 圆角；等宽快捷键键帽 6px 圆角；宝石色彩标签圆点、反馈微徽章与右下角控制胶囊均为 9999px 全圆角。（规范档位：`full`）

## 动效语言
- 右键弹簧重生：210ms cubic-bezier(0.22, 1.28, 0.36, 1) 从点击角点弹性缩放显现（0.93 -> 1.0）并伴随通透淡入。
- 悬停与聚焦高亮滑动：120ms 清脆玻璃胶囊高亮过渡，配图标轻微位移与光学 Web Audio 滴答音。
- 嵌套导出子菜单飞出：170ms cubic-bezier(0.22, 1, 0.36, 1) 水平滑出与缩放绽放，靠近视口右缘自动左翻。
- 色彩标签圆点弹性光环：180ms 弹性外环套住选中宝石圆点并联动顶栏指示点平滑过渡。
- 减弱动态兼容：遵循 prefers-reduced-motion: reduce，菜单重生与子菜单展开切换为干脆的透明淡入，无弹簧过冲。

## 品牌语气
极致锐利午夜玻璃、通透镜面极简主义、桌面仪表精密感与轻盈弹簧动能工艺。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/glass-contextual-right-click-menu · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
