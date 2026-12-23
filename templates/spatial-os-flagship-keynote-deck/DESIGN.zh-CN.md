---
name: "空间系统旗舰发布会演示文稿"
name_en: "Spatial OS Flagship Keynote Deck"
rounded: "full"
colors:
  obsidian_stage: "#06080D"
  titanium_panel: "#111622"
  quartz_white: "#F4F7FB"
  muted_silver: "#94A3B8"
  spectral_cyan: "#38BDF8"
  refractive_gold: "#F59E0B"
typography:
  display: { family: "Space Grotesk", weights: [500, 600, 700] }
  body: { family: "Inter", weights: [400, 500, 600] }
  mono: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "全出血 100dvh 16:9 演示画布，桌面端 48px / 移动端 20px 安全边距，搭配底部紧凑型悬浮演示控制栏。"
radius: "16px 遥测面板圆角，999px 胶囊控制按钮圆角。"
---

# 空间系统旗舰发布会演示文稿 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **曜石舞台** `#06080D` — 影院级发布会深黑背景画布
- **钛金面板** `#111622` — 悬浮遥测数据卡片与演讲者备注抽屉底色
- **石英纯白** `#F4F7FB` — 高对比度发布会主标题文字色
- **冷雾银灰** `#94A3B8` — 次级规格参数与幻灯片图注文字色
- **光谱青蓝** `#38BDF8` — 全息光学投影核心强调色
- **折射琥珀金** `#F59E0B` — 精密黄铜光圈与高亮指标强调色

## 字体排版
- **展示标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **正文内容** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **等宽数据** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：全出血 100dvh 16:9 演示画布，桌面端 48px / 移动端 20px 安全边距，搭配底部紧凑型悬浮演示控制栏。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 实时 Three.js 程序化生成的晶面棱镜与阳极氧化钛金属底座，辅以柔和影棚体积光晕；零外部图片依赖。

## 形状与圆角
- 圆角规范：16px 遥测面板圆角，999px 胶囊控制按钮圆角。（规范档位：`full`）

## 动效语言
- 跨全部 12 页幻灯片实现平滑 cubic-bezier 3D 相机环绕运镜、光环爆炸视图线性插值（lerp）与主光色彩渐变
- 错落式排版文字入场动效与利落的 280ms 幻灯片叠化切换

## 品牌语气
建筑级光子旗舰发布会美学：曜石深空底色、精密拉丝钛金属、流光折射青金色谱。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/spatial-os-flagship-keynote-deck · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
