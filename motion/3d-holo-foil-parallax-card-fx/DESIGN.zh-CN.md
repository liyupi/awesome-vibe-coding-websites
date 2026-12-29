---
name: "3D 全息箔片视差卡片动效"
name_en: "3D Holo Foil Parallax Card FX"
rounded: "full"
colors:
  obsidian_stage: "#040507"
  machined_titanium: "#12161E"
  electric_volt: "#CCFF00"
  spectral_cyan: "#00F0FF"
  prismatic_magenta: "#FF2E93"
  titanium_white: "#F4F7FA"
  etched_slate: "#8B95A7"
typography:
  card_wordmark_display: { family: "Space Grotesk", weights: [500, 600, 700] }
  serial_telemetry_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
  drawer_ui_controls: { family: "Inter", weights: [400, 500, 600] }
spacing: "100vw x 100vh 零滚动全视口纯净舞台，居中呈现 460px x 290px 卡片（移动端自适应 min(88vw, 440px) 并保持 1.586:1 比例）。右下角悬浮舞台胶囊距底部与右侧边缘各 16px，内部元素间距 8px。"
radius: "卡片外倒角 20px，内部几何金属芯片 6px，右下角悬浮控制胶囊 9999px，弹出抽屉 16px，内部输入控件 10px。"
---

# 3D 全息箔片视差卡片动效 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **黑曜舞台** `#040507` — 全视口纯净深色摄影棚背景画布
- **精工钛灰** `#12161E` — 卡片正面深色阳极氧化金属基底
- **酸能电光** `#CCFF00` — 标志性电光金融科技强调色，用于状态指示灯、微刻度标尺与激活态控件高亮
- **光谱青蓝** `#00F0FF` — 主全息衍射色散光带
- **棱镜品红** `#FF2E93` — 与镜面反射角相对的次级虹彩箔片偏移光带
- **钛白铭文** `#F4F7FA` — 高对比度镌刻品牌字标与持卡人文字
- **蚀刻冷灰** `#8B95A7` — 次级微遥测标签与精致控制栏辅助说明

## 字体排版
- **卡片字标与展示标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **序列遥测与代码** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。
- **抽屉界面控件** — Inter（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：100vw x 100vh 零滚动全视口纯净舞台，居中呈现 460px x 290px 卡片（移动端自适应 min(88vw, 440px) 并保持 1.586:1 比例）。右下角悬浮舞台胶囊距底部与右侧边缘各 16px，内部元素间距 8px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码程序化生成：实时 HTML5 Canvas 2D 全息衍射光栅、CNC 微雕玑镂波纹曲线、各向异性拉丝金属颗粒、几何六边形安全芯片 SVG，以及用于本地离线 2x PNG 与 60fps WebM 导出的离屏高 DPI Canvas 合成器。零外部图片 URL。

## 形状与圆角
- 圆角规范：卡片外倒角 20px，内部几何金属芯片 6px，右下角悬浮控制胶囊 9999px，弹出抽屉 16px，内部输入控件 10px。（规范档位：`full`）

## 动效语言
- 确定性 8.0 秒无缝八字形自动巡航循环：tiltY = -18deg * cos(2*pi*t/8 + 0.45)、tiltX = 12deg * sin(4*pi*t/8 + 0.65)，在 t=0 初始帧即处于富有张力的倾斜姿态，彩虹衍射光带与 3D 金属边厚立即可见。
- 弹簧阻尼指针倾斜与触控拖拽视差（刚度 180、阻尼 20），光标进入舞台时无缝接管卡片倾斜，移出或切回自动模式时平滑过渡回确定性巡航。
- 实时程序化衍射相位联动：卡片倾角直接驱动彩虹光栅频率偏移、斜向镜面高光扫掠、玑镂纹微光强度与反方向地面投影偏移。
- 多层挤出 3D 景深分离：卡片基底位于 translateZ(0px)，6 层精工金属边框堆叠于 -1px 至 -10px，全息棱镜徽章悬浮于 translateZ(14px)，清晰镌刻文字层位于 translateZ(20px)。
- 严格响应 prefers-reduced-motion，默认暂停自动巡航同时保留手动拖拽时间轴、指针倾斜、参数定制与导出功能。

## 品牌语气
犀利的电光金融科技工业精密感——黑曜石钛金属表面、高能酸电光黄绿点缀、清澈光学层次、零视觉杂音。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-holo-foil-parallax-card-fx · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
