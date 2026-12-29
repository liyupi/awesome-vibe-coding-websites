---
name: "弹簧径向快捷操作轮盘"
name_en: "Spring Radial Action Speed Dial"
rounded: "full"
colors:
  deep_obsidian_stage: "#070910"
  frosted_nebula_glass: "#121827"
  glass_specular_edge: "#2A354D"
  luminous_sky_trigger: "#38BDF8"
  indigo_prism_glow: "#818CF8"
  violet_vector_accent: "#A78BFA"
  warm_amber_type: "#FBBF24"
  coral_shader_rose: "#FB7185"
  mint_audio_emerald: "#34D399"
  crisp_glass_ink: "#F8FAFC"
  orbital_slate_muted: "#94A3B8"
typography:
  floating_action_badge_tool_title_radial_micro_captions: { family: "Space Grotesk", weights: [500, 600, 700] }
  action_descriptions_controls_popover_ui_chrome: { family: "Inter", weights: [400, 500, 600] }
  keyboard_shortcut_badges_f_v_t_s_a_e_exported_tsx_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全屏 100dvh 居中弹性画廊舞台，居中呈现一枚紧凑纵向径向组件总成（顶部悬浮动作标签胶囊 + 380px×380px 同心径向快捷轮盘），四周留有充裕 #070910 留白。中心圆钮 68px、工具瓣 58px、桌面轨道半径 128px（390x844 手机端轨道半径 104px、瓣径 50px，0px 溢出）；右下角控制胶囊固定于 16px 边距（bottom-4 right-4）。"
radius: "中心发光圆钮、6 枚磨砂玻璃径向按钮、同心引导环、悬浮动作标签胶囊与右下角控制胶囊均为 9999px 纯圆几何；Controls 弹层采用 16px 圆角。"
---

# 弹簧径向快捷操作轮盘 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **深黑曜石舞台** `#070910` — 默认 100dvh 均匀纯色画廊舞台画布
- **磨砂星云玻璃** `#121827` — 半透明玻璃工具瓣、悬浮动作标签胶囊与角落控制胶囊
- **玻璃高光描边** `#2A354D` — 1px 玻璃边缘高光与同心轨道细线
- **天青触发流光** `#38BDF8` — 中心「+」发光圆钮光晕、Frame 工具强调色与主轨道高光弧
- **靛蓝棱镜辉光** `#818CF8` — 中心圆钮渐变副色与同心轨道光影层次
- **柔紫矢量强调** `#A78BFA` — Vector 工具瓣高亮与定向微光
- **暖琥珀字形** `#FBBF24` — Type 工具瓣强调色与聚焦微芒
- **珊瑚着色玫瑰** `#FB7185` — Shader 工具瓣强调色与激活外环
- **薄荷声学翡翠** `#34D399` — Audio 工具瓣强调色与激活状态点
- **清透玻璃白墨** `#F8FAFC` — 工具标签、中心「+」字形与悬浮标签标题（对比度 >15:1）
- **轨道灰蓝次墨** `#94A3B8` — 动作提示文案、角度刻度线与快捷键帽文字（对比度 >6.1:1）

## 字体排版
- **悬浮标签工具标题与径向微标注** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **动作说明文案、Controls 弹层与界面控件** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **键盘快捷键角标（F/V/T/S/A/E）与导出 TSX 代码** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全屏 100dvh 居中弹性画廊舞台，居中呈现一枚紧凑纵向径向组件总成（顶部悬浮动作标签胶囊 + 380px×380px 同心径向快捷轮盘），四周留有充裕 #070910 留白。中心圆钮 68px、工具瓣 58px、桌面轨道半径 128px（390x844 手机端轨道半径 104px、瓣径 50px，0px 溢出）；右下角控制胶囊固定于 16px 边距（bottom-4 right-4）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码磨砂玻璃 CSS 光学层次、精密内联 SVG 同心轨道环与定向扇形高光弧，以及 Lucide 矢量图标——零外部图片或 CDN 资源。

## 形状与圆角
- 圆角规范：中心发光圆钮、6 枚磨砂玻璃径向按钮、同心引导环、悬浮动作标签胶囊与右下角控制胶囊均为 9999px 纯圆几何；Controls 弹层采用 16px 圆角。（规范档位：`full`）

## 动效语言
- 弹簧径向绽放与回弹收合：420ms 弹性曲线 cubic-bezier(0.34, 1.56, 0.64, 1) 配合 30ms 顺时针逐瓣错峰延迟自中心向轨道绽放，同步触发 320ms 中心 + 至 × 旋转。
- 指针悬停弹性聚焦放大：220ms 弹簧放大将悬停工具瓣推升至 1.18x 并沿径向外移 +8px，相邻未悬停工具瓣轻柔退让至 0.95x。
- 轨道弧光与悬浮标签联动：240ms 平滑 SVG 扇形高光弧旋转追踪聚焦工具，配合 180ms 标签内容交叉淡入淡出。
- 泛音绽放 Web Audio：手势解锁五声音阶玻璃琶音绽放、柔和滤波收合音、悬停定音玻璃微响与点击晶莹确认音。
- 减弱动态兼容：遵循 prefers-reduced-motion: reduce，去除弹性过冲，平滑落位于清晰透明度与位置状态。

## 品牌语气
灵动发光玻璃质感、弹性物理回弹、利落空间极简与细腻音频工艺。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/spring-radial-action-speed-dial · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
