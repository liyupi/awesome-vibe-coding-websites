---
name: "3D 边缘延迟全球地球仪组件"
name_en: "3D Edge Latency World Globe Widget"
rounded: "full"
colors:
  obsidian_studio_backdrop: "#080A0F"
  carbon_card_surface: "#0E131D"
  elevated_slate_surface: "#141B29"
  architectural_hairline: "#1F293D"
  electric_cyan_signal: "#22D3EE"
  signal_emerald: "#34D399"
  pure_porcelain_ink: "#F1F5F9"
  cool_slate_muted: "#94A3B8"
typography:
  component_heading_metric_display: { family: "Space Grotesk", weights: [500, 600, 700] }
  interface_labels_controls: { family: "Inter", weights: [400, 500, 600] }
  latency_numbers_pop_codes_code_drawer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "纯粹居中舞台布局（min-h-screen flex items-center justify-center p-4 sm:p-8）。独立卡片宽度限定为 max-w-[680px] w-full，内边距 20px–24px，内部节奏 12px–16px，外围零干扰元素。"
radius: "外层主卡片圆角 20px，内部遥测子卡片圆角 12px，区域选择器、延迟徽章与右下角控制胶囊采用 9999px 全圆角。"
---

# 3D 边缘延迟全球地球仪组件 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **黑曜石影棚画布** `#080A0F` — 居中独立组件背后的全视口纯色统一影棚背景
- **碳素卡片表面** `#0E131D` — 独立组件主卡片外壳与遥测面板底色
- **悬浮板岩表面** `#141B29` — 交互区域胶囊、指标卡片与右下角控制胶囊填充色
- **精密建筑细线** `#1F293D` — 1px 精密边框、分割线与细微网格线
- **电光青信号色** `#22D3EE` — 活跃地球仪数据包飞线、当前选中区域高亮及主 PoP 信标光环
- **信号翠绿** `#34D399` — 30ms 以内低延迟徽章、健康状态脉动光点及次级飞线尾迹
- **瓷白主墨色** `#F1F5F9` — 主标题、活跃延迟数字与选中胶囊文字
- **冷灰次级文字** `#94A3B8` — 次级标签、未选中区域按钮与单位说明（在深色表面满足 WCAG AA 对比度）

## 字体排版
- **组件标题与指标展示** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **界面标签与交互控件** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **延迟数值、节点代码与代码抽屉** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：纯粹居中舞台布局（min-h-screen flex items-center justify-center p-4 sm:p-8）。独立卡片宽度限定为 max-w-[680px] w-full，内边距 20px–24px，内部节奏 12px–16px，外围零干扰元素。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 代码绘制精密视觉：高分屏 HTML5 2D Canvas 渲染 3D 投影点阵地球，包含精准程序化大洲陆地点阵、淡淡海洋经纬线提示、径向大气边缘辉光、发光数据包飞线与内联 Lucide 图标，零外部图片与地图瓦片。

## 形状与圆角
- 圆角规范：外层主卡片圆角 20px，内部遥测子卡片圆角 12px，区域选择器、延迟徽章与右下角控制胶囊采用 9999px 全圆角。（规范档位：`full`）

## 动效语言
- 60fps 持续 3D 地球仪自动旋转（0.14 rad/s），指针拖拽时平滑暂停，松手后以阻尼角速度惯性滑行（每帧衰减系数 0.94）
- 点击任意区域胶囊时，采用平滑球面插值（650ms 三次缓出）旋转地球仪，将该区域的核心 PoP 节点集群精准居中
- 动态大圆数据包飞线沿抬升的 3D 二次曲线持续流动，前端带有发光光子亮点，每 1.8s–2.6s 在目标节点触发扩散抵达波纹环
- 区域标签切换与指标数值刷新采用弹簧过渡（240ms cubic-bezier(0.22, 1, 0.36, 1)）
- 完整响应 prefers-reduced-motion：暂停自动自转与飞线循环，定格在极具辨识度的半空飞线经典构图，同时保持点击转向与区域查看完全可用

## 品牌语气
建筑感秩序、精密工程美学、高对比度、克制而笃定。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-edge-latency-world-globe-widget · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
