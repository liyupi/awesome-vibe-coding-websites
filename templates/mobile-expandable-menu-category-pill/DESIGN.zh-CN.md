---
name: "移动端可展开菜单分类胶囊条"
name_en: "Mobile Expandable Menu Category Pill"
rounded: "full"
colors:
  warm_alabaster: "#F7F3EC"
  linen_surface: "#FFFDF9"
  oat_recess: "#EFE8DC"
  hairline_sand: "#E3D9C8"
  roasted_espresso: "#231B15"
  terracotta_kiln: "#C4552D"
  sage_leaf: "#3F6E58"
  warm_umber: "#6F6256"
typography:
  category_pills_filter_chips_menu_titles_drawer_ui: { family: "Plus Jakarta Sans Variable", weights: [500, 600, 700] }
  compact_bakehouse_catalog_editorial_micro_title: { family: "Newsreader Variable", weights: [500, 600] }
  live_tabular_item_counters_prices_code_snippets: { family: "JetBrains Mono Variable", weights: [400, 500, 600] }
spacing: "全视口居中零装饰陈列舞台（min-h-[100dvh] w-full flex items-center justify-center px-4 py-6 于 390px 移动端，p-8 于 1440px 桌面端），严格 0px 水平溢出。独立组件外壳限宽 max-w-[404px] w-full，内部左右留白 16px，分类胶囊与右侧固定箭头按钮均保证至少 44px 触控热区，展开后的双列全分类网格卡片间距为舒展的 10px–12px。"
radius: "外层组件机身 28px（rounded-[28px]），横向分类胶囊全胶囊圆角（9999px），右侧固定箭头按钮 14px（rounded-[14px]），展开分类选择卡片 18px（rounded-[18px]），紧凑菜单预览行 16px（rounded-[16px]），角落 Controls/Code 胶囊全胶囊圆角（9999px）。"
---

# 移动端可展开菜单分类胶囊条 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖雪花石膏** `#F7F3EC` — 纯净零装饰陈列舞台背景，提供沉静温润的纸感触觉氛围
- **亚麻白面** `#FFFDF9` — 悬浮吸顶分类栏机身与通透磨砂浮层玻璃基底
- **燕麦浅槽** `#EFE8DC` — 柔和内凹胶囊轨道、展开箭头按钮槽位与未激活计数徽章底色
- **细沙描边** `#E3D9C8` — 1px 触感分隔线、卡片边框与玻璃边缘折射轮廓
- **深焙意式棕** `#231B15` — 主文字墨色、激活实心分类胶囊背景与高对比度标题色
- **窑烧陶土红** `#C4552D` — 温暖人文强调色，用于滑动下划线模式、活跃状态圆点与精选筛选徽章
- **鼠尾草青绿** `#3F6E58` — 细腻的现货可售圆点与植物系辅助强调色
- **暖棕褐灰** `#6F6256` — 分类次级副标、商品计数与弱化辅助说明文字

## 字体排版
- **分类胶囊、筛选芯片、菜单标题与抽屉界面** — Plus Jakarta Sans Variable（OFL），字重 500/600/700。请自托管字体文件。
- **紧凑烘焙坊/目录编辑风微标题** — Newsreader Variable（OFL），字重 500/600。请自托管字体文件。
- **实时等宽商品计数、价格与代码片段** — JetBrains Mono Variable（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全视口居中零装饰陈列舞台（min-h-[100dvh] w-full flex items-center justify-center px-4 py-6 于 390px 移动端，p-8 于 1440px 桌面端），严格 0px 水平溢出。独立组件外壳限宽 max-w-[404px] w-full，内部左右留白 16px，分类胶囊与右侧固定箭头按钮均保证至少 44px 触控热区，展开后的双列全分类网格卡片间距为舒展的 10px–12px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的暖纸触感 UI 表面、细沙描边、覆盖在真实紧凑菜单预览行之上的半透明暖色磨砂玻璃（backdrop-blur-xl）、精致 Lucide React 品类图标，以及 #F7F3EC 暖雪花石膏舞台上微妙的暖光径向层次。零位图与零外部链接。

## 形状与圆角
- 圆角规范：外层组件机身 28px（rounded-[28px]），横向分类胶囊全胶囊圆角（9999px），右侧固定箭头按钮 14px（rounded-[14px]），展开分类选择卡片 18px（rounded-[18px]），紧凑菜单预览行 16px（rounded-[16px]），角落 Controls/Code 胶囊全胶囊圆角（9999px）。（规范档位：`full`）

## 动效语言
- 由共享布局 Motion 弹簧（stiffness 480、damping 34、mass 0.72）驱动，在 7 个横向分类胶囊之间顺滑滑移实心胶囊（#231B15）或滑动下划线（#C4552D）激活指示器，同时将被点击的胶囊自动平滑滚动至轨道水平居中位置
- 点击右侧固定箭头切换按钮时，箭头平滑旋转 180deg（240ms 弹簧），并以透明渐变、轻微纵向位移（-8px 至 0px）与顺滑高度展开/收起磨砂玻璃全分类浮层网格，各分类卡片按 24ms 错落入场
- 切换库存快捷筛选芯片（全部 / 现货 / [FILTER_HIGHLIGHT]）时，顶部胶囊条与浮层网格中每个分类卡片的实时等宽数字计数均以利落的 160ms 纵向滚数跳变同步刷新
- 在展开浮层中点选任意分类时，触发轻柔陶土色圆环确认高亮与可选的 Web Audio 纸质微触点击音，同步更新顶部横向胶囊指示器，并优雅收起浮层以展示所选分类的紧凑商品预览列表
- 所有弹簧过渡、错落延迟与背景展开严格遵循 prefers-reduced-motion，在减弱动效偏好下退化为干脆的 100ms 交叉淡入淡出且无位移或缩放过冲

## 品牌语气
温暖人文、触感纸韵、极简编排、干脆利落且响应丝滑。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/mobile-expandable-menu-category-pill · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
