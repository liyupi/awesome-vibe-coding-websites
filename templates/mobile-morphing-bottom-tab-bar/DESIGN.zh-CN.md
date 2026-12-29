---
name: "移动端形变底部标签栏"
name_en: "Mobile Morphing Bottom Tab Bar"
rounded: "full"
colors:
  studio_daylight_backdrop: "#F5F6F8"
  frosted_light_dock: "#FFFFFF"
  frosted_obsidian_dock: "#121622"
  electric_cobalt: "#2563EB"
  deep_indigo: "#4F46E5"
  signal_coral: "#F43F5E"
  teal_mint: "#0D9488"
  slate_ink: "#0F172A"
  muted_slate: "#64748B"
typography:
  ui_display_labels: { family: "Plus Jakarta Sans Variable", weights: [500, 600, 700] }
  badges_code_snippet: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "视口铺满 100svh 的纯净 #F5F6F8 画布，居中 Flex 布局配 16px 水平安全内边距（px-4），确保 376px 宽底栏在 390px 移动端实现 0px 水平溢出。底栏高度 76px、内边距 10px、5 列网格（1fr 1fr 72px 1fr 1fr），扇形快捷操作弧线悬浮于居中主球上方 82px 并保持 12px 间距。"
radius: "底栏外框胶囊 28px（rounded-[28px]），弹簧滑行高亮胶囊 20px（rounded-[20px]），居中「+」主球 9999px，扇形快捷操作胶囊 9999px，右下角悬浮控制栏 9999px，折叠抽屉卡片 20px。"
---

# 移动端形变底部标签栏 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **工作室日光画布** `#F5F6F8` — 覆盖全视口的纯净统一零外围装饰舞台背景
- **磨砂浅色底栏** `#FFFFFF` — 浅色模式下的半透明磨砂玻璃胶囊（rgba(255,255,255,0.88) + 20px 模糊）与扇形操作胶囊底色
- **磨砂曜石底栏** `#121622` — 深色底栏模式下的半透明深色玻璃胶囊底色（rgba(18,22,34,0.92) + 20px 模糊）
- **电光钴蓝** `#2563EB` — 主强调色（[ACCENT_HEX]），用于居中「+」悬浮球、激活滑行胶囊描边及激活态标签图标文字
- **深邃靛蓝** `#4F46E5` — 居中「+」按钮次级渐变终点色，营造光学宝石纵深感与镜面微光
- **信号珊瑚红** `#F43F5E` — 消息标签的动态脉冲未读计数角标，以及语音备忘扇形快捷操作的点缀色
- **青碧薄荷** `#0D9488` — 新建笔记扇形快捷操作图标强调色与微提示确认芯片对勾色
- **石板墨黑** `#0F172A` — 浅色界面高对比度主标签文字与激活态图标墨色
- **柔和石板灰** `#64748B` — 未选中标签图标、微标签与控件抽屉辅助说明文字

## 字体排版
- **界面展示与标签** — Plus Jakarta Sans Variable（OFL），字重 500/600/700。请自托管字体文件。
- **角标数字与代码片段** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：视口铺满 100svh 的纯净 #F5F6F8 画布，居中 Flex 布局配 16px 水平安全内边距（px-4），确保 376px 宽底栏在 390px 移动端实现 0px 水平溢出。底栏高度 76px、内边距 10px、5 列网格（1fr 1fr 72px 1fr 1fr），扇形快捷操作弧线悬浮于居中主球上方 82px 并保持 12px 间距。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码打造的光学磨砂玻璃质感、多层次环境柔和阴影、顶部发丝级高光描边与锐利 Lucide 矢量图标。零照片、零外部位图、零手机硬件外壳。

## 形状与圆角
- 圆角规范：底栏外框胶囊 28px（rounded-[28px]），弹簧滑行高亮胶囊 20px（rounded-[20px]），居中「+」主球 9999px，扇形快捷操作胶囊 9999px，右下角悬浮控制栏 9999px，折叠抽屉卡片 20px。（规范档位：`full`）

## 动效语言
- 弹簧滑行激活高亮胶囊通过 ResizeObserver 结合 offsetLeft 与 offsetWidth 实时测量目标槽位，并经阻尼谐振弹簧求解器插值驱动水平位移 x、宽度 w 及高速移动时的细微弹性拉伸（默认利落：刚度 420/阻尼 30；弹跳：340/19；丝滑：240/28）。
- 居中「+」主球在 0deg 与 45deg 间平滑旋转并伴随按下触感缩放（pointerdown 缩放 0.92），同时以 40ms 错峰弹簧将 3 个快捷新建胶囊从球心展开至对称弧位（左 -102px/-72px、中 0px/-96px、右 +102px/-72px）。
- 未读通知角标（“3”）呈现持续柔和的同心珊瑚红脉冲波纹（2.2s ease-out infinite），点击消息标签时触发利落缩放消失动画。
- 浅色/深色底栏主题切换在 260ms cubic-bezier(0.22, 1, 0.36, 1) 内平滑交叉淡入表面底色、细描边与图标墨色。
- 开启 prefers-reduced-motion: reduce 时，所有弹簧动画与脉冲循环均平滑退化为利落的即时状态切换。

## 品牌语气
利落、富有触感、精密工程化的磨砂日光工作室质感。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/mobile-morphing-bottom-tab-bar · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
