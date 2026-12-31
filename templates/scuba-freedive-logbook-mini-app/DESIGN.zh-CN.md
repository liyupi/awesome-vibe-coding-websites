---
name: "水肺与自由潜日志应用"
name_en: "Scuba & Freedive Logbook Mini-App"
rounded: "full"
colors:
  abyssal_trench: "#050C14"
  benthic_slate: "#0A1624"
  pelagic_surface: "#102236"
  surface_mist: "#E8F4FA"
  current_slate: "#8BA9BF"
  bioluminescent_cyan: "#22D3EE"
  thermocline_amber: "#F59E0B"
  kelp_emerald: "#34D399"
  reef_coral: "#FB7185"
typography:
  display_headings_section_titles_dive_site_names_and_brand_wordmark: { family: "Space Grotesk", weights: [500, 600, 700] }
  primary_ui_copy_navigation_labels_field_notes_and_modal_form_labels: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  depth_readings_bar_psi_pressure_sac_l_min_timestamps_coordinates_and_dive_serial_numbers: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "4px 基准网格；移动端 16px 水平内边距，并在固定 64px 底部标签栏上方留出 80px 安全滚空；平板与桌面端采用固定左侧导航轨（768px–1023px 为 76px 紧凑图标轨，1024px 以上为 232px 完整导航轨），工作区内边距 24px–32px，栅格间距 16px–20px，内部内容流畅适配 max-w-[1360px]。"
radius: "精密仪器几何语言：卡片与遥测框 16px、内部指标瓷砖与按钮 12px、分段胶囊与状态标签 9999px、移动端上滑抽屉顶部圆角 20px。"
---

# 水肺与自由潜日志应用 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **深渊海沟** `#050C14` — 全视口主画布背景与深层遥测图表底色
- **海底岩板** `#0A1624` — 自适应左侧导航轨、移动端底部标签栏与顶栏表面色
- **远洋浮层** `#102236` — 卡片、计算器面板、图表容器与底部抽屉表面色，搭配柔和 1px rgba(148,210,235,0.14) 描边
- **海面微雾** `#E8F4FA` — 主标题、高亮读数与高对比正文文字色
- **海流灰蓝** `#8BA9BF` — 次级标签、坐标轴刻度、单位提示与未激活图标色
- **生物荧光青** `#22D3EE` — 核心交互强调色、SVG 深度剖面曲线、滑块十字准星与当前导航指示色
- **温跃层琥珀** `#F59E0B` — 水温遥测曲线、安全停留上限光晕与 SAC 效率仪表弧色
- **海藻翡翠** `#34D399` — 气瓶余压曲线、已核验潜伴印章油墨色与极佳能见度徽章色
- **礁岩珊瑚红** `#FB7185` — 50 bar 备用气量警戒线、过快上升速率标记、高氧 MOD 警示区及稀有远洋生物等级色

## 字体排版
- **展示标题、区块名、潜点名称与品牌字标** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **正文界面文案、导航标签、田野笔记与弹窗表单标签** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **深度读数、bar/psi 气压、SAC L/min、计时刻度、坐标与潜次序号** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：4px 基准网格；移动端 16px 水平内边距，并在固定 64px 底部标签栏上方留出 80px 安全滚空；平板与桌面端采用固定左侧导航轨（768px–1023px 为 76px 紧凑图标轨，1024px 以上为 232px 完整导航轨），工作区内边距 24px–32px，栅格间距 16px–20px，内部内容流畅适配 max-w-[1360px]。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 由代码内联绘制的高精度程序化 SVG 图形与数据可视化——无外部照片、无外链图床、无 Emoji 替代。包含多轴深度/水温/气压遥测图、交互式等深线礁区海图、12 枚多层几何矢量海洋生物徽章、圆形油墨风潜伴核验印章 SVG、SAC/配重/高氧仪表盘与几何海浪品牌徽标。

## 形状与圆角
- 圆角规范：精密仪器几何语言：卡片与遥测框 16px、内部指标瓷砖与按钮 12px、分段胶囊与状态标签 9999px、移动端上滑抽屉顶部圆角 20px。（规范档位：`full`）

## 动效语言
- SVG 潜水剖面图支持 60fps 指针/触摸顺滑拖动，准星即时吸附并配合柔和弹性缓动（cubic-bezier(0.22, 1, 0.36, 1)）驱动曲线发光与悬浮读数提示。
- 内置潜水回放模式，沿时间轴平稳推进遥测指针并以等宽数字（tabular-nums）实时刷新深度、水温与气压读数，杜绝排版抖动。
- SVG 潜水图顶部水层呈现柔和焦散微光，等深线海图呈现缓慢流动的虚线洋流箭头，开启 prefers-reduced-motion 时自动暂停。
- 底部标签图标、筛选胶囊与生物徽章具备清晰按压微缩反馈（active:scale-[0.97]），加盖潜伴核验印章时播放干脆的旋转落印回弹动效。
- 移动端「记录新潜次」抽屉与海洋生物详情面板采用上滑弹簧过渡，桌面端优雅转为居中弹窗或侧边抽屉。

## 品牌语气
精密航海仪表质感与静谧深海氛围交融——利落的等宽遥测数字、克制细腻的海洋田野笔记、温润触感反馈、杜绝夸张营销话术，且全站不出现公历年份或具体日历日期。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/scuba-freedive-logbook-mini-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
