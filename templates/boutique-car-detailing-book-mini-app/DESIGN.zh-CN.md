---
name: "精品汽车精洗与镀晶预约小程序"
name_en: "Boutique Car Detailing Booking Mini-App"
rounded: "full"
colors:
  obsidian_bay: "#090A0C"
  graphite_slate: "#121418"
  machined_carbon: "#1A1D23"
  brushed_titanium: "#2B303A"
  alabaster_mist: "#F3F2EE"
  pewter_ash: "#9A9FA8"
  champagne_bronze: "#C8A26B"
  liquid_quartz: "#5EC6E8"
  emerald_signal: "#34B882"
typography:
  architectural_display_studio_headings: { family: "Space Grotesk", weights: [500, 600, 700] }
  interface_controls_technical_copy: { family: "Inter", weights: [400, 500, 600] }
  bay_telemetry_micron_depths_prices_pass_codes: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "干练的 4px 建筑网格：移动端外边距 16px、平板端 24px、桌面工作区 32px；移动端所有底栏标签、车型胶囊、服务开关与时段按钮保持 >= 44px 最小触控高度；底部固定栏预留 safe-area-inset 安全区。"
radius: "精密加工几何圆角：车型展台与电子护照主卡片 18px，模块化服务卡片与工位时间轴行 12px，技术输入框与时段按钮 8px，状态信标与筛选胶囊 999px。"
---

# 精品汽车精洗与镀晶预约小程序 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **黑曜工位黑** `#090A0C` — 应用暗黑主画布底色，叠加极细微的建筑坐标刻度纹理
- **石墨板岩灰** `#121418` — 服务卡片、桌面端左侧导航栏、移动端底栏与遥测模块的抬升表面色
- **精加工碳灰** `#1A1D23` — 交互按钮胶囊、车型展台地台、输入框与激活行背景色
- **拉丝钛金线** `#2B303A` — 1px 建筑级细描边、卡片轮廓线与光学刻度线
- **雪花石膏白** `#F3F2EE` — 高对比度主标题、激活读数与矢量车身线稿色
- **锡灰哑银** `#9A9FA8` — 次级技术参数、工时说明与未激活导航标签（符合 WCAG AA 对比度）
- **香槟古铜金** `#C8A26B` — 主操作按钮、激活车型标签、镀晶质保印章与推荐套餐高亮色
- **液态石英蓝** `#5EC6E8` — SVG 车身轮廓上的激活镀晶防护区、疏水高光反射与红外固化脉冲色
- **翡翠状态绿** `#34B882` — 实时工位运行信标、漆膜检测达标勾号与有效二维码交车凭证状态色

## 字体排版
- **建筑感展示与工坊标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **界面控件与技术说明正文** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **工位遥测、微米漆膜、价格与凭证等宽数字** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：干练的 4px 建筑网格：移动端外边距 16px、平板端 24px、桌面工作区 32px；移动端所有底栏标签、车型胶囊、服务开关与时段按钮保持 >= 44px 最小触控高度；底部固定栏预留 safe-area-inset 安全区。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的精密建筑矢量视觉（零外部图库照片、零真实汽车品牌、零专利外观轮廓）：4 款原创几何车型轮廓（Coupe、Sedan、SUV、Performance）支持侧面展厅与俯视防护分区双视角，搭配液态石英蓝（#5EC6E8）与香槟古铜金（#C8A26B）防护层叠加、光学灯带光泽对比器、俯视车身面板漆膜微米热力图，以及确定性程序化 SVG 二维码凭证。

## 形状与圆角
- 圆角规范：精密加工几何圆角：车型展台与电子护照主卡片 18px，模块化服务卡片与工位时间轴行 12px，技术输入框与时段按钮 8px，状态信标与筛选胶囊 999px。（规范档位：`full`）

## 动效语言
- 在 Coupe、Sedan、SUV、Performance 四款矢量车身轮廓之间切换及切换防护区填充时，执行利落的精密过渡（200ms cubic-bezier(0.2, 0.8, 0.2, 1)）。
- 主视觉车型展台内呈现斜向巡游的细微灯带镜面高光扫过车身轮廓；开启 prefers-reduced-motion 时切换为清晰的静态高光。
- 漆面矫正光泽对比滑块支持流畅拖拽，实时对比未处理太阳纹雾面与 98 GU 镜面镀晶折射质感。
- [BAY_LABEL] 实时信标呈现克制的翡翠绿呼吸脉动，红外固化进度条平滑推进。
- 可选的 Web Audio 机械微动轻响与预约成功轻柔提示音，严格受用户手势门控，并由顶栏纯图标静音按钮统一控制。

## 品牌语气
建筑感与精密工程驱动的暗黑极简奢华——冷静的光学质感、瑞士腕表般的克制细节与专业技术自信，彻底摒弃嘈杂的洗车促销风。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/boutique-car-detailing-book-mini-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
