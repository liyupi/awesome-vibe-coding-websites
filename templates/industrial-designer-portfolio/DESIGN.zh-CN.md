---
name: "工业设计师作品集"
name_en: "Industrial Designer Portfolio"
colors:
  concrete: "#E7E5E0"
  white: "#F7F6F3"
  graphite: "#2B2D31"
  graphitesoft: "#3A3D43"
  muted: "#55585F"
  orange: "#FF6B1A"
typography:
  display_headlines_and_wordmark: { family: "Big Shoulders Variable", weights: [600, 800] }
  body_ui: { family: "Spline Sans Variable", weights: [400, 500] }
  mono_dimensions_spec_labels_step_numbers: { family: "Spline Sans Mono", weights: [400, 500] }
spacing: "区块上下内边距桌面端 py-24、移动端 py-16；容器 max-w-[1200px] px-6；卡片内边距 p-6；遵循 8px 节奏。"
radius: "卡片与图片采用 2px 微圆角；色卡 4px；按钮为 2px 圆角的方正造型。"
---

# 工业设计师作品集 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **混凝土灰** `#E7E5E0` — 页面底色
- **暖纸白** `#F7F6F3` — 卡片与规格参数表
- **石墨深灰** `#2B2D31` — 主文本、首屏右侧面板、流程深色带与主按钮
- **柔石墨灰** `#3A3D43` — 石墨深灰底上的卡片
- **工业中灰** `#55585F` — 混凝土灰与暖纸白底上的次要文本（符合 AA 对比度）
- **安全橙** `#FF6B1A` — 唯一强调色：尺寸标注线、步骤编号、高亮元素、配石墨深灰文字的按钮；仅在石墨深灰底上作为文字颜色使用

## 字体排版
- **展示 / 标题与品牌字标** — Big Shoulders Variable（OFL），字重 600/800。请自托管字体文件。
- **正文 / 界面文字** — Spline Sans Variable（OFL），字重 400/500。请自托管字体文件。
- **等宽 / 尺寸、规格标签与步骤编号** — Spline Sans Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：区块上下内边距桌面端 py-24、移动端 py-16；容器 max-w-[1200px] px-6；卡片内边距 p-6；遵循 8px 节奏。
- 圆角：卡片与图片采用 2px 微圆角；色卡 4px；按钮为 2px 圆角的方正造型。

## 动效语言
- 滚动入场时各区块在 400ms 内向上淡入 20px，仅触发一次（Motion whileInView）；内容默认可见。
- 3D 旋转台每 8 秒匀速自转一圈，访客拖拽后停止自转；拖拽可自由旋转，滚轮或双指缩放受上下限约束；切换材质时 250ms 交叉淡变。
- 悬停作品卡片时，渲染图在框内放大至 1.03，「查看项目」链接在 200ms 内出现安全橙下划线。
- 在 prefers-reduced-motion 下，关闭自动旋转、滚动入场与悬停缩放；3D 旋转台仍响应手动拖拽。

## 视觉与图像风格
出自同一组棚拍的写实产品渲染图：无缝浅暖灰背景、一盏柔和的大型顶光、克制的接触阴影、85 mm 镜头透视，不含任何标志或文字标签。包含四张单品渲染图、一张合照以及一张工作台上的泡沫模型实拍。手绘草图与尺寸标注线均以代码绘制（SVG）。

## 品牌语气
精准而沉稳，如同写得极佳的规格说明书：交代尺寸、材质与取舍理由，摒弃浮夸的设计陈词滥调。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/industrial-designer-portfolio · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
