---
name: "年度回顾故事卡片工作室"
name_en: "Annual Recap Story Card Studio"
colors:
  studio_obsidian: "#0D0F14"
  inspector_slate: "#161922"
  prism_magenta: "#EC4899"
  electric_cyan: "#06B6D4"
  acid_lime: "#C8FF2E"
  risograph_coral: "#FF5A36"
  cobalt_bauhaus: "#2563EB"
  studio_chalk: "#F8FAFC"
typography:
  monumental_recap_numbers_headlines: { family: "Bricolage Grotesque", weights: [500, 600, 700, 800] }
  studio_controls_card_captions: { family: "Inter", weights: [400, 500, 600, 700] }
  card_index_pills_percentages_pixel_dimensions: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "1440x900 桌面端采用均衡的工作室工作区布局：54px 顶部导出栏 + 390px 可滚动左侧编辑器 + 居中实时故事预览舞台（底部衔接 5 卡缩略胶片条）；390x844 移动端采用预览优先的利落纵向堆叠布局。"
radius: "精致的 16px 故事卡片圆角、8px 检查器输入框圆角与 999px 圆形主题色板。"
---

# 年度回顾故事卡片工作室 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **工作室曜黑** `#0D0F14` — 深色工作室画布背景，衬托色彩鲜明的故事卡片
- **检查器岩灰** `#161922` — 左侧配置面板与底部 5 卡故事胶片条
- **棱镜品红** `#EC4899` — 全息棱镜主题的主辉光强调色
- **电光青** `#06B6D4` — 全息棱镜辅助强调色与当前激活卡片描边环
- **酸性青柠** `#C8FF2E` — 酸性粗野主义主题背景强调色与导出 CTA 高对比色
- **孔版珊瑚红** `#FF5A36` — 暖调孔版印刷主题核心编辑颜料色
- **包豪斯钴蓝** `#2563EB` — 主导出 PNG 操作按钮与包豪斯主题视觉锚点
- **工作室粉白** `#F8FAFC` — 高对比度工作室标签与巨型展示数字

## 字体排版
- **巨型回顾数字与主标题** — Bricolage Grotesque（OFL），字重 500/600/700/800。请自托管字体文件。
- **工作室控件与卡片说明文字** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。
- **卡片编号胶囊、百分比与像素尺寸读数** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：1440x900 桌面端采用均衡的工作室工作区布局：54px 顶部导出栏 + 390px 可滚动左侧编辑器 + 居中实时故事预览舞台（底部衔接 5 卡缩略胶片条）；390x844 移动端采用预览优先的利落纵向堆叠布局。
- 圆角：精致的 16px 故事卡片圆角、8px 检查器输入框圆角与 999px 圆形主题色板。

## 动效语言
- 每次按键输入、点击主题色板或切换 9:16 与 1:1 比例时，预览区实现零延迟即时刷新
- 使用上/下页箭头或点击底部胶片缩略图在 5 张年度回顾故事卡片间切换时，呈现利落顺滑的滑动过渡

## 视觉与图像风格
100% 程序化生成的编辑级渐变、几何全息光环、排名柱状图、月度节律柱图、连续打卡奖章徽章以及原型人格图标，在 React 与 HTML5 Canvas 中保持完全一致的高清绘制。

## 品牌语气
高能量庆典编辑风——极具冲击力的色彩对比、锐利的巨型数字排版，彻底告别平庸的企业模板感。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/annual-recap-story-card-studio · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
