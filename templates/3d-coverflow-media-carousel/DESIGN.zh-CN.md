---
name: "3D 封面流媒体轮播组件"
name_en: "3D CoverFlow Media Carousel"
rounded: "full"
colors:
  obsidian_studio_backdrop: "#090A0D"
  elevated_glass_surface: "#12151C"
  specular_hairline_border: "#262B36"
  primary_ink: "#F4F6FA"
  secondary_slate_ink: "#8E96A8"
  chromatic_sky_accent: "#38BDF8"
  emerald_center_sleeve_accent: "#10B981"
  vermilion_highlight_accent: "#F97316"
typography:
  display_edition_titles: { family: "Space Grotesk", weights: [500, 600, 700] }
  ui_controls_artist_metadata: { family: "Inter", weights: [400, 500, 600] }
  catalog_codes_runtime_tsx_code: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "全视口零外框弹性居中（min-h-screen w-full overflow-x-hidden），为 3D 舞台留出充裕呼吸空间。在 1440x900 桌面端，每张方形封套为 280px × 280px，置于宽度 100%、max-w-[1120px] 且垂直高度 390px（含镜面倒影区）的透视容器内。在 390x844 移动端，封套等比收敛至 204px × 204px 并收紧横向扇形间距，使两侧相邻封套对称露边且零水平滚动溢出。"
radius: "每张 3D 封套及其镜面倒影采用 14px 精密微圆角；刻度控制条与右下角 Controls/Code 浮动胶囊采用 9999px 全圆胶囊；可折叠 Controls 弹层与 Code 抽屉采用 16px 圆角。"
---

# 3D 封面流媒体轮播组件 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **曜石黑展台背景** `#090A0D` — 纯净统一的全视口工作室舞台底色
- **浮层磨砂玻璃面** `#12151C` — 紧凑刻度控制条、Controls 弹层与 Code 代码抽屉面板底色
- **高光细线描边** `#262B36` — 玻璃胶囊、抽屉与封套边缘的 1px 精密描边
- **主体亮白墨色** `#F4F6FA` — 当前聚焦专辑标题、主按钮图标与代码标题文字
- **次级板岩灰墨** `#8E96A8` — 创作者姓名、目录编号、时长标签与控制项说明文字
- **冰川青天高亮** `#38BDF8` — 默认 [ACCENT_COLOR]，用于当前刻度胶囊、聚焦环与滑块填充
- **翡翠中心封套强调** `#10B981` — 默认居中封套（CAT-04）的环境光晕与几何焦点辉光
- **朱红暖色点缀** `#F97316` — 平衡冷调青色与翡翠绿的暖色几何封套能量

## 字体排版
- **展示与作品标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **界面控件与创作者元数据** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **目录编号、时长与 TSX 代码** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：全视口零外框弹性居中（min-h-screen w-full overflow-x-hidden），为 3D 舞台留出充裕呼吸空间。在 1440x900 桌面端，每张方形封套为 280px × 280px，置于宽度 100%、max-w-[1120px] 且垂直高度 390px（含镜面倒影区）的透视容器内。在 390x844 移动端，封套等比收敛至 204px × 204px 并收紧横向扇形间距，使两侧相邻封套对称露边且零水平滚动溢出。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：零外部图片与图库照片。通过代码绘制 7 张 280x280 展馆级内联 SVG 典藏封套（每张拥有独立的瑞士网格几何构图、多层 SVG 渐变、精密对位标记、同心弧或阶梯方碑图形、基于 SVG feTurbulence 或网点阵列的微纹理以及利落排版），并配以同步的 CSS 遮罩倒置镜面倒影。

## 形状与圆角
- 圆角规范：每张 3D 封套及其镜面倒影采用 14px 精密微圆角；刻度控制条与右下角 Controls/Code 浮动胶囊采用 9999px 全圆胶囊；可折叠 Controls 弹层与 Code 抽屉采用 16px 圆角。（规范档位：`full`）

## 动效语言
- 临界阻尼弹簧循环（默认刚度 stiffness 220、阻尼 damping 26）实时插值连续浮点轮播位置，使指针拖拽、滚轮拨动与点击切卡均以 60fps 顺滑落位。
- 基于每张卡片相对偏移 d = index - pos 计算连续 3D 透视曲线：rotateY(-sign(d) * min(|d|, 1) * tiltAngle)、非线性 translateX 扇形排布、translateZ 纵深退让（-min(|d|, 3) * depthStep），以及细腻的缩放与透明度衰减。
- 根据卡片偏转角度动态计算定向高光边与暗角阴影，使封套在划过舞台中央时自然承接虚拟顶光照明。
- 420ms 平滑交叉淡变的背景环境径向光晕，始终与当前激活封套的主色同步。
- 响应 prefers-reduced-motion：将弹簧速度过冲切换为干脆的 180ms ease-out 过渡并停用持续闪烁效果。

## 品牌语气
精密暗黑工作室工艺——克制、富有触感、沉浸通透且锐利干练。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-coverflow-media-carousel · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
