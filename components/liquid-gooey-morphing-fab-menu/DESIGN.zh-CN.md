---
name: "液态粘连变形悬浮按钮菜单"
name_en: "Liquid Gooey Morphing FAB Menu"
rounded: "full"
colors:
  studio_porcelain: "#F7F8FA"
  glass_surface: "#FFFFFF"
  hairline_frost: "#E2E8F0"
  obsidian_ink: "#0F172A"
  electric_cobalt: "#2563EB"
  cobalt_glow: "#3B82F6"
  slate_secondary: "#64748B"
  pure_specular: "#F8FAFC"
typography:
  tooltip_labels_status_pill_mode_switcher: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  controls_popover_interactive_captions: { family: "Inter", weights: [400, 500, 600] }
  physics_readouts_shortcut_keys_tsx_code_drawer: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "全视口 Flex 居中零外框舞台（min-h-screen w-full p-4 md:p-8），无页面页眉、营销文案或页脚。居中交互液态区在桌面端宽 400px × 高 380px（390px 移动端紧凑缩放至 336px × 336px，零横向溢出），容纳 76px 中心主球与四枚 56px 卫星液滴（轨道半径 82px–96px），上方 24px 悬浮情境反馈胶囊，下方 24px 居中安置 256px 宽的径向/弧形/线性磨砂切换胶囊。"
radius: "全部液态融球 9999px（正圆），形态切换胶囊与滑块 9999px，情境提示气泡 10px，角标悬浮控制胶囊 9999px，代码抽屉弹窗 18px。"
---

# 液态粘连变形悬浮按钮菜单 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **工作室瓷白** `#F7F8FA` — 默认全视口零外框纯净浅色工作室舞台背景
- **玻璃浮层** `#FFFFFF` — 磨砂形态切换胶囊、悬停提示气泡与控制面板表面
- **霜灰细边** `#E2E8F0` — 精致 1px 工作室胶囊边框、分割细线与柔和轨道导引环
- **墨曜深黑** `#0F172A` — 中心触觉操作主球本体、高对比排印文字与暗夜工作室底色
- **电光钴蓝** `#2563EB` — 黏稠卫星操作液滴、液态弯月桥接与激活态模式强调色
- **钴蓝辉光** `#3B82F6` — 卫星液滴悬停高光与柔和中心径向舞台光晕
- **石板次灰** `#64748B` — 非激活模式标签、快捷键提示与轻量状态元数据
- **纯净镜面** `#F8FAFC` — 深色与钴蓝球体内部高清 Lucide 图标及精致顶部镜面高光弧

## 字体排版
- **提示气泡标签、状态胶囊与形态切换器** — Plus Jakarta Sans（OFL），字重 500/600/700。请自托管字体文件。
- **控制弹层与交互说明** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **物理参数读数、快捷键徽章与 TSX 代码抽屉** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：全视口 Flex 居中零外框舞台（min-h-screen w-full p-4 md:p-8），无页面页眉、营销文案或页脚。居中交互液态区在桌面端宽 400px × 高 380px（390px 移动端紧凑缩放至 336px × 336px，零横向溢出），容纳 76px 中心主球与四枚 56px 卫星液滴（轨道半径 82px–96px），上方 24px 悬浮情境反馈胶囊，下方 24px 居中安置 256px 宽的径向/弧形/线性磨砂切换胶囊。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 代码绘制 SVG 滤镜液态几何、光学镜面高光、柔和色调环境微光及 Lucide 矢量图标——零外部图片或位图。

## 形状与圆角
- 圆角规范：全部液态融球 9999px（正圆），形态切换胶囊与滑块 9999px，情境提示气泡 10px，角标悬浮控制胶囊 9999px，代码抽屉弹窗 18px。（规范档位：`full`）

## 动效语言
- 60fps requestAnimationFrame 二阶弹簧物理引擎驱动全部卫星液滴与中间弯月牵引微珠，带错峰发射延迟（0ms、38ms、76ms、114ms）与自然弹性过冲。
- 精准校准的 SVG 滤镜（feGaussianBlur stdDeviation=11 + feColorMatrix Alpha 增益 26 / 偏移 -10）将相交球体与弯月微珠融合成边缘锐利的沙漏形液态桥接，而同步的无滤镜上层确保图标零模糊。
- 在径向、弧形、线性三种形态间切换时，4 枚液滴的弹簧目标向量实时平滑重算，液桥随之拉伸、收窄并重新融合。
- 悬停任意卫星液滴时会朝指针方向磁吸微移 5px，同步放大其弯月牵引微珠以强化液态张力颈桥，并浮现带快捷键徽章的磨砂提示气泡。
- 点击中心主球时，其 Plus 图标伴随弹簧过冲顺滑旋转 45deg 变为 X，带动液态星团收拢或绽放；所有动效在 prefers-reduced-motion 下优雅降级。

## 品牌语气
触觉工作室雕塑——锋锐清澈的光学图标覆于黏稠流体物理之上，在纯白浅灰底面上形成墨黑与电光钴蓝的高反差张力。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/liquid-gooey-morphing-fab-menu · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
