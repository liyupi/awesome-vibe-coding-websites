---
name: "武术道馆网站"
name_en: "Martial Arts Dojo Website"
colors:
  ink: "#14151A"
  ink_deep: "#0D0E12"
  crimson: "#C8102E"
  crimson_tint: "#F9E4E7"
  rice_paper: "#F5F1E8"
  white: "#FFFFFF"
  steel: "#5D5F66"
  hairline: "#E4DFD4"
  belt_white: "#FFFFFF"
typography:
  display_headlines_rank_names_prices: { family: "Big Shoulders Display", weights: [600, 700] }
  body_paragraphs_schedule_cells_forms: { family: "Figtree", weights: [400, 500, 600, 700] }
spacing: "区块间距桌面端 88px / 移动端 60px；区块标题位于代码绘制的绯红笔刷之上，配 13px 宽字距绯红眉标与 clamp(30px, 3.4vw, 48px) 的 Big Shoulders Display 700 标题；卡片内边距 24px，网格间距 20px。"
radius: "克制利落——卡片与芯片 4px，按钮 0px——方正棱角体现武道纪律；照片圆角 4px 配 1px 墨黑边框。"
---

# 武术道馆网站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **道场墨黑** `#14151A` — 首屏底色、深色区块、浅底标题
- **深渊玄墨** `#0D0E12` — 页脚底色与最深层级面板
- **绯红** `#C8102E` — 唯一强调色：CTA 按钮、色带路径描边、课表高亮
- **淡绯雾** `#F9E4E7` — 浅底高亮标签与提示面板
- **宣纸白** `#F5F1E8` — 页面主背景色
- **纯白** `#FFFFFF` — 宣纸底上的内容卡片
- **钢灰** `#5D5F66` — 浅底辅助文字；深底上使用 #9BA0AB
- **细线米灰** `#E4DFD4` — 细分割线与卡片边框
- **白带素白** `#FFFFFF` — 白带图形填充色（浅底上配描边）

## 字体排版
- **展示标题：大标题、色带名称、价格** — Big Shoulders Display（OFL），字重 600/700。请自托管字体文件。
- **正文：段落、课表单元格、表单** — Figtree（OFL），字重 400/500/600/700。请自托管字体文件。

## 间距与圆角
- 间距：区块间距桌面端 88px / 移动端 60px；区块标题位于代码绘制的绯红笔刷之上，配 13px 宽字距绯红眉标与 clamp(30px, 3.4vw, 48px) 的 Big Shoulders Display 700 标题；卡片内边距 24px，网格间距 20px。
- 圆角：克制利落——卡片与芯片 4px，按钮 0px——方正棱角体现武道纪律；照片圆角 4px 配 1px 墨黑边框。

## 动效语言
- 通过 useInView（once）实现淡入上浮显现（12px、450ms、50ms 交错）——干脆利落，不拖泥带水。
- 色带路径描边随区块滚动进度填充（useScroll + useTransform）；描边抵达各段位节点时对应卡片顺次淡入。
- 切换课表筛选条件时，单元格透明度在 150ms 内平滑过渡；体验课预约成功的对勾图标弹跳至 1.15×。
- 在 prefers-reduced-motion 下所有动效立即禁用（色带路径直接完整呈现）；除路径填充外不做视差，不劫持滚动，不自动播放媒体。

## 视觉与图像风格
同一组拍摄风格的深沉道场实景摄影：暖色聚光灯下身穿素白道服的学员背影宽景、列队整齐的少儿班、潜心对练的成人班、木架上悬挂的各色道带静物，以及两位身着素白道服的教练半身肖像——无面部特写、无徽章纹章、无可读文字。

## 品牌语气
沉静、谦逊、守礼的道馆口吻——句式简练、底气自持、毫无好勇斗狠之气。读起来就像一所把“克制”放在第一课的武道学校。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/martial-arts-dojo-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
