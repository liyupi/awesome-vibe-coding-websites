---
name: "创意机构提案演示文稿"
name_en: "Creative Agency Pitch Deck"
colors:
  warm_alabaster: "#F4EFE6"
  charcoal_ink: "#161513"
  terracotta_clay: "#C85A32"
  olive_grove: "#4A5D4E"
  linen_rule: "#DED6C8"
  warm_stone: "#6B645B"
typography:
  oversized_editorial_serif_headlines: { family: "Instrument Serif", weights: [400] }
  grotesque_body_and_ui_controls: { family: "DM Sans", weights: [400, 500, 600, 700] }
  slide_indices_folio_codes_and_investment_figures: { family: "IBM Plex Mono", weights: [400, 500] }
spacing: "桌面端采用考究的 16:9 杂志图版（最大宽度 1320px），遵循不对称 12 列画册比例、利落 1px 亚麻细线以及底部 52px 页码栏上方的充裕留白。移动端（<768px）整洁纵向堆叠摄影与文字，满幅保留纵横比且零横向溢出。"
radius: "摄影画框与编辑表格采用 2px 至 6px 利落建筑倒角；仅紧凑交互切换胶囊使用 999px。"
---

# 创意机构提案演示文稿 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖雪花石白** `#F4EFE6` — 杂志主画布底色
- **炭墨黑** `#161513` — 展示衬线主标题、正文与深色编辑图版
- **赤陶红泥** `#C85A32` — 标志性编辑强调色、章节序号与激活态开关
- **橄榄林绿** `#4A5D4E` — 自然系辅色、工艺批注与选中服务范围徽章
- **亚麻细线** `#DED6C8` — 精致 1px 杂志分割细线与网格线
- **暖石灰** `#6B645B` — 图片图注、署名与柔和编辑元数据

## 字体排版
- **超大杂志衬线主标题** — Instrument Serif（OFL），字重 400。请自托管字体文件。
- **无衬线正文与界面控件** — DM Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **页码索引、版头编号与投资金额** — IBM Plex Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：桌面端采用考究的 16:9 杂志图版（最大宽度 1320px），遵循不对称 12 列画册比例、利落 1px 亚麻细线以及底部 52px 页码栏上方的充裕留白。移动端（<768px）整洁纵向堆叠摄影与文字，满幅保留纵横比且零横向溢出。
- 圆角：摄影画框与编辑表格采用 2px 至 6px 利落建筑倒角；仅紧凑交互切换胶囊使用 999px。

## 动效语言
- 克制的编辑部淡入微移翻页（260ms cubic-bezier(0.22, 1, 0.36, 1)），遵循 prefers-reduced-motion。
- 第 06、07、08 页切换「改版前 / 改版后」艺术指导时，视觉处理平滑交叉淡变。
- 投资档位卡与总览网格缩略图具备悬停聚焦微抬效果。
- 所有内容默认可见，无滚动裁切陷阱。

## 视觉与图像风格
六张同组暖日光建筑与精品酒店实拍风摄影，色调统一于暖雪花石、洞石、赤陶与橄榄绿，画面零文字、零标志且无清晰可辨识人脸。

## 品牌语气
有教养、笃定、具建筑感、富有触感且具体入微；摒弃广告公司套话。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/creative-agency-pitch-deck · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
