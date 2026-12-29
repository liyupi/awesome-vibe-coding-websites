---
name: "触感工业硬件旋钮与线性推子"
name_en: "Tactile Hardware Rotary Dial & Slider"
rounded: "full"
colors:
  pure_obsidian_stage: "#080A0D"
  anodized_chassis_slate: "#11151B"
  recessed_milled_well: "#07090C"
  brushed_aluminum_alloy: "#242B35"
  chamfer_hairline_steel: "#2A323E"
  luminous_amber_telemetry: "#F59E0B"
  signal_emerald_telemetry: "#10B981"
  peak_warm_coral: "#FB7185"
  engraved_titanium_ink: "#E5E9F0"
  muted_graphite_legend: "#7B8696"
typography:
  hardware_module_title_code_drawer_headings: { family: "Space Grotesk", weights: [500, 600, 700] }
  controls_popover_labels_subtle_captions: { family: "Inter", weights: [400, 500, 600] }
  oled_db_hz_readouts_scale_ticks_percentages_tsx_code_viewer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全视口 100dvh 居中 Flexbox 舞台，在 #080A0D 画布正中央陈列唯一一台精工硬件单元，四周保留充裕深色留白。1440x900 桌面端机身宽 580px、高约 370px，内含 24px 外框内边距、54px 顶部 OLED 遥测带及左 300px 旋钮仓 + 右 212px 推子峰值表仓；390x844 移动端收拢至 calc(100vw - 24px) 纵向排布且 0px 横向溢出；右下角角标严格内收 16px（bottom-4 right-4）。"
radius: "22px 机加工外壳圆角（内部凹槽区 16px），9999px 正圆 168px 旋转编码器与环形刻度灯圈，10px 凹槽 OLED 玻璃窗，8px 铣削滑槽与 T 型推子帽，9999px 右下角悬浮胶囊，18px 控制浮层，代码抽屉左侧 16px 圆角。"
---

# 触感工业硬件旋钮与线性推子 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **纯净黑曜石舞台** `#080A0D` — 全视口 100dvh 均一深黑摄影棚背景画布，无任何干扰渐变或条纹
- **阳极氧化岩灰机身** `#11151B` — 精加工铝黑硬件外壳主表面，配细微顶部倒角高光
- **铣削凹槽底色** `#07090C` — 深凹 OLED 遥测视窗、推子滑槽与旋钮底座阴影槽
- **拉丝铝合金材质** `#242B35` — 机加工旋钮顶盖与推子帽基底，叠加锥形金属拉丝镜面渐变
- **精密倒角钢线** `#2A323E` — 1px 外缘金属勾边、面板分缝线与丝印刻度线
- **炽亮琥珀遥测** `#F59E0B` — 点亮的环形 LED 刻度、旋钮指针发光槽与 OLED 实时 dB 读数
- **信号翡翠绿遥测** `#10B981` — 电源状态灯、线性段落推子点亮灯带、推子中心光缝与实时 Hz 读数
- **峰值暖珊瑚红** `#FB7185` — 旋钮环形 LED 超过 88% 余量的过载警示刻度与峰值表顶部两格
- **蚀刻钛白主字** `#E5E9F0` — 高对比机身主标识、激活态读数标签与 OLED 副标签
- **哑光石墨刻度字** `#7B8696` — 次级刻度数值、精细丝印分度与凹槽微标签

## 字体排版
- **硬件模块标题与代码抽屉标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **控制浮层标签与辅助说明** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **OLED 实时 dB/Hz 读数、刻度数值、百分比与 TSX 代码视图** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全视口 100dvh 居中 Flexbox 舞台，在 #080A0D 画布正中央陈列唯一一台精工硬件单元，四周保留充裕深色留白。1440x900 桌面端机身宽 580px、高约 370px，内含 24px 外框内边距、54px 顶部 OLED 遥测带及左 300px 旋钮仓 + 右 212px 推子峰值表仓；390x844 移动端收拢至 calc(100vw - 24px) 纵向排布且 0px 横向溢出；右下角角标严格内收 16px（bottom-4 right-4）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 代码绘制工业级 SVG 与光学 CSS 质感：29 颗矢量环形 LED 刻度、同心拉丝铝锥形渐变、凹槽推子分度标尺、发光分段峰值表、四角微缩沉头六角螺丝与 Lucide 图标（零外部图片或音频素材）。

## 形状与圆角
- 圆角规范：22px 机加工外壳圆角（内部凹槽区 16px），9999px 正圆 168px 旋转编码器与环形刻度灯圈，10px 凹槽 OLED 玻璃窗，8px 铣削滑槽与 T 型推子帽，9999px 右下角悬浮胶囊，18px 控制浮层，代码抽屉左侧 16px 圆角。（规范档位：`full`）

## 动效语言
- 角度联动金属拉丝镜面高光：旋转阳极氧化铝旋钮时通过 Pointer Capture 以 60fps 顺滑同步旋转指针发光槽并微移锥形高光面，零 React 布局抖动。
- 29 颗精密校准环形 LED 弧：旋钮从 -135deg 扫向 +135deg 逐颗点亮带柔和光晕的琥珀色（#F59E0B）刻度灯，超过 88% 余量时平滑过渡至暖珊瑚红（#FB7185）。
- 磁吸段落推子停驻：拖动线性推子顺滑跟手，开启磁吸后在 5 档校准停驻点（0%、25%、50%、68%、100%）呈现柔和阻力并瞬间以翡翠绿（#10B981）点亮刻度标。
- 实时呼吸 12 段微峰值电平表：通过 requestAnimationFrame 随旋钮增益 dB 与推子截止 Hz 动态呼吸跳动，prefers-reduced-motion: reduce 下退化为稳定灯条。
- 交互触发 Web Audio 机械声反馈：仅在用户指针/滚轮/键盘操作后合成 14ms 编码器微响与 20ms 阻尼段落咔哒声，并即时响应静音开关。
- 右下角控制浮层与右侧代码抽屉分别以 180ms-220ms 利落缓动展开，按 Escape 或点击遮罩即可关闭。

## 品牌语气
精工铣削、深邃暗黑、触感扎实、精密校准——如同一台置于哑光黑石台面上的独立母带工作室参考级硬件模块。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/tactile-hardware-slider-dial · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
