---
name: "3D 包装样机工作室"
name_en: "3D Packaging Mockup Studio"
colors:
  architectural_alabaster_canvas: "#F4F2ED"
  warm_technical_drafting_panel: "#FFFFFF"
  deep_graphite_ink: "#15171A"
  brushed_studio_brass: "#B48545"
  technical_cut_line_cyan: "#1E6F8C"
  crease_line_vermilion: "#C84B31"
  drafting_hairline_stone: "#DDD8CE"
typography:
  industrial_workstation_wordmark_section_headers_and_technical_titles: { family: "Space Grotesk", weights: [500, 600, 700] }
  inspector_labels_tooltips_spec_sheet_drawer_and_capability_notes: { family: "DM Sans", weights: [400, 500, 600] }
  millimeter_w_x_d_x_h_readouts_flat_blank_cm2_gsm_fold_and_unit_pricing: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "首屏通栏 100% 视口宽度的精密 CAD 工作站（桌面端为 56px 顶栏 + 自适应 3D/2D 画布 + 右侧固定 360px 参数检查栏；移动端干净堆叠 3D 视口与分页式检查栏），其下衔接最大宽度 1280px 的紧凑生产规格参考带。"
radius: "利落的 4px–6px 工业 CAD 倒角搭配 1px #DDD8CE 极细线——杜绝圆滚臃肿的气泡胶囊。"
---

# 3D 包装样机工作室 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **建筑雪花石画布** `#F4F2ED` — 主制图工作室舞台与页面底色
- **暖调技术制图面板** `#FFFFFF` — 属性检查栏卡片、工具栏表面与 2D 刀版画板
- **深石墨墨黑** `#15171A` — 主排版文字、激活按钮与黑曜石轮廓光棚拍背景
- **拉丝工作室黄铜** `#B48545` — 主烫金强调色、激活参数高亮与主导出操作按钮
- **技术模切青** `#1E6F8C` — 2D SVG 刀版实线模切线与 CAD 尺寸徽章
- **压痕折线朱红** `#C84B31` — 2D SVG 刀版虚线折痕/压痕线与 3mm 出血标注
- **制图极细石纹** `#DDD8CE` — 利落 1px 工作站面板分隔线与技术网格刻度

## 字体排版
- **工业工作站字标、区块标题与技术标头** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **检查栏标签、提示文案、规格单抽屉与工艺说明** — DM Sans（OFL），字重 400/500/600。请自托管字体文件。
- **毫米级 W x D x H 读数、展开面积 cm2、克重 GSM、折叠百分比与单件报价** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：首屏通栏 100% 视口宽度的精密 CAD 工作站（桌面端为 56px 顶栏 + 自适应 3D/2D 画布 + 右侧固定 360px 参数检查栏；移动端干净堆叠 3D 视口与分页式检查栏），其下衔接最大宽度 1280px 的紧凑生产规格参考带。
- 圆角：利落的 4px–6px 工业 CAD 倒角搭配 1px #DDD8CE 极细线——杜绝圆滚臃肿的气泡胶囊。

## 动效语言
- 平滑阻尼的 Three.js OrbitControls、「折叠 / 展开」滑块驱动的 0%–100% 连续铰链面板折叠运动学、流畅插值的机位预设切换，以及细腻缓慢的工作室转台自转（在开启 prefers-reduced-motion 或用户拖拽时自动暂停）。

## 视觉与图像风格
100% 程序化 WebGL Three.js 3D 包装建模，结合动态生成的 HTML5 CanvasTexture PBR 漫反射、微纤维纸板凹凸/粗糙度贴图、高光金属烫印遮罩、PMREM RoomEnvironment 棚拍反射、实时柔和地面接触阴影，以及同步的矢量 2D SVG 技术印刷刀版。零外部图库图片、零外部 GLTF 模型、零外部 HDRI。

## 品牌语气
精准、富于触感、建筑感、实用主义奢华——瑞士工业制图邂逅高工艺包装工作室。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-packaging-mockup-studio · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
