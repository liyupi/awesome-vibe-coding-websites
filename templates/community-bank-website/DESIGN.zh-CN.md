---
name: "社区银行网站"
name_en: "Community Bank Website"
colors:
  deep_evergreen: "#0F3D3E"
  evergreen_deeper: "#0A2C2D"
  brass_gold: "#C9A227"
  brass_tint: "#F6EFD8"
  paper_white: "#FBFAF6"
  white: "#FFFFFF"
  ink: "#1F2B2A"
  steel: "#5A6967"
  hairline: "#E3E1D7"
typography:
  display_headlines_rates_big_numbers: { family: "Lora", weights: [600, 700] }
  body_paragraphs_controls_table_cells: { family: "Public Sans", weights: [400, 500, 600, 700] }
spacing: "区块间距桌面端 96px / 移动端 64px；区块标题由 13px 宽字距黄铜眉标与 clamp(30px, 3.4vw, 46px) 的 Lora 700 标题组成；卡片内边距 28px，间距 24px；表格单元格上下内边距 12px。"
radius: "银行级的克制几何：卡片与标签 4px，表格 2px；仅摄影图片圆角为 6px。"
---

# 社区银行网站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **深常青绿（Deep evergreen）** `#0F3D3E` — 页头底色、深色区块背景、权威主色
- **极深常青（Evergreen deeper）** `#0A2C2D` — 页脚底色
- **黄铜金（Brass gold）** `#C9A227` — 强调色：利率数字、徽标细节、激活标签、行动按钮
- **浅黄铜底（Brass tint）** `#F6EFD8` — 提示高亮面板与说明条
- **纸张白（Paper white）** `#FBFAF6` — 页面主底色
- **纯白（White）** `#FFFFFF` — 卡片与工具面板
- **深墨绿（Ink）** `#1F2B2A` — 浅色背景上的标题与正文
- **钢青灰（Steel）** `#5A6967` — 次级说明文字；深色背景上用 #A9B8B5
- **浅米灰线（Hairline）** `#E3E1D7` — 细分割线与卡片边框

## 字体排版
- **展示字体：主标题、利率、大号数字** — Lora（OFL），字重 600/700。请自托管字体文件。
- **正文字体：段落、交互控件、表格单元格** — Public Sans（OFL），字重 400/500/600/700。请自托管字体文件。

## 间距与圆角
- 间距：区块间距桌面端 96px / 移动端 64px；区块标题由 13px 宽字距黄铜眉标与 clamp(30px, 3.4vw, 46px) 的 Lora 700 标题组成；卡片内边距 28px，间距 24px；表格单元格上下内边距 12px。
- 圆角：银行级的克制几何：卡片与标签 4px，表格 2px；仅摄影图片圆角为 6px。

## 动效语言
- 借助 useInView 执行一次性向上淡入（位移 14px，时长 550ms，错峰 70ms）。
- 贷款计算器与阶梯存单输出数值在变动时 200ms 缓动过渡；摊还图表路径以 250ms 动画重绘。
- 地图标记在区块入场时以 60ms 错峰轻弹 1.1× 一次；核心统计数字在 900ms 内完成递增计数。
- 开启 prefers-reduced-motion 后全部动效立即关闭；全站无视差滚动、无滚动劫持、无自动播放媒体。

## 视觉与图像风格
同一组拍摄风格的温润机构实景摄影：胡桃木与常青绿饰面配黄铜细节的银行大堂、柜台细节特写、小镇主街街景，以及两张棚拍银行高管肖像（虚构人物，素雅西装，柔和暖光）。画面中无清晰可读招牌、无真实银行商标、无客户近景特写。

## 品牌语气
平实、从容的资深银行家口吻——如同可靠的分行经理坐在办公桌对面为你娓娓道来各项数字。客观说明而非推销建议，自信沉稳而绝不浮躁。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/community-bank-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
