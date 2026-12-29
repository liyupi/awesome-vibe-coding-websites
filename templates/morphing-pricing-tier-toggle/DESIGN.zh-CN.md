---
name: "拟态定价周期切换组件"
name_en: "Morphing Pricing Tier Toggle"
rounded: "full"
colors:
  obsidian_stage: "#0B0D12"
  graphite_card_surface: "#131722"
  recessed_track_well: "#0D1018"
  electric_amber: "#F59E0B"
  signal_mint: "#10B981"
  cobalt_indigo: "#4F6BFF"
  crisp_chalk_ink: "#F4F6FA"
  slate_muted_ink: "#94A0B8"
  studio_porcelain: "#F6F7FA"
typography:
  display_odometer_numerals: { family: "Space Grotesk", weights: [500, 600, 700] }
  ui_body_feature_copy: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  telemetry_math_tsx_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "在 max-w-5xl 内居中的沉静工作室网格；极简顶栏桌面端高 56px（移动端 52px）；首屏舞台居中承载最大宽度 460px 的定价卡片，内边距 24px–32px，移动端外侧留白 16px，使切换器、滚轮卡片、CTA 与一键复制 TSX 在 1440x900 与 390x844 首屏完整呈现。"
radius: "卡片外壳 24px（rounded-3xl），凹槽轨道 999px（rounded-full）配 4px 内缩边距，拟态激活胶囊 999px（滑动时微幅拉伸），CTA 按钮 14px，控制芯片 10px，省钱徽章 999px。"
---

# 拟态定价周期切换组件 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **黑曜石舞台** `#0B0D12` — 默认工作室背景画布，叠加极克制的 28px 建筑点阵网格与柔和的 6% 顶部径向微光
- **石墨卡片表面** `#131722` — 主抬升定价卡片本体，配 1px #252C3D 细描边与柔和顶部内高光
- **凹槽滑轨底色** `#0D1018` — 承载按月 / 按年 / 终身切换胶囊的下沉式分段轨道容器
- **电光琥珀** `#F59E0B` — 激活态拟态滑块高亮描边、终身方案价值微光环与触觉聚焦光晕
- **信号薄荷** `#10B981` — 实时省钱徽章（立省 25% / 立省 50%）、功能勾选图标与周期切换确认脉冲
- **钴蓝靛青** `#4F6BFF` — 主 CTA 按钮填充色（搭配 #FFFFFF 文本）及周期切换时的瞬态弹簧边框微光
- **霜白主字** `#F4F6FA` — 深色材质下的主标题、滚轮里程表数字与当前激活分段标签
- **板岩辅字** `#94A0B8` — 辅助描述、账单核算脚注与工作室元信息（WCAG AA 对比度 >5.5:1）
- **工作室白瓷** `#F6F7FA` — 白瓷浅色外观画布，搭配 #FFFFFF 卡片表面、#111827 深色主字、#4B5563 辅字与 #047857 深翠绿省钱徽章

## 字体排版
- **展示标题与里程表数字** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **界面正文与特性文案** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **遥测数据、数学核算与 TSX 代码** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：在 max-w-5xl 内居中的沉静工作室网格；极简顶栏桌面端高 56px（移动端 52px）；首屏舞台居中承载最大宽度 460px 的定价卡片，内边距 24px–32px，移动端外侧留白 16px，使切换器、滚轮卡片、CTA 与一键复制 TSX 在 1440x900 与 390x844 首屏完整呈现。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的建筑级矢量质感：自定义 24px 几何 SVG 品牌徽标、3.5% 透明度点阵细网格、克制的顶部工作室柔和漫射光（<= 6% 透明度，无生硬渐变丝带或巨大背景球体）以及 Lucide SVG 图标。

## 形状与圆角
- 圆角规范：卡片外壳 24px（rounded-3xl），凹槽轨道 999px（rounded-full）配 4px 内缩边距，拟态激活胶囊 999px（滑动时微幅拉伸），CTA 按钮 14px，控制芯片 10px，省钱徽章 999px。（规范档位：`full`）

## 动效语言
- 拟态周期胶囊借助测量边界以弹簧曲线 cubic-bezier(0.22, 1.24, 0.36, 1) 在 360ms 内滑动（支持 240ms / 440ms / 320ms 三档物理预设），按下时具备微幅拉伸与 scale(0.97) 阻尼感。
- 滚轮机械里程表在 overflow-hidden 与 tabular-nums 遮罩内逐位垂直滚动 0–9 数字条，按列错峰缓动（320ms + 每列 45ms），多位数过渡丝滑且零位移抖动。
- 切换计费周期时触发克制的 520ms 径向边框微光扩散（按年信号薄荷、终身电光琥珀、按月钴蓝靛青，峰值透明度 <= 32%）。
- 省钱徽章在切换周期时于 260ms 内淡入淡出并纵向轻弹（translateY 6px 到 0），不造成卡片头部高度跳动。
- 通过 Web Audio API 纯代码合成 18ms 机械拨动轻响与币种/席位棘轮微音，仅在首次用户交互后初始化并由顶栏静音开关控制。
- 严格遵循 prefers-reduced-motion: reduce，关闭弹簧过冲、滚轮垂直位移与微光扩散，降级为 120ms 透明度切换。

## 品牌语气
建筑感、触觉细腻、克制内敛且数学严谨——像一件瑞士精密工业仪表组件，而非喧闹的营销落地页。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/morphing-pricing-tier-toggle · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
