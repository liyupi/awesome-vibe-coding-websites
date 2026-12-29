---
name: "3D 屋顶露台花园规划器"
name_en: "3D Rooftop Terrace Garden Planner"
rounded: "full"
colors:
  sunlit_travertine: "#F6EFE4"
  warm_limestone: "#EAE0CF"
  deep_olive_ink: "#1C261E"
  botanical_sage: "#3F6249"
  terracotta_clay: "#C45735"
  amber_hearth: "#D98E32"
  muted_cedar: "#665B4E"
typography:
  editorial_display_section_headings: { family: "Fraunces", weights: [500, 600, 700] }
  ui_controls_body_copy_navigation: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  bom_pricing_dimensions_solar_telemetry: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "以 8px 为基准网格构建舒展建筑节奏：内容容器最大宽度 1360px，移动端水平内边距 24px、桌面端 48px；首屏下方各区块垂直间距 88px；3D 悬浮工作室面板内部采用 12px-16px 紧凑留白，确保 WebGL 场景占据桌面端首屏至少 70% 的视觉面积。"
radius: "柔和倒角建筑圆角：主悬浮 HUD 面板与案例研究卡片 16px，材质色卡与模块停靠格 12px，光照预设、视角切换与主 CTA 采用 9999px 全圆胶囊。"
---

# 3D 屋顶露台花园规划器 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖阳洞石白** `#F6EFE4` — 主建筑暖调背景画布与浅色内容区块底色
- **温润石灰岩** `#EAE0CF` — 悬浮触感卡片表面、材质库面板与细腻 HUD 边框
- **深橄榄墨绿** `#1C261E` — 主展示标题、高对比工程解析区块底色与建筑线稿
- **植物鼠尾草绿** `#3F6249` — 当前选中的 3D 模块胶囊、实时结构安全徽章与绿植强调色
- **陶土红棕** `#C45735` — 主行动 CTA 按钮、实时摆放定位光环与红陶视觉焦点
- **琥珀壁炉金** `#D98E32` — 黄金时刻日照指示、暮光串灯暖光徽章与温润金属饰边
- **浅雪松褐** `#665B4E` — 辅助正文、指标注脚与建筑尺寸标注（满足 WCAG AA 对比度）

## 字体排版
- **展示标题与区块主标** — Fraunces（OFL），字重 500/600/700。请自托管字体文件。
- **界面控件、正文与导航** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **BOM 报价、尺寸与日照遥测** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：以 8px 为基准网格构建舒展建筑节奏：内容容器最大宽度 1360px，移动端水平内边距 24px、桌面端 48px；首屏下方各区块垂直间距 88px；3D 悬浮工作室面板内部采用 12px-16px 紧凑留白，确保 WebGL 场景占据桌面端首屏至少 70% 的视觉面积。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化代码绘制视觉：Three.js WebGL2 屋顶建筑搭配自定义 CanvasTexture PBR 木纹（北美红雪松、烟熏胡桃木、银化柚木）、亚光洞石铺砖凹凸/粗糙度贴图、釉面泳池马赛克格纹、程序化天空穹顶着色器、动态 GLSL 焦散水面，以及精炼内联 SVG 建筑剖面图与品牌徽标。零外部照片与零 CDN 链接。

## 形状与圆角
- 圆角规范：柔和倒角建筑圆角：主悬浮 HUD 面板与案例研究卡片 16px，材质色卡与模块停靠格 12px，光照预设、视角切换与主 CTA 采用 9999px 全圆胶囊。（规范档位：`full`）

## 动效语言
- OrbitControls 连续阻尼相机插值（600ms cubic-out 缓动视角飞行，在等轴测全景、凉亭人视、池畔转角与俯视蓝图间平滑过渡）。
- 戏水泡池内部采用实时程序化 GLSL 水波与焦散微光着色器，搭配程序化橄榄树冠簇 0.4 Hz 轻柔微风摆动。
- 切换清晨日照、黄金时刻与暮光暖夜三种光照模式时执行 450ms 平滑插值——同步更新定向太阳方位角、投射阴影长度、程序化天空渐变着色器、水下池灯、火盆余烬辉光与悬垂串灯亮度。
- 模块摆放按钮具备触感弹簧按压反馈（140ms 内 scale 0.97 -> 1.0），配合可选的 Web Audio API 合成雪松木轻敲音效（仅在用户首次点击后初始化，顶部导航栏提供清晰静音/开启开关）。
- 全面遵守 prefers-reduced-motion：禁用橄榄叶微风摆动、水面波光漂移与镜头滑行过渡，同时完整保留交互式模块摆放、光照切换与即时视角跳转。

## 品牌语气
温润人文建筑工作室气质——兼具触感、阳光感、工艺底蕴与结构清晰度，言简意赅且沉稳克制，杜绝浮夸营销腔。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-rooftop-terrace-garden-planner · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
