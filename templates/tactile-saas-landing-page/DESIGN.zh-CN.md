---
name: "触感 SaaS 落地页"
name_en: "Tactile SaaS Landing Page"
colors:
  porcelain_canvas: "#F9F8F6"
  pure_surface: "#FFFFFF"
  obsidian_canvas: "#111214"
  obsidian_card: "#1A1C20"
  electric_cobalt: "#2563EB"
  coral_pop: "#FF5A36"
  ink_primary: "#111214"
  slate_muted: "#52525B"
typography:
  display_headings: { family: "Plus Jakarta Sans", weights: [600, 700, 800] }
  body_copy: { family: "Inter", weights: [400, 500, 600] }
  telemetry_metrics_and_code: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "1160px 居中容器内保持宽裕的垂直节奏（桌面端区块间距 88px–120px，移动端 56px），左右内边距 24px，搭配利落 1px 边框（浅色 #E4E4E7 / 深色 #27272A）。"
radius: "柔和触感几何：展示托盘与卡片 24px，灵动岛导航胶囊、音效开关与控制按钮 9999px，内部交互模块 14px。"
---

# 触感 SaaS 落地页 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **瓷白画布** `#F9F8F6` — 浅色模式页面主背景
- **纯白表面** `#FFFFFF` — 浅色模式卡片、悬浮灵动岛与交互托盘底色
- **黑曜画布** `#111214` — 深色模式页面背景与浅色模式主按钮填充色
- **黑曜卡片** `#1A1C20` — 深色模式抬升卡片与灵动岛表面
- **电光钴蓝** `#2563EB` — 主强调色，用于激活弹簧、滑块、焦点环与工作流徽章
- **跃动珊瑚橙** `#FF5A36` — 次级动态强调色，用于实时脉冲圆点、拖拽高亮与首屏亮点标签
- **主墨黑** `#111214` — 浅色模式主文字色（深色模式主文字为 #F4F4F5）
- **沉静板岩灰** `#52525B` — 浅色模式次级文字色（深色模式次级文字为 #A1A1AA）

## 字体排版
- **展示标题** — Plus Jakarta Sans（OFL），字重 600/700/800。请自托管字体文件。
- **正文文案** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **遥测数据、指标与代码** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：1160px 居中容器内保持宽裕的垂直节奏（桌面端区块间距 88px–120px，移动端 56px），左右内边距 24px，搭配利落 1px 边框（浅色 #E4E4E7 / 深色 #27272A）。
- 圆角：柔和触感几何：展示托盘与卡片 24px，灵动岛导航胶囊、音效开关与控制按钮 9999px，内部交互模块 14px。

## 动效语言
- 全部弹簧交互均通过 Motion 采用真实物理刚度/阻尼曲线（stiffness: 420, damping: 28, mass: 0.8），而非生硬线性过渡。
- 每个可按压按钮在按下（pointer down）时平滑缩放至 0.96，并在开启音效时发出细腻的合成点击声。
- 可形变灵动岛导航通过共享布局过渡顺滑向下展开，绝不挤压推移下方页面内容。
- 全面遵循 prefers-reduced-motion：开启减弱动态效果时关闭弹簧回弹、自动浮动与拖拽抛投惯性。

## 视觉与图像风格
100% 清晰代码绘制的交互式 UI 表面、弹簧曲线 SVG 图表、几何品牌徽标与触感微件预览——零图库照片或位图截图。

## 品牌语气
精准、灵动而克制、富有触感、自信精炼——杜绝空洞的企业官话。

---
灵感来源：Bencho-Inspired Tactile Micro-Interaction SaaS Landing Page — https://bencho.dev/
— VibeFather 原创提示词 · https://vibefather.ai/t/tactile-saas-landing-page · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
