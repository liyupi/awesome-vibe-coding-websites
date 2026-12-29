---
name: "移动端迷你黑胶音乐浮条与展开唱片面板"
name_en: "Mobile Compact Music Vinyl Mini Bar"
rounded: "full"
colors:
  obsidian_studio_backdrop: "#090A0E"
  smoked_glass_player_shell: "#12151E"
  vinyl_groove_matte_black: "#0B0D12"
  electric_violet_primary: "#8B5CF6"
  luminous_cyan_secondary: "#22D3EE"
  coral_sunset_track_accent: "#F43F5E"
  crisp_porcelain_ink: "#F4F6FB"
  muted_slate_ink: "#8B93A7"
typography:
  track_titles_artist_labels_ui_controls: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  elapsed_timers_audio_spec_code_inspector: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "零外围装饰元素的居中工作室构图，变形暗黑玻璃容器宽度为 w-[min(368px,calc(100vw-32px))]：展开态全封面黑胶面板采用 20px 内边距、居中 208px 唱片盘面与均衡 16px 垂直节奏；收起态悬浮迷你播放条精炼为 76px 高度胶囊，配 12px 水平内边距与 48px 旋转迷你黑胶盘。"
radius: "展开态黑胶面板 30px，紧凑悬浮迷你浮条 24px，黑胶唱片、播放/暂停圆球、进度轨与右下角阶段控制胶囊 9999px，Controls/Code 抽屉 14px。"
---

# 移动端迷你黑胶音乐浮条与展开唱片面板 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **黑曜石画布背景** `#090A0E` — 纯色全屏展示舞台背景
- **烟熏玻璃外壳** `#12151E` — 展开态黑胶面板与收起态迷你浮条共用的半透明暗黑玻璃机身
- **黑胶纹路哑黑** `#0B0D12` — 刻有同心细密纹路的程序化黑胶唱片盘体
- **电光紫罗兰主色** `#8B5CF6` — 曲目 1 环境光晕、立体声频谱峰值微光与进度轨渐变起点
- **莹亮青光辅色** `#22D3EE` — 进度条发光尖端、实时频谱柱高光与音频激活指示色
- **珊瑚晚霞曲目色** `#F43F5E` — 曲目 2 定制黑胶中标艺术与动态环境光晕色调
- **莹白主字色** `#F4F6FB` — 曲目主标题、播放键前景与激活态播控图标高对比度墨色
- **静谧岩灰辅字** `#8B93A7` — 艺人署名、等宽时长读数与次级功能图标

## 字体排版
- **曲目标题、艺人标签与播控界面** — Plus Jakarta Sans（OFL），字重 500/600/700。请自托管字体文件。
- **播放计时、音质徽章与代码检视** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：零外围装饰元素的居中工作室构图，变形暗黑玻璃容器宽度为 w-[min(368px,calc(100vw-32px))]：展开态全封面黑胶面板采用 20px 内边距、居中 208px 唱片盘面与均衡 16px 垂直节奏；收起态悬浮迷你播放条精炼为 76px 高度胶囊，配 12px 水平内边距与 48px 旋转迷你黑胶盘。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制，零外链封面图与音频文件：定制程序化 SVG 黑胶唱片含微纹刻槽、固定斜向棚拍镜面反光、中心主轴孔、铰接唱臂，以及契合 3 首曲目氛围色谱的 3 款抽象几何盘标封面艺术。

## 形状与圆角
- 圆角规范：展开态黑胶面板 30px，紧凑悬浮迷你浮条 24px，黑胶唱片、播放/暂停圆球、进度轨与右下角阶段控制胶囊 9999px，Controls/Code 抽屉 14px。（规范档位：`full`）

## 动效语言
- 展开态全封面黑胶面板与收起态悬浮迷你浮条之间通过 380ms 弹簧曲线（cubic-bezier(0.22, 1, 0.36, 1)）丝滑形变，同步过渡容器高度、内边距、唱片盘缩放尺寸与错峰控件透明度；支持按钮切换与顶栏抓手上下拖动手势。
- 播放期间程序化黑胶唱片由 requestAnimationFrame 持续匀速旋转，暂停时具备轻柔的惯性减速刹停感，同时对角镜面高光保持固定不动以模拟真实棚拍打光。
- 铰接式 SVG 唱臂在开始播放时于 320ms 内柔和摆入 14 度落针唱片边缘，暂停时干脆复位停靠。
- 实时 16 柱（展开态）与 5 柱（迷你条态）立体声均衡器以 60fps 读取 Web Audio AnalyserNode 频谱缓冲并带丝滑回落阻尼，暂停时平稳落回宁静的低幅待机基线。
- 基于 Pointer Capture 的进度滑轨在 touch-action: none 下 1:1 跟手拖拽定位，按下时发光播放头圆点柔和放大。
- 当系统开启 prefers-reduced-motion: reduce 时，所有持续旋转与频谱动效均降级为简洁清晰的高对比度静态状态。

## 品牌语气
富有氛围感、高触感且具精密音响硬件质感的暗黑玻璃音频美学。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/mobile-compact-music-vinyl-mini-bar · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
