---
name: "证书奖状文凭生成器"
name_en: "Certificate Award Diploma Generator"
colors:
  studio_charcoal: "#14161A"
  panel_stone: "#1C1F26"
  ivory_vellum: "#FAF6EE"
  diploma_ink: "#1A1917"
  antique_gold: "#B89047"
  navy_folio: "#102136"
typography:
  recipient_display_name_diploma_title_academy_masthead: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  studio_controls_course_citations_signatory_titles: { family: "Plus Jakarta Sans", weights: [400, 500, 600] }
  credential_id_mda_8492_cohort_markers_png_specs: { family: "IBM Plex Mono", weights: [400, 500] }
spacing: "在 1440x900 桌面端采用全视口双栏工作室（左侧 360px 可滚动编辑器 + 右侧居中 1.414:1 横向文凭舞台）；在 390x844 移动端转为「上方文凭 / 下方控件」的堆叠布局。"
radius: "工作室按钮与控件采用 8px 圆角，证书纸张边缘保持利落挺括的 2px 档案纸切角。"
---

# 证书奖状文凭生成器 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **工作室炭黑** `#14161A` — 衬托明亮纸质文凭的深色工作室工具栏
- **面板岩灰** `#1C1F26` — 左侧紧凑编辑控件表面
- **象牙羊皮纸** `#FAF6EE` — 默认「经典象牙雕花」文凭纸底色
- **文凭墨黑** `#1A1917` — 浅色证书主题的主衬线排版墨色
- **古董烫金** `#B89047` — 压纹徽章印章、双线边框与烫金装饰
- **午夜海军蓝** `#102136` — 「午夜藏蓝烫金」备选证书主题底色

## 字体排版
- **获证者大标题姓名、文凭主标与学院刊头** — Cormorant Garamond（OFL），字重 500/600/700。请自托管字体文件。
- **工作室控件、课程嘉奖词与签发人头衔** — Plus Jakarta Sans（OFL），字重 400/500/600。请自托管字体文件。
- **证书编号（#MDA-8492）、期次标记与 PNG 规格参数** — IBM Plex Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：在 1440x900 桌面端采用全视口双栏工作室（左侧 360px 可滚动编辑器 + 右侧居中 1.414:1 横向文凭舞台）；在 390x844 移动端转为「上方文凭 / 下方控件」的堆叠布局。
- 圆角：工作室按钮与控件采用 8px 圆角，证书纸张边缘保持利落挺括的 2px 档案纸切角。

## 动效语言
- 在 4 套证书主题、印章纹章与批量结业学员名单之间切换时实现即时顺滑的视觉更新
- 导出 2x PNG 或保存预设时呈现清晰利落的确认反馈

## 视觉与图像风格
100% 矢量 SVG 与确定性 HTML5 Canvas 2D 渲染（精细几何双线/角花边框、扇贝边金属压纹印章、风格化 SVG/Canvas 手写签发人笔触）。零外部位图，确保 Canvas PNG 导出永不触发跨域污染。

## 品牌语气
隽永的典仪印刷工艺——克制优雅的字形排版、比例精妙的边框纹饰与干练利落的工作室控件。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/certificate-award-diploma-generator · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
