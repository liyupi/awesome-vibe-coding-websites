---
name: "3D 古典小提琴制琴解剖实验室"
name_en: "3D Classical Violin Luthier Anatomy Lab"
rounded: "full"
colors:
  archival_cremona_parchment: "#F6F0E4"
  linen_specimen_paper: "#EDE4D3"
  deep_walnut_ink: "#231A14"
  venetian_oil_varnish: "#8E2E1E"
  amber_resin_ochre: "#B87A2A"
  aged_ebony_charcoal: "#4A3C32"
  soundpost_spruce_sage: "#3A6856"
typography:
  museum_monograph_titles_workshop_wordmark_section_headers_certificate_calligraphy: { family: "Cormorant Garamond", weights: [400, 500, 600, 700] }
  interactive_bench_controls_editorial_luthier_prose_anatomy_descriptions: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  string_frequencies_hz_spruce_graduation_mm_chladni_eigenmodes_certificate_serials: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "舒展的博物馆专著比例：首屏 1320px 最大宽度双栏工作台（桌面端最小高度 760px，栏间距 24px），衔接 1200px 典藏区块，以 1px 深核桃细线分隔，桌面端上下内边距 88px，移动端 52px。"
radius: "古籍装帧与精密乐器公差：图表、表格与工作台证书采用 2px–4px 纸板边角，琴弦键与漆面色板采用 8px 微圆角，视图模式与机位切换采用 999px 极简胶囊。"
---

# 3D 古典小提琴制琴解剖实验室 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **克雷莫纳典藏暖纸** `#F6F0E4` — 主页面底色、温润博物馆陈列舞台与典藏编辑画布
- **亚麻标本纸** `#EDE4D3` — 抬升式声学工作台卡片、图表底槽与证书内框
- **深核桃油墨** `#231A14` — 主衬线标题、正文文字、清晰解剖线条与高对比度图表标注
- **威尼斯油性绯红漆** `#8E2E1E` — 标志性朱砂绯红漆面强调色、激活共振峰曲线与主行动按钮
- **琥珀树脂赭石** `#B87A2A` — 温润琥珀松香点缀、音柱高亮与证书黄铜细线边框
- **陈化乌木炭灰** `#4A3C32` — 次级工程注释、坐标轴刻度（>= 11px 全不透明）与表头文字
- **音柱云杉鼠尾草绿** `#3A6856` — 实时亥姆霍兹 A0 共鸣与琴弦激活指示、声学达标徽章

## 字体排版
- **博物馆专著标题、工坊字标、区块大标题与证书书法抬头** — Cormorant Garamond（OFL），字重 400/500/600/700。请自托管字体文件。
- **交互工作台控件、编辑式制琴说明正文与解剖注释** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **琴弦频率 Hz、云杉厚度 mm、克拉尼特征模态与证书编号** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：舒展的博物馆专著比例：首屏 1320px 最大宽度双栏工作台（桌面端最小高度 760px，栏间距 24px），衔接 1200px 典藏区块，以 1px 深核桃细线分隔，桌面端上下内边距 88px，移动端 52px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化 Three.js 3D 古典小提琴建模 + CanvasTexture 木纹油漆 PBR 贴图 + 程序化克拉尼节线画布 + 铜版画风内联 SVG 声学曲线与解剖图板，零外部图片或音频。精雕弧形云杉面板与精确 f 孔、双线镶嵌饰缘、对拼虎纹枫木背板、带角木与衬条的侧板框、不对称低音梁、立柱形音柱（anima）、螺旋蜗形琴头与四枚乌木弦轴、悬空乌木指板、镂空枫木琴码、乌木拉弦板与腮托以及四根真实粗细琴弦。

## 形状与圆角
- 圆角规范：古籍装帧与精密乐器公差：图表、表格与工作台证书采用 2px–4px 纸板边角，琴弦键与漆面色板采用 8px 微圆角，视图模式与机位切换采用 999px 极简胶囊。（规范档位：`full`）

## 动效语言
- 在「完整演奏态」「X 光透视剖面」（云杉面板平滑转为半透明琥珀玻璃显露低音梁、音柱与角木）与「爆炸分解图层」（各声学层沿垂直轴线展开）之间实现 0.75s 三次贝塞尔阻尼过渡。
- 拉奏或拨动 G3、D4、A4、E5 琴弦时触发 3D 实时横向弦振，并伴随琴码脚与 f 孔处的轻柔声波涟漪。
- 支持鼠标拖拽环绕、滚轮缩放与四组阻尼预设机位（正面工作台、音柱 X 光、精雕琴头、虎纹背板），可选轻缓展台自转。
- 切换模态或调节板厚时触发克拉尼沙粒收敛动画；严格遵循 prefers-reduced-motion，即时呈现静态节线并停用空闲自转。

## 品牌语气
博物馆专著图谱、温润典藏的意大利手工制琴美学与清澈声学科学——克制考究的编辑质感、清晰物理数据、零套话、零公历日期。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-classical-violin-luthier-anatomy-lab · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
