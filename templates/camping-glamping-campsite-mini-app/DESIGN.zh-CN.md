---
name: "森林野奢露营与营位预订小程序"
name_en: "Camping & Glamping Campsite Mini-App"
rounded: "full"
colors:
  sunlit_field_parchment: "#F5EFE4"
  warm_cream_cardstock: "#FCF9F3"
  deep_spruce_ink: "#172B22"
  woodland_moss_slate: "#55685C"
  evergreen_pine: "#1F5A42"
  campfire_terracotta: "#C85A32"
  creek_slate_blue: "#3D6E7B"
  starlight_brass: "#B8862D"
typography:
  editorial_headings_pitch_names_and_pass_title: { family: "Fraunces", weights: [500, 600, 700] }
  body_copy_navigation_tabs_and_filter_pills: { family: "Plus Jakarta Sans", weights: [400, 500, 600] }
  coordinates_nightly_rates_bortle_ratings_and_gate_pin: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "390px 移动外壳内遵循 4px 编辑网格：左右 16px 边距、12px 卡片间距、16px 卡片内边距，所有地图坐标针、筛选胶囊、步进器与底部导航触控热区不小于 44px。桌面端（>640px）采用 48px 视口留白，居中排布 420px 左侧指南控制栏与 390px 建筑感移动视口外壳，栏距 56px。"
radius: "暖乳卡纸卡片 16px、内部编辑插画与装备图块 12px、区域筛选胶囊与通行证徽标 9999px、上滑预订抽屉顶部圆角 24px、桌面端移动展台容器外圆角 34px。"
---

# 森林野奢露营与营位预订小程序 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖阳原野羊皮纸** `#F5EFE4` — 移动外壳主温润纸感底色与桌面编辑舞台基调
- **暖乳卡纸表面** `#FCF9F3` — 抬升态营位卡、装备套装卡片与穿孔通行证纸面
- **深云杉墨绿** `#172B22` — 编辑感衬线标题、等高线描边、主正文与高对比度边框
- **林地苔藓岩灰** `#55685C` — 辅助说明、海拔元数据、未选中标签与地图注记
- **常青冷杉绿** `#1F5A42` — 主操作按钮、激活标签指示、松林营位针与选中光环
- **篝火陶土橙** `#C85A32` — 招牌野奢穹顶强调色、篝火装备徽章与暖色高亮胶囊
- **溪畔岩板蓝** `#3D6E7B` — 矢量草甸地图蜿蜒河道与溪畔营位徽标
- **星光古铜金** `#B8862D` — 波特尔暗夜晴空徽章、暮光地平线曲线与通行证核验章

## 字体排版
- **编辑标题、营位名与通行证抬头** — Fraunces（OFL），字重 500/600/700。请自托管字体文件。
- **正文文案、导航标签与筛选胶囊** — Plus Jakarta Sans（OFL），字重 400/500/600。请自托管字体文件。
- **地理坐标、每晚价格、波特尔等级与入园密码** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：390px 移动外壳内遵循 4px 编辑网格：左右 16px 边距、12px 卡片间距、16px 卡片内边距，所有地图坐标针、筛选胶囊、步进器与底部导航触控热区不小于 44px。桌面端（>640px）采用 48px 视口留白，居中排布 420px 左侧指南控制栏与 390px 建筑感移动视口外壳，栏距 56px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的野地博物指南矢量插画，零外部图片请求。核心交互 SVG 草甸地形图刻画等高线、蜿蜒河道、针叶松林、木桥与可点选溪畔/松林/穹顶营位标；各类营位与 6 套装备配双色线稿 SVG 插画；观星页内置 SVG 暮光星穹图，通行证渲染确定性矢量 QR 码。

## 形状与圆角
- 圆角规范：暖乳卡纸卡片 16px、内部编辑插画与装备图块 12px、区域筛选胶囊与通行证徽标 9999px、上滑预订抽屉顶部圆角 24px、桌面端移动展台容器外圆角 34px。（规范档位：`full`）

## 动效语言
- 点击草甸地图营位针时，240ms 平滑绽放柔和同心光环并淡入切换下方营位详情卡。
- 底部 4 项导航激活指示器以 220ms cubic-bezier(0.22, 1, 0.36, 1) 顺滑滑动。
- 切换暗夜观星时段胶囊时，300ms 平滑驱动 SVG 暮光天穹星月标记与云量曲线。
- 上滑行程汇总与确认预订抽屉以 260ms ease-out 伴随柔和暖色遮罩升起。
- 确认预订后在数字入园通行证上播放星光古铜核验章落印动效（遵循 prefers-reduced-motion）。

## 品牌语气
温暖、富有纸感触觉、踏实自然，兼具野地博物指南般的编辑清晰度且无喧闹促销感。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/camping-glamping-campsite-mini-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
