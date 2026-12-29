---
name: "移动端 3D 圆柱滚轮选择器"
name_en: "Mobile 3D Drum Picker Wheel"
rounded: "full"
colors:
  studio_daylight_backdrop: "#F5F6F8"
  frosted_chassis_surface: "#FFFFFF"
  recessed_drum_bay: "#F1F3F7"
  anodized_slate_chassis: "#151922"
  machined_lens_highlight: "#E8ECF2"
  signal_terracotta_orange: "#EA580C"
  electric_cobalt: "#2563EB"
  emerald_latch: "#10B981"
  graphite_ink: "#0F172A"
  brushed_pewter: "#64748B"
typography:
  ui_labels_day_column: { family: "Plus Jakarta Sans Variable", weights: [500, 600, 700] }
  tabular_drum_numerals_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "视口铺满 100svh 纯净 #F5F6F8 画布，居中 Flex 布局配 12px 水平安全内边距（px-3），确保 max-w-[366px] 机身在 390px 移动端实现 0px 水平溢出。机身内边距 16px、顶栏 48px、列标带 24px、3D 圆柱滚轮仓高 236px，含居中 44px 透镜条与三列网格（grid-cols-[1.35fr_0.9fr_0.9fr]）。"
radius: "滚轮外机身 28px（rounded-[28px]），下沉滚轮仓 20px（rounded-[20px]），机加工中央透镜条 14px（rounded-[14px]），确认按钮 9999px，右下角悬浮控制栏 9999px，折叠抽屉卡片 20px。"
---

# 移动端 3D 圆柱滚轮选择器 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **工作室日光画布** `#F5F6F8` — 覆盖全视口的纯净统一零外围装饰舞台背景
- **磨砂机身表面** `#FFFFFF` — 机加工磨砂日光外机身（rgba(255,255,255,0.92)）与顶部镜面高光沿
- **下沉滚轮仓** `#F1F3F7` — 微凹内部滚轮槽位底色，在旋转 3D 圆柱后方塑造物理纵深
- **阳极氧化板岩机身** `#151922` — 可在控件抽屉切换的深色阳极氧化机身饰面
- **机加工透镜高亮** `#E8ECF2` — 居中 44px 半透明选区透镜带与金属细线分隔框
- **工业陶橙指示色** `#EA580C` — 工业强调主色（[ACCENT_HEX]），用于左右透镜精密指示尖角与焦点列提示
- **电光钴蓝** `#2563EB` — 确认按钮悬停高亮与控件抽屉备选指示色板
- **翡翠锁扣绿** `#10B981` — 用户点击 [CONFIRM_LABEL] 后的确认脉冲胶囊与对勾反馈色
- **石墨墨黑** `#0F172A` — 中央激活态滚轮数字与顶部实时读数的高对比度主墨色
- **拉丝锡灰** `#64748B` — 偏离中轴的弯曲次级滚轮项、列标题微字（日段 / 时 / 分）与侧边刻度线

## 字体排版
- **界面标签与日段列** — Plus Jakarta Sans Variable（OFL），字重 500/600/700。请自托管字体文件。
- **等宽滚轮数字与源码** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：视口铺满 100svh 纯净 #F5F6F8 画布，居中 Flex 布局配 12px 水平安全内边距（px-3），确保 max-w-[366px] 机身在 390px 移动端实现 0px 水平溢出。机身内边距 16px、顶栏 48px、列标带 24px、3D 圆柱滚轮仓高 236px，含居中 44px 透镜条与三列网格（grid-cols-[1.35fr_0.9fr_0.9fr]）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码精绘的工业质感表面：多层半透明玻璃透镜高光、细腻 SVG 侧边标尺刻度、发丝级高光分隔线与锐利等宽数字排版。零照片、零远程资源、零仿真手机边框。

## 形状与圆角
- 圆角规范：滚轮外机身 28px（rounded-[28px]），下沉滚轮仓 20px（rounded-[20px]），机加工中央透镜条 14px（rounded-[14px]），确认按钮 9999px，右下角悬浮控制栏 9999px，折叠抽屉卡片 20px。（规范档位：`full`）

## 动效语言
- 真实 CSS 3D 圆柱投影：每列启用 perspective: 960px 与 transform-style: preserve-3d，连续浮点偏移 ±4 步内可见项按 rotateX(delta * -22deg) translateZ(108px) 定位，叠加余弦透明度衰减（1.0 → 0.16）与 backface-visibility: hidden。
- 惯性飞轮物理引擎：追踪指针拖拽瞬时速度，松手后指数衰减惯性滑行（支持清脆档位 / 重型飞轮 / 丝滑滑行三档调节），边界施加橡皮筋阻力并通过阻尼弹簧吸附至整数刻度。
- 每次跨越整数索引边界即触发 Web Audio 精密机械刻度滴答声，并伴随两侧工业指示尖角轻微脉动。
- 点击确认（[CONFIRM_LABEL]）触发 180ms 按压反馈并平滑形变为 #10B981 翡翠绿对勾胶囊与双响锁扣提示音，持续 1.6s 后复位。
- 开启 prefers-reduced-motion: reduce 时停用惯性滑行与演示旋转动画，改为精准即时吸附整格刻度并完整保留 3D 曲率与全交互能力。

## 品牌语气
工业级精密感、磨砂日光清澈度、克制考究的机加工触感。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/mobile-3d-drum-picker-wheel · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
