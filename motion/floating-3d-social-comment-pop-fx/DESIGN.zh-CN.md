---
name: "悬浮 3D 社交评论弹入动效"
name_en: "Floating 3D Social Comment Pop FX"
rounded: "full"
colors:
  daylight_porcelain_mist: "#EEF3FA"
  periwinkle_glass_wash: "#D4E2FF"
  warm_apricot_bloom: "#FFE0CC"
  frosted_acrylic_white: "#FFFFFF"
  deep_cobalt_ink: "#121B2E"
  cool_slate_caption: "#5B6B85"
  electric_iris: "#5B5CE6"
  coral_heart_pulse: "#FF4D6D"
  sunburst_highlighter: "#FFE066"
  obsidian_smoked_glass: "#0B0F1A"
typography:
  comment_body_author_names: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  corner_dock_editor_controls: { family: "Inter", weights: [400, 500, 600] }
  author_handles_counters_code_export: { family: "JetBrains Mono", weights: [500, 700] }
spacing: "零冗余 100vw x 100vh 全视口纯舞台（overflow-hidden）。响应式高 DPI 画布占据视口 90% 以上，围绕三张悬浮玻璃卡片留出充裕光学边距确保柔和体积投影绝不被裁切；右下角控制坞距视口边缘 16px。"
radius: "前景主磨砂卡片采用饱满触感 28px 超椭圆圆角，悬浮回复卡片采用 20px 圆角，互动徽章与角落控制坞采用全圆角 9999px 胶囊。"
---

# 悬浮 3D 社交评论弹入动效 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **晨光瓷雾白** `#EEF3FA` — 晨光磨砂浅色舞台主画布底色
- **长春花柔光蓝** `#D4E2FF` — 左上方柔和环境折射光球，为半透明亚克力卡片提供光学衬托
- **暖杏晨晕** `#FFE0CC` — 右下方暖色调折射光球，增添表现力十足的晨光景深
- **磨砂亚克力白** `#FFFFFF` — 叠层半透明卡片主体（78%–88% 不透明度）与 1.5px 锐利镜面高光内描边
- **深钴墨色** `#121B2E` — 主评论正文与高对比作者姓名排版色（达到 WCAG AAA 级可读性）
- **冷岩灰注记** `#5B6B85` — 作者 @handle、次级回复数量与克制的元信息胶囊文字
- **电光鸢尾紫** `#5B5CE6` — 认证星芒徽章、程序化头像渐变环与赞同高亮强调色
- **珊瑚心动红** `#FF4D6D` — 动态红心互动胶囊填充、计数爆发徽标与上浮微心粒子
- **晨曦荧光黄** `#FFE066` — 顺滑扫过主评论关键词背后的动态马克笔笔触色
- **烟熏曜石黑** `#0B0F1A` — 可在控制坞实时切换的深色玻璃舞台备选底色

## 字体排版
- **评论正文与作者名称** — Plus Jakarta Sans（OFL），字重 500/600/700。请自托管字体文件。
- **角落控制坞与编辑控件** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **账号标识、计数器与代码导出** — JetBrains Mono（OFL），字重 500/700。请自托管字体文件。

## 间距与布局
- 间距系统：零冗余 100vw x 100vh 全视口纯舞台（overflow-hidden）。响应式高 DPI 画布占据视口 90% 以上，围绕三张悬浮玻璃卡片留出充裕光学边距确保柔和体积投影绝不被裁切；右下角控制坞距视口边缘 16px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 代码程序化绘制的 HTML5 Canvas 2D 磨砂亚克力玻璃层、多层柔和体积投影、径向色域折射光球、斜向玻璃流光反射、抽象几何渐变头像（零真实人物照片、零真实社交品牌图标）、弧形线索连线、马克笔高亮笔触与漂浮爱心粒子。零外部图片或 CDN 请求。

## 形状与圆角
- 圆角规范：前景主磨砂卡片采用饱满触感 28px 超椭圆圆角，悬浮回复卡片采用 20px 圆角，互动徽章与角落控制坞采用全圆角 9999px 胶囊。（规范档位：`full`）

## 动效语言
- 确定性 6.0 秒（60fps 共 360 帧）renderAt(t) 时间轴循环，拖动顺滑零漂移并干净首尾衔接。
- 首次挂载时从 t = 0.64 起播（开启 prefers-reduced-motion 时定格在清晰的 t = 0.72 展示帧），确保首屏即完整呈现三张带 3D 倾角的亚克力卡片、已扫过的荧光黄关键词高亮与轻盈上升的微心粒子，随后从 t = 0.00 完整循环。
- t = 0.00 至 0.20：主磨砂卡片带阻尼弹性过冲向上跃入中央焦平面，轻微 3D 透视倾角回正，柔和投影动态舒展，同时一道斜向白色镜面玻璃流光扫过卡片倒角。
- t = 0.16 至 0.34：两张次级回复卡片（右上方 @devon_k 与左下方 @sora_labs）弹入错落景深层，由细腻弧形回复连线牵引并呈现微妙反向 3D 倾角视差。
- t = 0.30 至 0.50：略带自然倾斜笔锋的晨曦荧光黄（#FFE066）马克笔从左至右丝滑扫过匹配 [HIGHLIGHT_PHRASE] 的每一处折行片段，且不引起任何文字排版偏移。
- t = 0.46 至 0.80：红心互动胶囊弹性跃动，等宽计数从 [REACTION_COUNT] 的 76% 顺滑滚升至 100%，珊瑚微心与鸢尾星点沿确定性正弦路径轻盈上浮；全部景深层持续保持柔和 3D 悬浮呼吸动势。

## 品牌语气
清透柔和的晨光磨砂玻璃编辑质感遇上轻快有触感的工作室动效——通透、锐利、富有光学层次且零平台杂音。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/floating-3d-social-comment-pop-fx · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
