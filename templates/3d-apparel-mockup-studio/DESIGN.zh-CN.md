---
name: "3D 服装样机工作室"
name_en: "3D Apparel Mockup Studio"
colors:
  gallery_concrete: "#F2F1ED"
  studio_paper: "#FFFFFF"
  garment_ink: "#111317"
  international_cobalt: "#1847FF"
  acid_chartreuse: "#C8FF2E"
  warm_ash: "#6B707B"
  studio_hairline: "#DDDAD2"
typography:
  editorial_streetwear_display_headings: { family: "Syne", weights: [600, 700] }
  clean_workspace_controls_labels: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  fabric_gsm_decal_x_y_scale_coordinates_wholesale_quote_numbers: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "利落的全视口 1440x900 桌面端工作室操作台（零垂直裁切与水平溢出）：顶部 52px 工作室顶栏、宽敞的 3D 转盘舞台（约占 66% 宽度）与右侧 400px 结构化定制控制台清晰并列。在 390x844 移动端优雅适配，顶部展示大尺寸 3D 服装视口，下方切换服装 / 图案 / 报价标签页。"
radius: "干练的现代工作室几何感：舞台视口 14px、控件 10px、成衣色卡胶囊 999px。"
---

# 3D 服装样机工作室 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **美术馆混凝土** `#F2F1ED` — 主日光影棚工作台画布底色
- **工作室白纸** `#FFFFFF` — 利落的检视器卡片、色卡抽屉与报价明细底色
- **成衣曜墨** `#111317` — 主展示标题、高对比度控件与深色胚衣选项
- **国际钴蓝** `#1847FF` — 主交互高亮、激活服装胶囊与导出主按钮
- **酸性黄绿** `#C8FF2E` — 潮流强调徽标、激活印花选框高亮与参数标注
- **暖调灰烬** `#6B707B` — 次级面料克重 GSM 说明、坐标与定价元数据
- **工作室细线** `#DDDAD2` — 1px 建筑分割线与控制面板边框

## 字体排版
- **潮流编辑展示级标题** — Syne（OFL），字重 600/700。请自托管字体文件。
- **清晰的工作区控件与标签** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **面料克重 GSM、印花 X/Y/缩放坐标与批量报价数字** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：利落的全视口 1440x900 桌面端工作室操作台（零垂直裁切与水平溢出）：顶部 52px 工作室顶栏、宽敞的 3D 转盘舞台（约占 66% 宽度）与右侧 400px 结构化定制控制台清晰并列。在 390x844 移动端优雅适配，顶部展示大尺寸 3D 服装视口，下方切换服装 / 图案 / 报价标签页。
- 圆角：干练的现代工作室几何感：舞台视口 14px、控件 10px、成衣色卡胶囊 999px。

## 动效语言
- 3D 服装支持平滑阻尼转盘旋转、顺手指针拖拽环绕，以及正面、3/4 英雄视角、后背印花与领口微距之间的平滑镜头飞行动画。
- 输入胸口文字、调节图案缩放/垂直偏移、切换油墨颜色或上传本地 Logo 时，3D CanvasTexture 瞬时实时重绘。
- 完整遵循 prefers-reduced-motion，在减弱动态模式下停用自动旋转并保留利落手动环绕。

## 视觉与图像风格
100% 程序化 Three.js 雕塑 3D 服装模型（带立体帽型、袋鼠兜、编织抽绳与罗纹袖口的重磅落肩连帽卫衣；厚领口罗纹重磅廓形 T 恤；弯檐六片立体棒球帽；带织带提手的宽底重磅帆布托特包），搭载程序化面料织纹法线/凹凸贴图与细腻影棚接触阴影。

## 品牌语气
潮流编辑感工作室、利落的瑞士工业级精准、富有材质触感、零多余噱头。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-apparel-mockup-studio · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
