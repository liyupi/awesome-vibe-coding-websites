---
name: "移动端手势图案锁面板"
name_en: "Mobile Gesture Lock Pattern Pad"
rounded: "full"
colors:
  pitch_obsidian_canvas: "#07090E"
  anodized_chassis_slate: "#0E131D"
  recessed_matrix_well: "#090C13"
  micro_etch_border_steel: "#1E283B"
  titanium_chalk_ink: "#F1F5F9"
  telemetry_slate_muted: "#7E8CA6"
  electric_cyan_beam: "#22D3EE"
  verified_emerald_pulse: "#10B981"
  alert_crimson_flash: "#F43F5E"
typography:
  pad_title_mode_switcher_pills_unlock_status_headline_and_controls_code_drawer_headers: { family: "Space Grotesk", weights: [500, 600, 700] }
  security_status_telemetry_live_node_sequence_counter_pattern_strength_badge_and_copyable_tsx_css_code_viewer: { family: "JetBrains Mono", weights: [400, 500, 600, 700] }
spacing: "视觉居中的零杂讯曜石黑工作室舞台（min-h-[100dvh] w-full flex items-center justify-center p-4 py-8 overflow-x-hidden），无任何外部导航栏、营销大标题、侧边栏或可见页脚。独立手势锁面板宽 w-[min(392px,calc(100vw-32px))]，内部留白 20px，居中放置 288x288（窄屏缩至 264x264）3x3 精密节点舱室，节点中心距 96px、触控热区 >=56px，纵向间距 14px，在 390x844 与 1440x900 视口严格 0px 横向溢出。"
radius: "30px 机加工硬件机身（rounded-[30px]）、22px 凹陷 3x3 节点舱室（rounded-[22px]）、正圆（9999px）磁吸节点座圈与扩散波纹、全圆角胶囊（9999px）模式切换器与右下角 Controls/Code 触发器，以及 18px 向上弹出浮层。"
---

# 移动端手势图案锁面板 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **深邃曜石画布** `#07090E` — 纯净统一的零杂讯全视口暗黑极简工作室舞台背景
- **阳极氧化机壳岩灰** `#0E131D` — 精密机加工手势锁独立机身，顶部带 1px 高光微倒角
- **凹陷矩阵井深黑** `#090C13` — 深嵌式 3x3 节点舱室，承载精密刻度十字线与磁吸座圈
- **微蚀刻边框钢灰** `#1E283B` — 1px 建筑级机壳描边、凹陷节点外环与细线校准网格
- **钛白粉墨** `#F1F5F9` — 面板主标题、激活状态提示文字与高对比节点核心
- **遥测岩灰次色** `#7E8CA6` — 辅助说明、剩余尝试次数遥测、模式标签与节点坐标微标
- **电青激光光束** `#22D3EE` — 标志性活动手势 SVG 连线光束、磁吸节点波纹及初始微光引导路径
- **验证翡翠脉冲** `#10B981` — 图案验证通过后的光束变色、扩散式解锁冲击波与已验证状态徽章
- **警示绯红闪烁** `#F43F5E` — 无效路径错误光束闪烁、弹簧抖动边框高亮与不匹配状态指示

## 字体排版
- **面板标题、模式切换胶囊、解锁状态标题与 Controls/Code 抽屉标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **安全状态遥测、实时节点序列计数、图案强度徽章与可复制 TSX/CSS 代码视图** — JetBrains Mono（OFL），字重 400/500/600/700。请自托管字体文件。

## 间距与布局
- 间距系统：视觉居中的零杂讯曜石黑工作室舞台（min-h-[100dvh] w-full flex items-center justify-center p-4 py-8 overflow-x-hidden），无任何外部导航栏、营销大标题、侧边栏或可见页脚。独立手势锁面板宽 w-[min(392px,calc(100vw-32px))]，内部留白 20px，居中放置 288x288（窄屏缩至 264x264）3x3 精密节点舱室，节点中心距 96px、触控热区 >=56px，纵向间距 14px，在 390x844 与 1440x900 视口严格 0px 横向溢出。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制触感矢量与 SVG 精密仪器图形，零外部图片请求。包含 [BRAND] 定制几何六边形锁徽标 SVG、径向金属渐变 3x3 机加工座圈、附带方向微箭头的多层发光 SVG 光束、舱室四角校准刻度以及锐利 Lucide 1.75px 描边图标。

## 形状与圆角
- 圆角规范：30px 机加工硬件机身（rounded-[30px]）、22px 凹陷 3x3 节点舱室（rounded-[22px]）、正圆（9999px）磁吸节点座圈与扩散波纹、全圆角胶囊（9999px）模式切换器与右下角 Controls/Code 触发器，以及 18px 向上弹出浮层。（规范档位：`full`）

## 动效语言
- 跨节点拖拽渲染双层发光 SVG 光束（外层柔和宽光晕 + 内层锐利激光核心），并由末个已捕获节点向实时指针延伸平滑阻尼弹性尾线。
- 每个新连入节点触发 420ms 同心扩张磁吸波纹环，核心圆点以过冲弹簧缩放（1.0 -> 1.38 -> 1.12）弹出，并显现指向下一段的精致方向微箭头。
- 验证匹配时所有连入节点与光束丝滑过渡至验证翡翠绿（#10B981），同时一道径向验证冲击波扫过矩阵舱室，顶部锁徽标顺滑旋转弹开。
- 图案不匹配或节点数少于 4 个时，光束瞬闪警示绯红（#F43F5E），矩阵舱室执行 420ms 阻尼水平弹簧抖动（-10px -> +9px -> -6px -> +3px -> 0）后平滑重置。
- 自动演示回放驱动虚拟发光指针以三次贝塞尔缓动沿已保存路径滑行，完整触发真实节点波纹、弹性光束延展与最终翡翠解锁脉冲。
- 所有持续辉光、波纹与抖动动画均遵循 prefers-reduced-motion: reduce，降级为高对比即时反馈状态。

## 品牌语气
暗黑未来感精密仪器美学，融合航天级阳极氧化金属触感、锐利的电青色光学连线、翡翠绿与警示红状态反馈以及克制的高对比工作室聚焦感。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/mobile-gesture-lock-pattern-pad · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
