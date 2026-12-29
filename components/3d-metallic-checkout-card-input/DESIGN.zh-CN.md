---
name: "3D 金属质感结账卡片输入组件"
name_en: "3D Metallic Checkout Card Input"
rounded: "full"
colors:
  pure_obsidian_stage: "#07080B"
  matte_carbon_tray: "#101218"
  anodized_alloy_core: "#171A23"
  recessed_input_well: "#0B0D12"
  chamfered_steel_rim: "#272C38"
  brushed_champagne_gold: "#D6B676"
  gilded_highlight_cream: "#F0DCAC"
  platinum_titanium_ink: "#F2F4F8"
  slate_alloy_muted: "#8891A4"
  signal_emerald_verified: "#34D399"
typography:
  card_issuer_wordmark_network_titles_drawer_headings: { family: "Space Grotesk", weights: [500, 600, 700] }
  form_labels_helper_controls_status_badges: { family: "Inter", weights: [400, 500, 600] }
  embossed_card_number_expiry_cvv_tsx_code_snippet: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全视口 100dvh 居中弹性布局摄影棚舞台，在均一纯色 #07080B 上将整套结账卡片组件严格居中并保留充裕暗黑画廊留白。1440x900 桌面端整套组件保持真实可复用比例（宽 448px、高约 536px）：悬浮 3D 金属卡宽 396px、高 248px（1.596 ISO 比例）居中承托于 448px 哑光曜石输入托盘正上方（20px 内边距、14px 纵向字段间距、44px 高输入框）。390x844 移动端自适应至 calc(100vw - 28px)，卡片按 aspect-[1.586/1] 等比缩放，触控目标 >=44px 且 0px 横向溢出。右下角舞台控件容器严格距边 16px（bottom-4 right-4）。"
radius: "3D 金属支付卡 18px 倒角圆角配 1px 内镜面高光环，哑光曜石结账托盘 20px 圆角，内凹输入框与确认按钮 10px 圆角，卡组织预设胶囊与右下角悬浮控件条 9999px 全圆角，Controls 浮层 16px 圆角，Code 抽屉左侧 14px 圆角。"
---

# 3D 金属质感结账卡片输入组件 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **纯曜石舞台底** `#07080B` — 满屏 100dvh 均一纯色摄影棚画布底色，零背景渐变或条纹干扰
- **哑光碳纤维托盘** `#101218` — 位于悬浮 3D 金属卡片下方的紧凑内凹结账输入容器表面
- **阳极氧化合金卡芯** `#171A23` — 立体金属卡片主体基色，叠加各向异性拉丝金属镜面高光
- **内凹输入槽深墨** `#0B0D12` — 暗色内嵌输入框底面与卡背 CVV 镂空视窗底色
- **精密倒角钢边** `#272C38` — 1px 金属外框细线、字段分隔线与微弱内倒角高光线
- **拉丝香槟金** `#D6B676` — 核心奢华强调色，用于卡背磁条、Aurelia 徽标、蚀刻芯片光泽及聚焦描边
- **鎏金奶油高光** `#F0DCAC` — 卡片斜切倒角棱边与拉丝金磁条中心的峰值金属反光点
- **铂金钛白墨** `#F2F4F8` — 高对比度浮雕卡号数字、主输入文本与持卡人排版色
- **灰岩合金次级字** `#8891A4` — 微型大写字段标签（CARD NUMBER、CARDHOLDER、EXPIRES、CVV）及辅助说明
- **翡翠绿校验态** `#34D399` — 实时卡号格式校验通过指示灯与授权完成确认徽章

## 字体排版
- **发卡机构标识、卡组织标题与抽屉标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **表单标签、控件说明与状态徽章** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **浮雕卡号、有效期、CVV 及 TSX 代码片段** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全视口 100dvh 居中弹性布局摄影棚舞台，在均一纯色 #07080B 上将整套结账卡片组件严格居中并保留充裕暗黑画廊留白。1440x900 桌面端整套组件保持真实可复用比例（宽 448px、高约 536px）：悬浮 3D 金属卡宽 396px、高 248px（1.596 ISO 比例）居中承托于 448px 哑光曜石输入托盘正上方（20px 内边距、14px 纵向字段间距、44px 高输入框）。390x844 移动端自适应至 calc(100vw - 28px)，卡片按 aspect-[1.586/1] 等比缩放，触控目标 >=44px 且 0px 横向溢出。右下角舞台控件容器严格距边 16px（bottom-4 right-4）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码精制 SVG 与 CSS 金属光学表面：原创激光蚀刻几何接触芯片 SVG、非接触感应波纹 SVG、三款完全原创虚构卡组织几何徽标（Aurelia 双新月星芒、Meridian 交错轨道菱环、Solstice 放射八边形）、微斜纹签名安全带、背面全息防伪印章 SVG、各向异性 CSS 拉丝金属渐变与 Lucide 图标（零照片、零位图、零外部网络资源）。

## 形状与圆角
- 圆角规范：3D 金属支付卡 18px 倒角圆角配 1px 内镜面高光环，哑光曜石结账托盘 20px 圆角，内凹输入框与确认按钮 10px 圆角，卡组织预设胶囊与右下角悬浮控件条 9999px 全圆角，Controls 浮层 16px 圆角，Code 抽屉左侧 14px 圆角。（规范档位：`full`）

## 动效语言
- 指针跟随 3D 透视倾斜：指针掠过金属卡面时平滑插值驱动 rotateX（+/-11deg）与 rotateY（+/-13deg），同步牵引各向异性定向高光光泽沿拉丝合金表面游走，移出后优雅回正。
- CVV 聚焦自动 180 度沿 Y 轴 3D 翻卡：聚焦 CVV 输入框或点击翻转按钮时，卡片在 620ms cubic-bezier(0.22, 1, 0.36, 1) 下平滑旋转 180deg 并严格分离正背面，露出拉丝香槟金磁条并以柔和香槟金描边高亮实时 CVV 数字；聚焦正面字段自动翻回 0deg。
- 实时活跃字段光学聚焦框：聚焦卡号、持卡人或有效期字段时，卡片正面对应实时区域浮现 1px 香槟金细线高亮框，强化空间对应感。
- 卡组织徽标交叉淡入：输入匹配 Aurelia（4）、Meridian（5）或 Solstice（6/3）的前缀时，原创 SVG 徽标在 200ms 内完成缩放交叉淡入并微调副高光棱边。
- 本地授权确认流光扫屏：点击确认按钮触发 500ms 香槟金金属光泽扫过卡面，按钮切换为翡翠绿已授权完成态并附一键重置。
- 手势门控 Web Audio 触觉声学：输入时 10ms 机械按键轻响、180deg 翻卡时 120ms 滤波金属扫风声、授权确认时双谐波和弦，严格遵循静音开关与 prefers-reduced-motion。

## 品牌语气
克制奢华、深邃曜石暗黑模式、精密机加工香槟金质感与克制的实体触觉工艺。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-metallic-checkout-card-input · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
