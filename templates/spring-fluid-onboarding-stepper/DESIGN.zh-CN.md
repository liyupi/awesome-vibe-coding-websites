---
name: "弹性流变新手引导步骤器"
name_en: "Spring Fluid Onboarding Stepper"
rounded: "full"
colors:
  pure_studio_white: "#FFFFFF"
  soft_bento_cloud: "#F8FAFC"
  crisp_hairline_slate: "#E5E7EB"
  crisp_charcoal_ink: "#111827"
  friendly_slate_muted: "#64748B"
  electric_cobalt_accent: "#2563EB"
  joyful_coral_swatch: "#FF5A36"
  spring_mint_swatch: "#10B981"
  playful_violet_swatch: "#7C3AED"
  sunbeam_amber_swatch: "#F59E0B"
typography:
  step_titles_role_tile_names_cta_buttons_drawer_headings: { family: "Plus Jakarta Sans", weights: [500, 600, 700, 800] }
  step_helper_captions_workspace_input_badge_text_controls_ui: { family: "Inter", weights: [400, 500, 600] }
  live_workspace_url_slug_preview_step_counter_tsx_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全屏 100dvh 居中弹性舞台，将一枚明快纯白 Bento 新手引导卡正中置于充裕的 #FFFFFF 画廊留白之中。桌面端宽 clamp(448px, 38vw, 512px)，内边距 24px，垂直间距 16px，触控目标 >=44px；390x844 手机端宽 calc(100vw - 24px)、内边距 18px、0px 水平溢出；右下角控制胶囊固定于 16px 边距（bottom-4 right-4）。"
radius: "纯白 Bento 卡片外壳 24px 圆角配 1px 极细边线；内部 Bento 子块（角色卡、色卡、汇总预览卡）16px 圆角；工作区输入框与徽章按钮 12px 圆角；弹性变形步骤胶囊、URL 徽章、主 CTA 按钮与右下角控制胶囊均为 9999px 全圆角。"
---

# 弹性流变新手引导步骤器 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **纯白画廊舞台** `#FFFFFF` — 默认 100dvh 均匀纯色舞台背景与卡片主表面
- **柔云便当托盘** `#F8FAFC` — 徽章选择器凹槽、URL 预览胶囊、角色卡片与汇总预览底色
- **锐利细线灰** `#E5E7EB` — 1px 卡片外边框、分隔线、输入框描边与未激活进度轨道
- **明晰炭黑主字** `#111827` — 步骤标题、工作区输入文字、选中角色标题与主界面文本（对比度 >16:1）
- **亲和石板副色** `#64748B` — 步骤说明、域名前缀、辅助标签与步数计数器（对比度 >4.8:1）
- **电光钴蓝默认主色** `#2563EB` — 默认激活主题强调色，驱动变形进度条、主按钮、选中徽章与聚焦环
- **欢悦珊瑚橙色卡** `#FF5A36` — 可选暖珊瑚主题配色与礼花彩带强调色
- **春日薄荷绿色卡** `#10B981` — 可选薄荷绿主题配色、已完成步骤勾选与就绪徽章
- **灵动紫罗兰色卡** `#7C3AED` — 可选鲜亮紫主题配色与礼花高光色
- **向日琥珀金色卡** `#F59E0B` — 可选暖金盏主题配色与庆祝星光强调色

## 字体排版
- **步骤主标题、角色卡名称、主按钮与抽屉标题** — Plus Jakarta Sans（OFL），字重 500/600/700/800。请自托管字体文件。
- **步骤辅助说明、工作区输入框、徽章文案与 Controls 界面** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **实时工作区 URL 短链预览、步骤计数与 TSX 代码** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全屏 100dvh 居中弹性舞台，将一枚明快纯白 Bento 新手引导卡正中置于充裕的 #FFFFFF 画廊留白之中。桌面端宽 clamp(448px, 38vw, 512px)，内边距 24px，垂直间距 16px，触控目标 >=44px；390x844 手机端宽 calc(100vw - 24px)、内边距 18px、0px 水平溢出；右下角控制胶囊固定于 16px 边距（bottom-4 right-4）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码 Bento 卡片表面、几何矢量工作区徽章、实时交互主题色卡、本地 HTML5 Canvas 礼花与 Lucide 矢量图标——零位图图片、外部字体或远程 URL。

## 形状与圆角
- 圆角规范：纯白 Bento 卡片外壳 24px 圆角配 1px 极细边线；内部 Bento 子块（角色卡、色卡、汇总预览卡）16px 圆角；工作区输入框与徽章按钮 12px 圆角；弹性变形步骤胶囊、URL 徽章、主 CTA 按钮与右下角控制胶囊均为 9999px 全圆角。（规范档位：`full`）

## 动效语言
- 弹性变形步骤进度条：320ms cubic-bezier(0.22, 1.24, 0.36, 1) 激活胶囊宽度弹性延展并伴随跨 4 步丝滑进度填充。
- 方向感知弹簧步骤滑移：300ms 匹配前进/后退方向的水平滑移（+/-28px）与透明交叉淡入。
- 触感卡片与色卡回弹：180ms 清脆按压微缩（scale 0.96）及徽章、色卡、角色选中时的弹性勾选弹出。
- 第 4 步本地 Canvas 礼花绽放：60fps 几何彩带与圆点喷发，具备真实重力与轻盈飘舞并严格收束于卡片边界内。
- 减弱动态兼容：遵循 prefers-reduced-motion: reduce，将弹簧滑移与粒子礼花替换为干脆的即时淡入与静态庆祝徽章。

## 品牌语气
明快愉悦、纯白画廊质感、趣味触感 Bento 几何、弹性弹簧温度与极简克制。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/spring-fluid-onboarding-stepper · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
