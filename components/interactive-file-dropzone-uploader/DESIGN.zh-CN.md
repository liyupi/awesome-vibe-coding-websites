---
name: "磁吸拖拽文件上传器组件"
name_en: "Interactive File Dropzone Uploader"
rounded: "full"
colors:
  architectural_blueprint_mist: "#EBF0FC"
  deep_royal_cobalt: "#1D4ED8"
  signal_tangerine: "#FF4F2B"
  telemetry_emerald: "#059669"
  midnight_slate_ink: "#0E1629"
  ceramic_pure_surface: "#FFFFFF"
  obsidian_dark_stage: "#0A0F1D"
  refractive_glass_aura: "#1E1B4B"
typography:
  display_headings_dropzone_prompt_telemetry_numbers: { family: "Outfit", weights: [500, 600, 700, 800] }
  ui_controls_file_names_status_copy: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  byte_throughput_chunk_counters_code_drawer: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "均衡的一屏式工作室结构：56px 极简顶栏、居中大比例上传舞台（max-w-[680px] 上传组件嵌入 max-w-[1120px] 建筑感舞台垫）、16px 卡片内呼吸边距与下方 12px 精炼控制条；确保 1440x900 桌面端首屏完整呈现磁吸拖拽区与实时分片队列，390x844 移动端自然收拢且零横向溢出。"
radius: "触感精密圆角层级：24px 工作室舞台垫、22px 上传器外壳、16px 磁吸虚线内腔、14px 文件队列行、10px 控制按钮与 9999px 状态胶囊。"
---

# 磁吸拖拽文件上传器组件 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **建筑蓝图雾灰** `#EBF0FC` — 默认明亮通透的浅色工作室画布，辅以精密网格线与清爽冷调通透感
- **深皇家钴蓝** `#1D4ED8` — 首屏核心结构强色，用于主进度条、激活态蓝图点缀与居中矢量文件卡
- **信号炽橘** `#FF4F2B` — 主强调色（[PRIMARY_ACCENT]），驱动磁吸拖拽光晕、激活态开关指示与媒体文件徽章
- **遥测翡翠绿** `#059669` — 上传完成对勾、校验通过芯片与 3D 网格文件卡徽章
- **午夜板岩墨** `#0E1629` — 浅色陶瓷卡片表面上的高对比度主文字色
- **素瓷纯白面** `#FFFFFF` — 默认 Ceramic 上传器卡片表面，搭配多层物理投影与锐利 #CBD5E8 细边框
- **曜石深色舞台** `#0A0F1D` — 深色画布背景模式，搭配 #131B2E 悬浮卡片与明亮 #F1F5FF 文字
- **折射玻璃极光** `#1E1B4B` — 毛玻璃画布背景的深靛蓝-钴蓝-炽珊瑚网格渐变，凸显半透明磨砂上传腔体

## 字体排版
- **展示标题、拖拽提示语与遥测数字** — Outfit（OFL），字重 500/600/700/800。请自托管字体文件。
- **界面控件、文件名与状态说明** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **传输速率、分片计数与代码抽屉** — IBM Plex Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：均衡的一屏式工作室结构：56px 极简顶栏、居中大比例上传舞台（max-w-[680px] 上传组件嵌入 max-w-[1120px] 建筑感舞台垫）、16px 卡片内呼吸边距与下方 12px 精炼控制条；确保 1440x900 桌面端首屏完整呈现磁吸拖拽区与实时分片队列，390x844 移动端自然收拢且零横向溢出。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 代码绘制 SVG 与 CSS 工艺：拖拽腔内三张带微缩线框预览的多层矢量文件卡、建筑感点阵与十字定位画布、动态分片进度表与清晰的文件类型徽章；用户选取的真实本地图片会在队列行内动态渲染前端 Object URL 缩略图。

## 形状与圆角
- 圆角规范：触感精密圆角层级：24px 工作室舞台垫、22px 上传器外壳、16px 磁吸虚线内腔、14px 文件队列行、10px 控制按钮与 9999px 状态胶囊。（规范档位：`full`）

## 动效语言
- 悬停悬浮文件卡扇形展开：三张精雕内联 SVG 文件卡（钴蓝 .FIG、炽橘 .MP4、翡翠 .GLB）静止时紧凑叠放，悬停时以弹簧缓动（stiffness 340、damping 24）向两侧扇形浮起（左卡 -14deg translate(-34px, -10px)、中卡 translateY(-20px) scale(1.06)、右卡 +14deg translate(34px, -10px)）。
- 磁吸拖拽共振：指针坐标实时驱动轻微 3D 卡片倾角（±5deg）与光标下径向聚光；进入拖拽激活态（真实系统拖拽或点击「模拟拖拽悬停」开关）时虚线边框向内聚拢，亮起钴蓝至炽橘流动描边脉冲并带动文件卡弹性抬升。
- 分片进度遥测：分段进度条随每个 256 KB 分片完成平滑推进并扫过柔和镜面高光，完成后流畅过渡为路径绘制对勾，遇到超限校验或网络中断时触发克制的水平弹性微抖动。
- 当开启 prefers-reduced-motion 时，所有倾角、扇形展开、脉冲与抽屉过渡均优雅降级为利落的即时状态或纯透明度切换。

## 品牌语气
工业精密、通透明快、触感扎实且高度聚焦——宛如一座只为检验单个旗舰级交互输入原语而建的实体精工台。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/interactive-file-dropzone-uploader · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
