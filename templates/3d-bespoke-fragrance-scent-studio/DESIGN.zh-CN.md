---
name: "3D 定制香氛调香工作室"
name_en: "3D Bespoke Fragrance Scent Studio"
colors:
  velvet_aubergine_obsidian: "#100B12"
  atelier_plum_slate: "#1A131E"
  warm_silk_ivory: "#F7F1E5"
  smoked_amber_gold: "#E5A93C"
  botanical_rose_copper: "#D96B52"
  muted_cashmere: "#9F93A6"
  atelier_hairline: "#2E2335"
typography:
  maison_wordmark_bottle_label_scent_titles: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  clean_botanical_note_selectors_descriptions: { family: "Inter", weights: [400, 500] }
  batch_codes_concentration_ml_volume_longevity_hours: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "富有仪式感的全视口 1440x900 桌面调香工作台（零垂直裁切与水平溢出）：顶部 54px 精致工坊导航栏、左侧沐浴在暖琥珀轮廓光中的宽阔 3D 玻璃瓶舞台（约 62% 宽度），右侧配沉静优雅的 430px 嗅觉调配与配方控制台。移动端（390x844）优雅适配，顶部展示醒目 3D 瓶身视口，下方为金字塔 / 瓶身 / 定制下单选项卡面板。"
radius: "高级香水屋精致比例：工作室舞台 16px、香调胶囊 10px、植物香材圆章 999px。"
---

# 3D 定制香氛调香工作室 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **丝绒茄紫黑曜石** `#100B12` — 主戏剧化奢华沙龙舞台画布
- **工坊梅子板岩** `#1A131E` — 悬浮嗅觉调配面板与配方卡表面
- **暖丝象牙白** `#F7F1E5` — 主衬线标题、瓶标羊皮纸与清晰正文
- **烟熏琥珀金** `#E5A93C` — 3D 精铣黄铜盖反光、液体高光、激活香材光环与主按钮
- **植物玫瑰铜** `#D96B52` — 中调强调色、嗅觉雷达填充色与暖调轮廓光晕
- **柔雾羊绒灰** `#9F93A6` — 次级植物产地说明与配方占比数值
- **工坊细线** `#2E2335` — 细腻 1px 奢华分隔线与金字塔边框

## 字体排版
- **品牌字标、瓶身标签与香氛标题** — Cormorant Garamond（OFL），字重 500/600/700。请自托管字体文件。
- **清晰植物香材选择器与描述** — Inter（OFL），字重 400/500。请自托管字体文件。
- **批次编号、浓度百分比、毫升容量与留香时长** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：富有仪式感的全视口 1440x900 桌面调香工作台（零垂直裁切与水平溢出）：顶部 54px 精致工坊导航栏、左侧沐浴在暖琥珀轮廓光中的宽阔 3D 玻璃瓶舞台（约 62% 宽度），右侧配沉静优雅的 430px 嗅觉调配与配方控制台。移动端（390x844）优雅适配，顶部展示醒目 3D 瓶身视口，下方为金字塔 / 瓶身 / 定制下单选项卡面板。
- 圆角：高级香水屋精致比例：工作室舞台 16px、香调胶囊 10px、植物香材圆章 999px。

## 动效语言
- 环绕 3D 竖棱玻璃瓶的丝滑阻尼轨道旋转、轻盈悬浮的金色香雾微粒，以及可交互的「轻启黄铜盖」开关，令磁吸瓶盖缓缓升起并展露精加工喷头。
- 每次切换香材时，3D 内部香水液色平滑插值渐变，5 轴嗅觉雷达图 SVG 多边形实时流畅形变。
- 全面遵循 prefers-reduced-motion，开启时暂停香雾漂浮与待机缓转。

## 视觉与图像风格
100% 程序化 Three.js 竖棱水晶玻璃香水瓶、莹润着色香水液、滚花拉丝黄铜磁吸盖、瓶身正面实时自定义 CanvasTexture 羊皮纸标签、深色大理石展台倒影与 SVG 5 轴嗅觉雷达图。

## 品牌语气
仪式感、静谧奢华、植物学精准美学与温润杂志级格调。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-bespoke-fragrance-scent-studio · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
