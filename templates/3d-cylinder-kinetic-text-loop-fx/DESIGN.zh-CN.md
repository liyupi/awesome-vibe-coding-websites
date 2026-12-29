---
name: "3D 圆柱动态文字循环特效"
name_en: "3D Cylinder Kinetic Text Loop FX"
rounded: "none"
colors:
  graphite_stage_void: "#090A0C"
  swiss_calibration_grid: "#1B1E26"
  titanium_white_ink: "#F5F7FA"
  vermilion_signal: "#FF3B1D"
  recessed_steel: "#6B7384"
  porcelain_alternate_canvas: "#F4F3EE"
typography:
  hero_cylinder_display: { family: "Syne", weights: [700, 800] }
  secondary_kinetic_band_ui: { family: "Space Grotesk", weights: [500, 700] }
  telemetry_ring_timecode: { family: "JetBrains Mono", weights: [400, 600] }
spacing: "全出血 100vw x 100vh 舞台且零外边距；右下角悬浮控制胶囊距视口底边与右边各 16px；可折叠抽屉桌面端限宽 340px、移动端为 calc(100vw - 32px)，内边距 16px。"
radius: "网格校准标记与画幅裁切线采用 2px 锐利建筑折角；右下角控制胶囊使用 9999px 全圆角，可折叠悬浮抽屉采用 14px 圆角。"
---

# 3D 圆柱动态文字循环特效 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **石墨舞台深黑** `#090A0C` — 全视口建筑级工作室主背景画布
- **瑞士校准网格灰** `#1B1E26` — 间距 48px 的锐利正交背景网格线与套准十字标
- **钛白主字色** `#F5F7FA` — 高对比度前表面圆柱展示文字与高光边缘
- **朱红信号橙** `#FF3B1D` — 圆柱短语分隔符、光学套准刻度与交互激活态核心强调色
- **暗钢内壁灰** `#6B7384` — 圆柱背面内壁透视文字与次级轴线遥测标记
- **瓷白印刷底色** `#F4F3EE` — 浅色印刷工作室预设背景，支持一键黑墨反转切换

## 字体排版
- **核心圆柱展示体** — Syne（OFL），字重 700/800。请自托管字体文件。
- **次级动态环带与界面** — Space Grotesk（OFL），字重 500/700。请自托管字体文件。
- **遥测微环与时间码** — JetBrains Mono（OFL），字重 400/600。请自托管字体文件。

## 间距与布局
- 间距系统：全出血 100vw x 100vh 舞台且零外边距；右下角悬浮控制胶囊距视口底边与右边各 16px；可折叠抽屉桌面端限宽 340px、移动端为 calc(100vw - 32px)，内边距 16px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化 HTML5 Canvas 2D 渲染，基于高分辨率离屏排印条带烘焙、数学 3D 透视变形、细腻程序化 SVG/Canvas 胶片颗粒与瑞士套准十字标构建，零外部图片 URL 或位图素材。

## 形状与圆角
- 圆角规范：网格校准标记与画幅裁切线采用 2px 锐利建筑折角；右下角控制胶囊使用 9999px 全圆角，可折叠悬浮抽屉采用 14px 圆角。（规范档位：`none`）

## 动效语言
- 确定性 6.0 秒无缝相位循环，第 1 环顺时针旋转整 1 圈，第 2 主视觉环逆时针旋转整 1 圈，第 3 环顺时针旋转整 1 圈，确保 t=0 与 t=6.0 首尾完全无缝衔接。
- 真 3D 圆柱透视投影：将每条离屏排印纹理切分为 120 条竖向细带映射至 (x = R * sin(theta), y = bandY, z = R * cos(theta))，应用 X 俯仰角（默认 -14deg）与 Z 滚转角（默认 -9deg）旋转矩阵，按 (focalLength + z) 执行透视除法并严格按从后到前的深度顺序绘制。
- 程序化镜面扫光通过 pow(max(0, cos(theta - lightAngle)), 6) 调制前表面条带亮度，并在掠射轮廓边缘（|sin(theta)| > 0.88）叠加 1.5px 细腻的朱红色差微光。
- 柔和的正弦垂直呼吸起伏（+/- 4px）以及拖拽时间轴或切换材质预设时的阻尼过渡；遵循 prefers-reduced-motion，在系统开启减弱动态效果时定格于锐利的 t=0 主视觉角度直至用户点击播放。

## 品牌语气
锐利、建筑感、工业级精度的瑞士动态平面设计，零营销干扰元素。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-cylinder-kinetic-text-loop-fx · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
