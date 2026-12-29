---
name: "移动端磨砂分段胶囊顶部切换器"
name_en: "Mobile Segmented Pill Header Switch"
rounded: "full"
colors:
  studio_porcelain: "#F5F6F8"
  optical_frost_surface: "#FFFFFF"
  frosted_rail_well: "#E9EDF4"
  slate_ink: "#0F172A"
  cool_slate_muted: "#5B6578"
  cobalt_glacier: "#2563EB"
  coral_pulse: "#F43F5E"
  smoked_obsidian_stage: "#090A0E"
typography:
  component_ui_segment_labels: { family: "Plus Jakarta Sans Variable", weights: [500, 600, 700] }
  code_drawer_numeric_telemetry: { family: "JetBrains Mono Variable", weights: [400, 500] }
spacing: "视口居中单舞台弹性布局（min-h-[100dvh]，390px 移动端 p-4，1440px 桌面端 p-8），零页面滚动。主组件整体限宽 max-w-[440px] w-full；胶囊轨道高度 52px、内边距 4px，每个分段触控高度不低于 44px，与下方紧凑上下文预览托盘保持 14px 垂直间距。"
radius: "外层磨砂顶栏胶囊 28px（rounded-[28px]），分段轨道全胶囊圆角（9999px），滑动滑块全胶囊圆角（9999px），紧凑预览卡片 22px，角落悬浮工具胶囊全胶囊圆角（9999px）。"
---

# 移动端磨砂分段胶囊顶部切换器 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **瓷白舞台底** `#F5F6F8` — 日间模式下零装饰组件陈列舞台的默认纯净背景
- **光学磨砂白** `#FFFFFF` — 半透明玻璃顶栏外壳与滑动激活胶囊滑块（76%–92% 透明度配合背景虚化）
- **磨砂轨道槽** `#E9EDF4` — 滑动半透明胶囊滑块后方的微凹分段轨道底槽
- **墨岩深灰** `#0F172A` — 主激活态标签文字、锐利图标与高对比度标题
- **雾岩次灰** `#5B6578` — 非激活分段标签与柔和次级元数据
- **冰川钴蓝** `#2563EB` — 主激活态图标着色、焦点外框与交互模式徽标
- **珊瑚脉冲红** `#F43F5E` — 呼吸动画未读提醒圆点与实时关注指示器
- **烟熏曜石暗底** `#090A0E` — 组件主题切换至烟熏深色模式时的暗色玻璃舞台画布

## 字体排版
- **组件界面与分段标签** — Plus Jakarta Sans Variable（OFL），字重 500/600/700。请自托管字体文件。
- **代码抽屉与数值遥测** — JetBrains Mono Variable（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：视口居中单舞台弹性布局（min-h-[100dvh]，390px 移动端 p-4，1440px 桌面端 p-8），零页面滚动。主组件整体限宽 max-w-[440px] w-full；胶囊轨道高度 52px、内边距 4px，每个分段触控高度不低于 44px，与下方紧凑上下文预览托盘保持 14px 垂直间距。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的玻璃拟态材质、精密多层 CSS 阴影、镜面高光边缘渐变、锐利内联/Lucide 矢量图标，以及紧凑预览托盘内的轻量 SVG 微型折线图。零位图与零外部文件。

## 形状与圆角
- 圆角规范：外层磨砂顶栏胶囊 28px（rounded-[28px]），分段轨道全胶囊圆角（9999px），滑动滑块全胶囊圆角（9999px），紧凑预览卡片 22px，角落悬浮工具胶囊全胶囊圆角（9999px）。（规范档位：`full`）

## 动效语言
- 激活胶囊滑块采用 Motion layoutId 弹簧过渡（默认 Snappy：stiffness 460、damping 34、mass 0.78；Controls 中可切换 Silky 与 Crisp 预设），落定瞬间伴随细腻的高光掠过
- 每个分段图标切入激活态时执行 180ms 弹簧缩放与描边形变（1.0 -> 1.12 -> 1.0，伴随线宽微调与柔和内填显露）
- 未读脉冲圆点呈柔和呼吸态（2200ms 周期内光环由 1.0 扩至 1.25），当预览条中所有未读条目被点击已读时以 200ms 弹簧收束消失
- 表面主题切换在 260ms 内平滑过渡背景底色、玻璃着色、边框亮度与阴影层次，同时完成太阳/月亮图标形变
- 全部动效严格遵循 prefers-reduced-motion，在减弱动效偏好下自动降级为干脆利落的瞬时透明度切换

## 品牌语气
利落、富有触感、精密雕琢、沉静克制、零冗余干扰。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/mobile-segmented-pill-header-switch · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
