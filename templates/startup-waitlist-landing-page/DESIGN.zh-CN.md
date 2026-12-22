---
name: "创业公司等候名单落地页"
name_en: "Startup Waitlist Landing Page"
colors:
  void_black: "#0B0C10"
  coal: "#12141A"
  graphite: "#1B1E26"
  bone: "#EDEEF0"
  ash: "#8B909C"
  lime: "#C6F432"
  lime_deep: "#A8D226"
  hairline: "#262A33"
typography:
  display_h1_h2_benefit_titles_the_wordmark_heavy_wide_tracked_archivo: { family: "Archivo", weights: [700, 800] }
  numbers_and_links_the_queue_position_referral_url_stats_row_eyebrow_labels_uppercase: { family: "IBM Plex Mono", weights: [400, 500] }
spacing: "以 8px 为基准单位。容器最大宽度 1040px，居中对齐，两侧内边距桌面端 48px、平板端 32px、640px 以下 20px。单列纵深漏斗流（候补页是转化漏斗，而非宣传画册）。区块上下内边距桌面端 96px、1024px 以下 72px、640px 以下 56px。字号阶梯：H1 clamp(52px, 9vw, 120px) Archivo 800、行高 0.94、字距 -0.03em 全大写；H2 clamp(28px, 4vw, 44px) Archivo 800 全大写、字距 -0.02em；优势卡标题 19px Archivo 700；导语 18px / 1.6 骨白 80%；正文 16px / 1.7（最大行宽 60ch）；眉标 IBM Plex Mono 500 12px 全大写、字距 0.2em 灰烬；图注 IBM Plex Mono 400 13px 灰烬。排队位次为 IBM Plex Mono 500 clamp(72px, 14vw, 160px) 荧光酸橙、tabular-nums。按钮：高度 54px，Archivo 700 15px 全大写、字距 0.06em。加入按钮：荧光酸橙填充、虚空黑文字；次按钮/分享：炭黑底 1px 细线灰边框、骨白文字、悬停石墨灰。输入框：高度 54px，炭黑填充、1px 细线灰边框、16px IBM Plex Mono、聚焦荧光酸橙边框。全局焦点环：2px 荧光酸橙轮廓线，偏移 3px。"
radius: "卡片、按钮、输入框与排队位次卡统一 4px——自带冷冽上线锐度。除受邀横幅外全站不用胶囊圆角。"
---

# 创业公司等候名单落地页 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **虚空黑** `#0B0C10` — 页面主背景、页脚、排队位次卡片底色。
- **炭黑** `#12141A` — 优势卡片、FAQ 卡片、邮箱输入框底色、标签芯片。
- **石墨灰** `#1B1E26` — 悬停表面、输入框聚焦底色、分享行按钮。
- **骨白** `#EDEEF0` — 主文字色：标题、正文、卡片标题。
- **灰烬** `#8B909C` — 辅助文字、图注、眉标、信任提示行。
- **荧光酸橙** `#C6F432` — 唯一强调色：加入按钮、排队位次数字、邀请链接、焦点环、Canvas 高亮点阵、统计数字。
- **深酸橙** `#A8D226` — 按钮悬停、位次跳动微亮、选中状态。
- **细线灰** `#262A33` — 1px 细分割线、卡片边框、输入框边框、分隔线。

## 字体排版
- **展示标题：H1、H2、优势标题、品牌文字标识——厚重宽字距的 Archivo** — Archivo（OFL），字重 700/800。请自托管字体文件。
- **数字与链接：排队位次、邀请 URL、数据条、大写眉标** — IBM Plex Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：以 8px 为基准单位。容器最大宽度 1040px，居中对齐，两侧内边距桌面端 48px、平板端 32px、640px 以下 20px。单列纵深漏斗流（候补页是转化漏斗，而非宣传画册）。区块上下内边距桌面端 96px、1024px 以下 72px、640px 以下 56px。字号阶梯：H1 clamp(52px, 9vw, 120px) Archivo 800、行高 0.94、字距 -0.03em 全大写；H2 clamp(28px, 4vw, 44px) Archivo 800 全大写、字距 -0.02em；优势卡标题 19px Archivo 700；导语 18px / 1.6 骨白 80%；正文 16px / 1.7（最大行宽 60ch）；眉标 IBM Plex Mono 500 12px 全大写、字距 0.2em 灰烬；图注 IBM Plex Mono 400 13px 灰烬。排队位次为 IBM Plex Mono 500 clamp(72px, 14vw, 160px) 荧光酸橙、tabular-nums。按钮：高度 54px，Archivo 700 15px 全大写、字距 0.06em。加入按钮：荧光酸橙填充、虚空黑文字；次按钮/分享：炭黑底 1px 细线灰边框、骨白文字、悬停石墨灰。输入框：高度 54px，炭黑填充、1px 细线灰边框、16px IBM Plex Mono、聚焦荧光酸橙边框。全局焦点环：2px 荧光酸橙轮廓线，偏移 3px。
- 圆角：卡片、按钮、输入框与排队位次卡统一 4px——自带冷冽上线锐度。除受邀横幅外全站不用胶囊圆角。

## 动效语言
- 缓动曲线：--ease-out cubic-bezier(0.22, 0.61, 0.36, 1) 用于显现与位次计数；--ease-io cubic-bezier(0.65, 0, 0.35, 1) 用于排队卡切换与 FAQ 展开。利落干脆，绝不卖萌。
- DotField：约 140 颗点的 Canvas 画布按缓慢二维噪点漂移；靠近光标的点向荧光酸橙提亮并轻柔排斥。60fps rAF 循环在标签页隐藏时暂停；prefers-reduced-motion 下渲染静态单帧。点阵绝不干扰阅读（最高 40% 不透明度，文字区域叠盖虚空黑径向渐变）。
- H1：词语从 translateY(28px) 和 opacity 0 以 90ms 交错、600ms --ease-out 升起；句末荧光酸橙句点在主标题落位后像光标般闪烁一次（180ms 透明度切换，仅一次）。
- 邮箱表单：校验失败时输入框轻晃 4px 一次并以荧光酸橙显示行内提示（配色表中无红色）；提交后按钮文案切换为「正在排号…」600ms，随后表单区以 300ms --ease-io 滑动切换为 SpotCard。
- SpotCard：排队位次在 900ms --ease-io 内从稍高几位递减落定至最终号段（像机械计数器落稳，而非老虎机乱转）；每次复制或分享邀请链接，位次在 240ms 内前移 3 位并伴随荧光酸橙微闪；复制按钮切换为「已复制 ✓」持续 1400ms。
- 优势卡片：按 90ms 交错上浮 6px 显现；图标在首次入视口时执行一次描边绘制（stroke-dashoffset）。
- 数据条：统计数字在入视口时向上计数一次（700ms），随后静止；「（示例数据）」标注不做动画。
- FAQ 手风琴：高度 0 到 auto、透明度 0 到 1，耗时 260ms --ease-io；加号图标旋转 45 度变为关闭叉号。
- 受邀横幅（存在 ?ref= 时）：页面加载时从顶栏下方滑出一次，支持手动关闭。
- 链接：.link-draw 在悬停和 focus-visible 时用 250ms 生长出 1px 荧光酸橙下划线。
- prefers-reduced-motion: reduce —— DotField 静态单帧、禁用数字跳动（直接显示终值）、禁用抖动与交错显现；保留颜色与边框悬停变化。在 index.css 中使用 CSS @media，并在组件中结合 Motion 的 useReducedMotion。

## 视觉与图像风格
无摄影图、无图库素材、无外部图片——全部元素由代码绘制。DotField Canvas 背景是唯一的环境视觉；优势图标用 Lucide；排队进度尺是纤细的 SVG 进度线；分享图标采用通用 Lucide 图标（Link2、Mail、MessageCircle）——绝不使用真实社交平台 Logo。全页叠加极轻的 CSS 颗粒纹理（3% 不透明度重复径向渐变）防止纯黑背景色阶断层。图标仅用 lucide-react，描边宽度 2。

## 品牌语气
冷幽默而笃定，像一份很有个性的 README 文档。短句利落、每屏点缀一句冷笑话、零感叹号、绝不用“颠覆性”之类套话。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/startup-waitlist-landing-page · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
