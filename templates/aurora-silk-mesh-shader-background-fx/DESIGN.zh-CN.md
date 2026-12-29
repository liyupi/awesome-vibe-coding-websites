---
name: "极光丝绸流体着色器背景动效"
name_en: "Aurora Silk Mesh Shader Background FX"
rounded: "full"
colors:
  abyssal_navy: "#050916"
  electric_cobalt: "#2952FF"
  luminous_cyan: "#00E5FF"
  coral_prism: "#FF4D8D"
  pearl_mist: "#E8F8FF"
  ice_slate: "#B8CCE0"
typography:
  stage_overlay_display: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  eyebrow_code_snippets: { family: "JetBrains Mono", weights: [400, 500] }
  drawer_controls: { family: "Inter", weights: [400, 500, 600] }
spacing: "零边距 100vw x 100vh 满屏 WebGL 画布，居中文字浮层容器最大宽度 760px（移动端左右各留 24px 呼吸内边距）。右下角悬浮舞台控制胶囊距视口边缘各 16px。"
radius: "悬浮控制胶囊 9999px，浮层眉标细线胶囊 9999px，自定义/导出/代码浮层抽屉 16px，配色色板按钮 10px。"
---

# 极光丝绸流体着色器背景动效 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **深渊藏蓝** `#050916` — 默认流光钴蓝着色器的深邃暗谷锚点色
- **电光钴蓝** `#2952FF` — 斜向丝绸主体的核心中调色阶
- **流光极青** `#00E5FF` — 高能量绸缎脊线峰顶亮部色
- **珊瑚棱粉** `#FF4D8D` — 织入上层丝绸褶皱的温暖次级色散点缀
- **珠光微雾** `#E8F8FF` — 锐利丝面镜面高光峰与高对比度展示主标题文字色
- **冰岩浅灰** `#B8CCE0` — 舞台辅助副标题与等宽遥测字样色调

## 字体排版
- **舞台浮层展示标题** — Plus Jakarta Sans（OFL），字重 500/600/700。请自托管字体文件。
- **眉标与代码片段** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。
- **抽屉界面控件** — Inter（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：零边距 100vw x 100vh 满屏 WebGL 画布，居中文字浮层容器最大宽度 760px（移动端左右各留 24px 呼吸内边距）。右下角悬浮舞台控制胶囊距视口边缘各 16px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 实时程序化 WebGL GLSL 片元着色器，内置细腻防色带胶片颗粒抖动与自动高 DPI Canvas 2D 多色阶丝绸降级渲染。零外部图片或视频文件。

## 形状与圆角
- 圆角规范：悬浮控制胶囊 9999px，浮层眉标细线胶囊 9999px，自定义/导出/代码浮层抽屉 16px，配色色板按钮 10px。（规范档位：`full`）

## 动效语言
- GLSL 内部采用圆周相位坐标（cos(angle)、sin(angle)）驱动三倍频域扭曲斜向丝带，实现 8.0 秒无接缝周期循环，确保第 0 帧与第 480 帧完全闭合，且 t=0 即呈现鲜明斜向光褶。
- 片元着色器内部通过有限差分法实时估算曲面法线，沿每一道丝绸褶皱脊线投射清晰定向的绸缎镜面高光，彻底避免扁平模糊的渐变质感。
- 交互式指针扰动 Uniform（uPointer、uVelocity）在鼠标或触控拖拽点周围施加平滑阻尼高斯旋涡与尾迹位移，并呈指数自然衰减。
- 在 5 套精选配色间切换时，通过 420ms GPU Uniform 平滑插值令色彩如液体般无缝融汇过渡。
- 尊重 prefers-reduced-motion，将环境流动收束为静止优雅的首屏光影帧，同时保留手动时间轴拖拽、配色切换与本地导出。

## 品牌语气
流光金融科技光学优雅感——雕塑级液态绸缎折光、宝石般钴蓝与极光青光感、克制的编辑排版，彻底告别浑浊糊成一团的泛用渐变光斑。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/aurora-silk-mesh-shader-background-fx · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
