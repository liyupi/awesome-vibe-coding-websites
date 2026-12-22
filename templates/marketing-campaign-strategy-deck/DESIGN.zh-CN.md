---
name: "营销活动策略演示文稿"
name_en: "Marketing Campaign Strategy Deck"
colors:
  crisp_snow: "#FAFAFA"
  deep_ink: "#121214"
  vivid_coral: "#FF4D4F"
  sunshine_yellow: "#FACC15"
  light_graphite: "#E4E4E7"
  muted_zinc: "#52525B"
typography:
  bold_display_headings: { family: "Bricolage Grotesque", weights: [600, 700, 800] }
  body_copy_and_ui: { family: "Inter", weights: [400, 500, 600, 700] }
  budgets_ratios_and_slide_numbers: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "桌面端将每张 16:9 幻灯片整洁置于 100dvh 视口内（最大宽 1320px，内边距 44px），下方固定 56px 演示控制栏。移动端（<768px）平滑重排为单列卡片，触控目标 >=44px 且零水平溢出。"
radius: "画像与指标卡片 12px，切换按钮与甘特条 8px，渠道徽章 999px。"
---

# 营销活动策略演示文稿 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **净雪白** `#FAFAFA` — 主体明亮幻灯片画布底色
- **深墨黑** `#121214` — 展示标题、强对比卡片与正文主色
- **鲜活珊瑚红** `#FF4D4F` — 营销活力主强调色、激活情景柱状条与封面锚点
- **阳光黄** `#FACC15` — 高亮标记、里程碑色块与辅助标注标签（仅搭配 #121214 深墨文字以确保高对比度）
- **浅石墨灰** `#E4E4E7` — 利落 1px 边框与图表网格线
- **沉静锌灰** `#52525B` — 次级说明文字与元信息

## 字体排版
- **醒目展示标题** — Bricolage Grotesque（OFL），字重 600/700/800。请自托管字体文件。
- **正文与界面控件** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。
- **预算数字、比率与页码** — IBM Plex Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：桌面端将每张 16:9 幻灯片整洁置于 100dvh 视口内（最大宽 1320px，内边距 44px），下方固定 56px 演示控制栏。移动端（<768px）平滑重排为单列卡片，触控目标 >=44px 且零水平溢出。
- 圆角：画像与指标卡片 12px，切换按钮与甘特条 8px，渠道徽章 999px。

## 动效语言
- 利落的 200ms 幻灯片横移切页过渡，遵循 prefers-reduced-motion。
- 在均衡、投放驱动与自然流量三种预算情景之间切换时，SVG 柱状条宽度平滑过渡。
- 交互式用户画像标签高亮与上线就绪度清单进度动画。
- 所有幻灯片内容立即可见，无 clip-path 遮挡陷阱。

## 视觉与图像风格
大胆的代码绘制营销图形——封面几何硬件轮廓示意图、SVG 全链路漏斗图、动态 SVG 预算分配柱状图、8 周甘特排期视觉与 Lucide 图标，零外部照片。

## 品牌语气
犀利干练、富有活力、指标扎实、深谙消费洞察且结构清晰。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/marketing-campaign-strategy-deck · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
