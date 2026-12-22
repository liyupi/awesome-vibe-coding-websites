---
name: "工业制造公司网站"
name_en: "Industrial Manufacturing Company Website"
colors:
  machined_steel: "#3A4048"
  steel_deep: "#2C3138"
  electric_blue: "#1F6FFF"
  blue_tint: "#E9F1FE"
  hazard_yellow: "#FFC400"
  light_steel: "#F3F4F6"
  white: "#FFFFFF"
  ink: "#1B1F24"
  steel_text: "#566069"
  hairline: "#DFE3E8"
typography:
  display_and_body_headlines_paragraphs_controls: { family: "Archivo", weights: [500, 600, 700] }
  spec_numerals_tolerances_table_figures_prices: { family: "IBM Plex Mono", weights: [400, 500] }
spacing: "区块间距桌面端 88px / 移动端 60px；每个区块标题位于 4px 警示黄斜纹顶线下方，配 13px 舒展字距钢灰眉标与 clamp(28px, 3.2vw, 44px) 的 Archivo 700 标题；卡片内边距 24px、间距 20px；表格单元格内边距 12px。"
radius: "机加工倒角质感：卡片、筹码与表格 2px，按钮 0px——方正利落即是品牌辨识度；照片 4px。"
---

# 工业制造公司网站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **机加工钢灰** `#3A4048` — 首屏底色、深色区块与页眉
- **深钢灰** `#2C3138` — 页脚底色与最深层级面板
- **电光蓝** `#1F6FFF` — 主 CTA、链接、激活态与数据高亮
- **淡蓝底** `#E9F1FE` — 选中筹码与信息面板
- **警示黄** `#FFC400` — 仅用于细斜纹区块顶线与关键标签——绝不用于大面积填充
- **浅钢灰** `#F3F4F6` — 浅色区块底色
- **纯白** `#FFFFFF` — 卡片与面板
- **墨炭黑** `#1B1F24` — 浅色背景上的标题与正文
- **钢灰文字** `#566069` — 浅色背景次要文字；深色背景使用 #A6AFB8
- **细线灰** `#DFE3E8` — 细分割线、表格边框与蓝图网格

## 字体排版
- **展示与正文：标题、段落与控件** — Archivo（OFL），字重 500/600/700。请自托管字体文件。
- **参数数值：公差、表格数据与价格** — IBM Plex Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：区块间距桌面端 88px / 移动端 60px；每个区块标题位于 4px 警示黄斜纹顶线下方，配 13px 舒展字距钢灰眉标与 clamp(28px, 3.2vw, 44px) 的 Archivo 700 标题；卡片内边距 24px、间距 20px；表格单元格内边距 12px。
- 圆角：机加工倒角质感：卡片、筹码与表格 2px，按钮 0px——方正利落即是品牌辨识度；照片 4px。

## 动效语言
- 通过 useInView 触发一次性淡入上浮（12px，450ms，交错延迟 50ms）——干脆利落，不做弹跳。
- 估算器结果数值过渡 180ms；设备清单表格行以 40ms 间隔依次淡入。
- 附件上传筹码以 150ms 从 0.96 缩放弹出；警示黄斜纹保持静态。
- 在 prefers-reduced-motion 下立即禁用全部动画；无视差滚动、无滚动劫持、无自动播放媒体。

## 视觉与图像风格
同一组冷色调工业摄影：整洁的 CNC 车间内灰色机床沐浴在蓝色氛围光中、哑光钢板上的机加工零件微距照（铝合金液压阀块、钛合金关节壳体、不锈钢导轨）、一台通用五轴加工中心及三坐标测量机（CMM）检测实景——全片无人物、无正脸、无任何可读铭牌或商标标记。

## 品牌语气
车间实干派表达：短促的陈述句、处处见数据、零营销浮夸词。读起来宛如经验老道的报价工程师在工单间隙亲笔写就。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/industrial-manufacturing-company-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
