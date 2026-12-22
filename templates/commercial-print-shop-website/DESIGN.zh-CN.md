---
name: "商业印刷店网站"
name_en: "Commercial Print Shop Website"
colors:
  paper: "#F9F9F7"
  black: "#161616"
  cyan: "#00AEEF"
  magenta: "#EC008C"
  yellow: "#FFF200"
  cyan_tint: "#E5F6FD"
  steel: "#5B5F63"
  hairline: "#E4E4E0"
typography:
  display_headlines_prices: { family: "Archivo Black", weights: [400] }
  body_paragraphs_controls_tables: { family: "IBM Plex Sans", weights: [400, 500, 600, 700] }
spacing: "区块纵向间距桌面端 88px / 移动端 60px；区块标题置于一条 CMYK 色条下方，由 13px 宽字距钢灰眉标与 clamp(26px, 3vw, 42px) 的 Archivo Black 标题组成；卡片内边距 24px，网格间距 20px。"
radius: "模切般利落的边角：卡片与标签芯片 2px，按钮 0px——精准套准般锐利；照片 2px 圆角并带 1px 炭黑边框。"
---

# 商业印刷店网站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **纸白** `#F9F9F7` — 页面底色
- **炭黑** `#161616` — 正文文字、页脚底色、结构线条
- **印刷青** `#00AEEF` — 四色工艺强调色 1：链接、尺寸标签、计算器高亮
- **印刷品红** `#EC008C` — 四色工艺强调色 2：主行动按钮、标签、套准错位阴影
- **印刷黄** `#FFF200` — 四色工艺强调色 3：仅用于黑底上的填充与标签——绝不用于白底小号文字
- **浅青底** `#E5F6FD` — 选中状态的标签芯片与高亮面板
- **钢灰** `#5B5F63` — 次要说明文字
- **细线灰** `#E4E4E0` — 细分割线与卡片边框

## 字体排版
- **展示标题：大标题、报价数字** — Archivo Black（OFL），字重 400。请自托管字体文件。
- **正文字体：段落、表单控件、数据表** — IBM Plex Sans（OFL），字重 400/500/600/700。请自托管字体文件。

## 间距与圆角
- 间距：区块纵向间距桌面端 88px / 移动端 60px；区块标题置于一条 CMYK 色条下方，由 13px 宽字距钢灰眉标与 clamp(26px, 3vw, 42px) 的 Archivo Black 标题组成；卡片内边距 24px，网格间距 20px。
- 圆角：模切般利落的边角：卡片与标签芯片 2px，按钮 0px——精准套准般锐利；照片 2px 圆角并带 1px 炭黑边框。

## 动效语言
- 通过 useInView 实现单次渐显上浮（位移 12px，450ms，错峰 50ms）——像印刷机般干脆利落。
- 报价数字变动时执行 150ms 数值补间；计算因子行重新计算时闪烁浅青底高亮；上传芯片以 0.96 缩放弹出。
- 半色调网点底纹与套印错位阴影保持静止；不闪烁、不滑动。
- 在 prefers-reduced-motion 下立即禁用全部动效；无视差滚动、无滚动劫持、无自动播放媒体。

## 视觉与图像风格
同一次实拍风格的油墨与纸张摄影：带 CMYK 墨辊的印刷机细节、成摞崭新纸张、扇形展开展现浓郁四色工艺的印张、印有抽象图案的模切贴纸整张，以及堆叠着骑马钉画册的装订车间一角——无人物出镜、无可辨识工单文字、无品牌标志。

## 品牌语气
印刷车间般的笃定自信——干脆利落、精准克制，带着一点沾满油墨的冷幽默。价格数字与截单时间陈述得如事实般确凿，因为它们本就如此。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/commercial-print-shop-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
