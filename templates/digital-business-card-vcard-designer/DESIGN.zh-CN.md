---
name: "数字名片 Vcard 设计器"
name_en: "Digital Business Card Vcard Designer"
colors:
  desk_slate: "#F3F2EE"
  panel_pure: "#FFFFFF"
  obsidian_card: "#141518"
  brass_foil: "#C6A15B"
  ink_primary: "#111317"
  hairline_gray: "#E3E1DA"
typography:
  cardholder_name_monogram_studio_title: { family: "Space Grotesk", weights: [500, 600, 700] }
  editor_controls_card_role_copy: { family: "Plus Jakarta Sans", weights: [400, 500, 600] }
  phone_numbers_urls_vcard_preview_qr_telemetry: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "1440x900 桌面端首屏即呈全视口分栏工作台（左侧 370px 控制栏 + 右侧宽敞 3D 名片工作台），390x844 移动端以名片置顶纵向堆叠。"
radius: "实体名片质感圆角 14px，工作台输入框与按钮圆角 8px。"
---

# 数字名片 Vcard 设计器 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **案台石板灰** `#F3F2EE` — 温润画廊工作台底色
- **纯白面板** `#FFFFFF` — 利落的左侧控制栏与顶部操作工具条
- **黑曜石卡面** `#141518` — 默认哑光黑曜石名片底面
- **烫金黄铜** `#C6A15B` — 温润金属烫印强调色与激活光环
- **主墨黑** `#111317` — 主界面字体颜色
- **细丝浅灰** `#E3E1DA` — 精致 1px 面板分隔线

## 字体排版
- **持卡人姓名、字母徽标与工作室标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **编辑器控件与名片职位文案** — Plus Jakarta Sans（OFL），字重 400/500/600。请自托管字体文件。
- **电话号码、网址、vCard 源码预览与二维码参数信息** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：1440x900 桌面端首屏即呈全视口分栏工作台（左侧 370px 控制栏 + 右侧宽敞 3D 名片工作台），390x844 移动端以名片置顶纵向堆叠。
- 圆角：实体名片质感圆角 14px，工作台输入框与按钮圆角 8px。

## 动效语言
- 丝滑 3D Y 轴名片翻转（rotateY 180deg，启用 preserve-3d 与 backface-visibility），悬停时叠加细腻的指针倾斜光泽反光
- 黑曜石、拉丝钛金、瑞士棉纸与深松亚麻四种材质工艺之间实现即时交叉平滑切换

## 视觉与图像风格
100% 矢量图形与程序化 HTML5 Canvas 2D 绘制：逼真的触感纸纹/金属烫印渐变、实时生成的 SVG 二维码矩阵（纯 TypeScript 二维码编码器或确定性清晰 Reed-Solomon 矩阵）以及简洁几何字母徽标，零外部图片。

## 品牌语气
考究纸品文具与工业设计工艺感——干练的触感材质、锋利精准的字体排版、零冗余装饰。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/digital-business-card-vcard-designer · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
