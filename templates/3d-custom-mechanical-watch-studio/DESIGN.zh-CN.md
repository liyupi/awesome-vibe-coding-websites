---
name: "3D 高级机械腕表定制工作室"
name_en: "3D Custom Mechanical Watch Studio"
rounded: "full"
colors:
  velvet_obsidian: "#07080B"
  machined_graphite: "#111318"
  milled_steel_hairline: "#262A34"
  warm_champagne_gold: "#D6B26E"
  burnished_rose_alloy: "#C88A6B"
  ivory_enamel_ink: "#F4F0E8"
  instrument_slate: "#949AA8"
  midnight_sunburst_navy: "#13223B"
  smoked_horology_emerald: "#164236"
typography:
  editorial_maison_headings: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  body_copy_configurator_ui: { family: "Inter", weights: [400, 500, 600] }
  caliber_specs_pricing_reference_codes: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "首屏全出血 3D 定制工作室（min-h-[820px] lg:h-[calc(100vh-64px)]），采用 62% 交互 WebGL 视口配 38% 精密定制控制栏；下方编辑风品牌叙事区块对齐 1280px 最大宽度容器，保持 96px 纵向呼吸节奏，在 390px 移动端平滑切换为清晰纵排布局。"
radius: "克制的工业精密几何：定制按钮、选项卡片与参数表 4px，编辑展示卡片与抽屉面板 8px，仅圆形金属/表盘色板与悬浮机位胶囊采用 999px。"
---

# 3D 高级机械腕表定制工作室 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **天鹅绒黑曜石** `#07080B` — 主暗色 3D 摄影棚背景与高级制表编辑风官网基底
- **精铣石墨灰** `#111318` — 右侧定制控制面板、机芯档案卡片与高定预约抽屉表面
- **精钢细线边框** `#262A34` — 1px 建筑感分割线、色板描边环与规格参数表网格线
- **暖香槟金** `#D6B26E` — 标志性编辑高光色、激活色板边框、摆轮黄铜光泽与主 CTA 按钮色
- **抛光玫瑰合金** `#C88A6B` — 18K 玫瑰金色板与技术蓝图高亮节点的辅助暖金属色
- **象牙珐琅白** `#F4F0E8` — 高对比度衬线展示标题、表盘时标刻度与正文主文字
- **仪表岩灰** `#949AA8` — 辅助编辑叙述、毫米级精密参数与表单微注释
- **午夜放射蓝** `#13223B` — 英雄首屏默认机械表盘漆面，衬托香槟金立体时标的层次反差
- **烟熏制表绿** `#164236` — 可选烟熏渐变表盘配色及高定预约确认徽章色

## 字体排版
- **制表工坊编辑标题** — Cormorant Garamond（OFL），字重 500/600/700。请自托管字体文件。
- **正文与定制器界面** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **机芯参数、报价与型号代码** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：首屏全出血 3D 定制工作室（min-h-[820px] lg:h-[calc(100vh-64px)]），采用 62% 交互 WebGL 视口配 38% 精密定制控制栏；下方编辑风品牌叙事区块对齐 1280px 最大宽度容器，保持 96px 纵向呼吸节奏，在 390px 移动端平滑切换为清晰纵排布局。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 原创程序化 Three.js PBR 3D 机械腕表（精雕 40mm 倒角表耳表壳、可切换表圈网格、弧面蓝宝石表镜、程序化 1024px 放射纹/巴黎钉纹/烟熏绿表盘 CanvasTexture、立体条形时标、动力储存扇区、透底蓝宝石表背内含 3D 自动摆陀、齿轮系、烤蓝螺丝、红宝石轴承及动态表背镌刻环），搭配原创 SVG 机芯爆炸蓝图与微距工艺示意。零外部图片或 3D 模型链接。

## 形状与圆角
- 圆角规范：克制的工业精密几何：定制按钮、选项卡片与参数表 4px，编辑展示卡片与抽屉面板 8px，仅圆形金属/表盘色板与悬浮机位胶囊采用 999px。（规范档位：`full`）

## 动效语言
- 60fps 实时 Three.js 渲染循环，以真实 4Hz（每秒 8 跳）微步扫秒驱动中央秒针，同步驱动精准时分针、6 点位小秒盘、透底表背内往复摆动的金色摆轮，以及带有惯性阻尼的钨钢镂空自动摆陀旋转。
- 每当访客点击机位预设（Dial Front、Crown Profile、Exhibition Back、Macro Escapement）或点击 Preview Engraving 时，执行 650ms cubic-out 平滑机位与焦点插值运镜。
- 切换表壳合金、表盘饰面、表圈结构、表带材质或键入实时表背镌刻文字时，实现零卡顿即时 PBR 材质与几何模型切换。
- 当开启 prefers-reduced-motion 时，关闭空闲自动旋转漂移并利落瞬切机位，同时完整保留鼠标拖拽旋转与实时走针功能。

## 品牌语气
天鹅绒黑曜石奢华质感与精密工业工程美学交融——克制、富有触感、富有编辑杂志韵律且机械细节考究。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-custom-mechanical-watch-studio · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
