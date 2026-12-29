---
name: "移动端触感多维筛选底部抽屉"
name_en: "Mobile Haptic Filter Bottom Drawer"
rounded: "full"
colors:
  daylight_studio_canvas: "#F5F6F8"
  frosted_white_sheet: "#FFFFFF"
  muted_pill_well: "#F1F4F8"
  hairline_cloud_border: "#E2E8F0"
  brand_emerald_active: "#10B981"
  deep_emerald_hover: "#059669"
  soft_mint_tint: "#ECFDF5"
  obsidian_slate_ink: "#0F172A"
  cool_slate_secondary: "#64748B"
typography:
  drawer_heading_filter_chips_sort_tabs_primary_cta: { family: "Plus Jakarta Sans Variable", weights: [500, 600, 700] }
  price_range_figures_active_counters_code_viewer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "视口铺满 100svh 纯净 #F5F6F8 画布，居中 Flex 排布配 12px 水平安全留白（px-3），确保 max-w-[404px] 磨砂抽屉在 390px 移动端 0px 溢出。内部水平内边距 20px、顶部抓手条 40px×4px，价格直方图、类目/评分/配送芯片、排序分段栏与 72px 拇指操作栏间保持 16px 垂直节奏。"
radius: "移动端底部抽屉 28px（rounded-[28px]），抓手条 9999px，双滑块手柄 9999px（24px 直径配 3px 白环），直方图柱顶 3px，筛选芯片 9999px，排序分段轨道 14px 配 10px 滑动块，主按钮 16px，右下角控制胶囊 9999px，折叠抽屉 20px。"
---

# 移动端触感多维筛选底部抽屉 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **日光工作室画布** `#F5F6F8` — 覆盖全视口的纯净统一零外围装饰柔和中性背景
- **磨砂白浮层** `#FFFFFF` — 利落抬升的移动端筛选抽屉主体（rgba(255,255,255,0.94) + 20px 背景模糊）配柔和悬浮阴影
- **柔和胶囊凹槽** `#F1F4F8` — 未选中筛选芯片底面、分段排序底槽与双滑块内嵌滑轨
- **云雾发丝边框** `#E2E8F0` — 精致 1px 抽屉外边线、区间外直方图柱体、芯片描边与分隔细线
- **品牌翡翠激活色** `#10B981` — 主鲜明强调色（[ACCENT_HEX]），用于区间内直方图柱、滑杆区间轨道、激活芯片与主 CTA
- **深翡翠悬停色** `#059669` — 主按钮悬停/按压深邃态与激活芯片边框强调
- **轻盈薄荷底晕** `#ECFDF5` — 分组计数微标背景与激活芯片柔和半透明翡翠底色
- **曜石板岩主墨** `#0F172A` — 高对比度抽屉标题、当前排序文案、等宽最低/最高价数字与类目文字
- **冷板岩辅助字** `#64748B` — 分组眉标、未选中排序项、品类副标与清空全部次级操作

## 字体排版
- **抽屉标题、筛选芯片、排序分段与主按钮** — Plus Jakarta Sans Variable（OFL），字重 500/600/700。请自托管字体文件。
- **价格区间数字、活跃计数与代码抽屉** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：视口铺满 100svh 纯净 #F5F6F8 画布，居中 Flex 排布配 12px 水平安全留白（px-3），确保 max-w-[404px] 磨砂抽屉在 390px 移动端 0px 溢出。内部水平内边距 20px、顶部抓手条 40px×4px，价格直方图、类目/评分/配送芯片、排序分段栏与 72px 拇指操作栏间保持 16px 垂直节奏。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 原创纯代码精绘磨砂日光界面、发丝板岩描边、动态 24 柱 SVG/CSS 价格分布直方图、双滑块区间轨道与 Lucide 图标。零照片、零远程素材、零仿真手机外框。

## 形状与圆角
- 圆角规范：移动端底部抽屉 28px（rounded-[28px]），抓手条 9999px，双滑块手柄 9999px（24px 直径配 3px 白环），直方图柱顶 3px，筛选芯片 9999px，排序分段轨道 14px 配 10px 滑动块，主按钮 16px，右下角控制胶囊 9999px，折叠抽屉 20px。（规范档位：`full`）

## 动效语言
- 弹性抓手条橡皮筋反馈：纵向拖拽顶部抓手条时抽屉阻尼弹性位移（±16px），松手以 320ms cubic-bezier(0.34, 1.56, 0.64, 1) 回弹归位。
- 双滑块价格滑杆与实时直方图：拖动滑块按磁吸步长步进，跨过柱体在 #E2E8F0 与 #10B981 间瞬时切换并带 140ms scaleY 微弹，手柄放大至 1.14x 并显现翡翠光晕。
- 触感芯片选中弹簧：点击类目、评分或配送芯片时 pointerdown 压缩（scale 0.95），180ms 弹入鲜明翡翠填充并滑入白色对勾。
- 分段排序指示器平滑滑动：切换排序时白色抬升指示块以 240ms cubic-bezier(0.22, 1, 0.36, 1) translateX 平滑滑动。
- 实时结果数滚动与确认形变：匹配数以 180ms 垂直微滚刷新，点击主 CTA 播放 1.5s 翡翠对勾确认脉冲后无缝复原。
- 开启 prefers-reduced-motion: reduce 时，弹簧过冲、抓手橡皮筋拉伸与数字微滚均退化为清晰的即时状态切换。

## 品牌语气
克制日光精度、触感中性表面、鲜明翡翠聚焦层次与轻松顺手的拇指区人体工学。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/mobile-haptic-filter-bottom-drawer · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
