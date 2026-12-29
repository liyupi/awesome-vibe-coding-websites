---
name: "液态涟漪悬停折射着色器"
name_en: "Liquid Ripple Image Hover Shader"
rounded: "full"
colors:
  warm_alabaster: "#F6F4EF"
  gallery_limestone: "#EAE5DB"
  obsidian_ink: "#141413"
  optical_cobalt: "#295BFF"
  terracotta_sun: "#D95D39"
  refraction_cyan: "#22C7D6"
  muted_graphite: "#6B675E"
typography:
  editorial_display_serif: { family: "Cormorant Garamond", weights: [400, 500, 600] }
  ui_controls_sans: { family: "Plus Jakarta Sans", weights: [400, 500, 600] }
  technical_readout_mono: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "全视口 100vw x 100vh 均匀暖雪花石膏工作室舞台，桌面端居中 16:10 艺术画板（最大宽度 1160px）四周留白 40px-56px，390px 移动端留白 16px。右下角悬浮控制胶囊固定内缩 16px。"
radius: "艺术画板采用 4px 建筑圆角与 1px rgba(20,20,19,0.09) 细边及细腻悬浮阴影；右下角悬浮胶囊采用 9999px 全圆胶囊角，展开抽屉采用 16px 圆角。"
---

# 液态涟漪悬停折射着色器 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖雪花石膏** `#F6F4EF` — 纯净均匀的全视口工作室舞台背景
- **画廊石灰岩** `#EAE5DB` — 程序化艺术画板底面与克制哑光内嵌边线
- **曜石墨黑** `#141413` — 主衬线展示文字、锐利发丝线以及高对比悬浮控制胶囊底色
- **光学钴蓝** `#295BFF` — 经液态涟漪折射的主发光雕塑棱镜强调色
- **赤陶暖阳** `#D95D39` — 编辑艺术画板中的辅助暖调建筑高光色
- **折射青光** `#22C7D6` — 波峰边缘呈现的细微棱镜色散光晕
- **沉静石墨** `#6B675E` — 悬浮控制抽屉中的辅助元信息与弱化标签

## 字体排版
- **编辑展示衬线体** — Cormorant Garamond（OFL），字重 400/500/600。请自托管字体文件。
- **界面控件无衬线体** — Plus Jakarta Sans（OFL），字重 400/500/600。请自托管字体文件。
- **技术读数等宽体** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：全视口 100vw x 100vh 均匀暖雪花石膏工作室舞台，桌面端居中 16:10 艺术画板（最大宽度 1160px）四周留白 40px-56px，390px 移动端留白 16px。右下角悬浮控制胶囊固定内缩 16px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 离屏 1920x1200 HTML5 Canvas 程序化绘制的高分编辑艺术画板并上传为 WebGL2 mipmap 纹理，内置 3 款精选画廊画板，零外部图片链接。

## 形状与圆角
- 圆角规范：艺术画板采用 4px 建筑圆角与 1px rgba(20,20,19,0.09) 细边及细腻悬浮阴影；右下角悬浮胶囊采用 9999px 全圆胶囊角，展开抽屉采用 16px 圆角。（规范档位：`full`）

## 动效语言
- 确定性 6.0s 无缝循环（window.__vfRenderAt(t)）：4 个相位衔接的自主涟漪发射源沿隐形 8 字轨迹巡游，确保 t=0 已有 3 道同心波纹正在扩散。
- 实时交互指针尾迹：悬停、滑动、触屏拖拽与点击向 40 槽环形缓冲注入阻尼毛细水波，按速度缩放振幅并依黏度衰减（1.2s-3.2s）。
- GLSL 片元光学渲染：解析计算叠加表面高度梯度 (dx, dy)，偏移 UV 坐标并沿法线分离 R/G/B 通道实现色散折射与定向高光。
- 右下角自定义与代码抽屉采用 220ms cubic-bezier(0.22, 1, 0.36, 1) 弹簧淡入过渡。
- 尊重 prefers-reduced-motion：暂停在 t=0 的清晰水波展示帧，同时保留手动时间轴拖动、导出与代码复制功能。

## 品牌语气
建筑感、触感细腻、克制沉静、光学通透、高端时尚画册级精密度。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/liquid-ripple-image-hover-shader · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
