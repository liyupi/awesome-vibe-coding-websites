---
name: "动态设计师作品集"
name_en: "Motion Designer Portfolio"
colors:
  black: "#111111"
  acid: "#E8FF3A"
  violet: "#6A4CFF"
  violetlight: "#A394FF"
  white: "#F4F4F0"
  grey: "#8A8A94"
  line: "#2A2A30"
typography:
  display_headlines_and_wordmark: { family: "Archivo Variable", weights: [800, 900] }
  body_ui: { family: "Space Grotesk Variable", weights: [400, 500] }
  mono_labels_timecodes_frame_counts: { family: "JetBrains Mono Variable", weights: [400, 500] }
spacing: "区块内边距桌面端 py-24 / 移动端 py-16；容器 max-w-[1240px] px-6；卡片 p-6；8px 基准节奏。"
radius: "棱角分明：卡片、画框与画面均为 0px 直角；按钮采用 rounded-full 胶囊形；曲线卡片采用 rounded-[6px]。"
---

# 动态设计师作品集 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **炭黑** `#111111` — 页面底色
- **酸性黄** `#E8FF3A` — 第一强调色：主标题、主按钮、作品集锦图形、跑马灯横带
- **电光紫** `#6A4CFF` — 第二强调色：色块填充、展示级大字、描边按钮、作品集锦图形
- **浅电光紫** `#A394FF` — 炭黑背景上的小号文字与标签用紫（确保 AA 对比度）
- **柔白** `#F4F4F0` — 正文文字
- **中灰** `#8A8A94` — 弱化文字、时间码
- **细线灰** `#2A2A30` — 细分割线与卡片边框

## 字体排版
- **展示 / 标题与文字标识** — Archivo Variable（OFL），字重 800/900。请自托管字体文件。
- **正文 / 界面文字** — Space Grotesk Variable（OFL），字重 400/500。请自托管字体文件。
- **等宽 / 标签、时间码、帧数** — JetBrains Mono Variable（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：区块内边距桌面端 py-24 / 移动端 py-16；容器 max-w-[1240px] px-6；卡片 p-6；8px 基准节奏。
- 圆角：棱角分明：卡片、画框与画面均为 0px 直角；按钮采用 rounded-full 胶囊形；曲线卡片采用 rounded-[6px]。

## 动效语言
- 首屏作品集锦：由 requestAnimationFrame 驱动的基于时间的 2D Canvas 动画，devicePixelRatio 上限为 2；默认播放，每 20 秒循环一次，滚出视口时自动暂停。
- 作品缩略图：每张卡片仅在悬停或键盘聚焦时于小型 Canvas 上运行 drawThumbnail 循环；其余时候停留在 t = 0 静止帧。
- 案例拆解播放器：播放/暂停、拖拽进度条（0–72 帧的 range 输入框）以及上一帧/下一帧按钮均直接以目标时间调用 drawCase，确保逐帧定位分毫不差。
- 滚动显现：区块进入视口时（Motion whileInView）单次上浮 20px 并淡入，耗时 400ms；内容默认可见。
- 跑马灯：酸性黄横带以每秒 60px 的恒定速度持续向左滚动。
- prefers-reduced-motion：作品集锦、缩略图、案例播放器、跑马灯与滚动显现全部停在 t = 0 静止帧（首屏集锦停在终帧）；除非访客主动点击播放，否则页面无任何运动。

## 视觉与图像风格
全部画面由代码实时绘制：2D Canvas 上的字体、圆、条形与线条，SVG 缓动曲线，以及 CSS 跑马灯。仅限纯平的酸性黄、电光紫、柔白与炭黑；无渐变、无发光、无照片、无视频文件、无外部商标。

## 品牌语气
笃定、干脆、精准。用短句、时间码与帧数说话，而非堆砌形容词。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/motion-designer-portfolio · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
