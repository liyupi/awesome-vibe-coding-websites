---
name: "自由职业者与创意机构客户门户"
name_en: "Freelancer Agency Client Portal"
colors:
  workspace_canvas: "#F8FAFC"
  card_surface: "#FFFFFF"
  deep_slate: "#0F172A"
  royal_blue: "#2563EB"
  emerald_signal: "#10B981"
  amber_status: "#F59E0B"
  muted_slate: "#64748B"
typography:
  section_headings_and_engagement_titles: { family: "Plus Jakarta Sans", weights: [600, 700] }
  workspace_ui_and_messages: { family: "Inter", weights: [400, 500, 600] }
  invoice_numbers_budgets_and_pin_indices: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "桌面端常驻 256px 左侧边栏（移动端 < 1024px 切换为滑出抽屉），右侧搭配 max-w-[1200px] 主工作区，内边距 24px–32px，卡片间距 20px。"
radius: "利落现代 SaaS 几何比例：卡片与审阅框 14px，按钮与导航胶囊 10px，状态徽章与图钉标记 9999px。"
---

# 自由职业者与创意机构客户门户 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **工作台浅灰底** `#F8FAFC` — 浅色模式外层画布背景（深色模式为 #090E17）
- **卡片纯白面** `#FFFFFF` — 主卡片、侧边栏与账单纸面（深色模式为 #111827）
- **深邃岩板黑** `#0F172A` — 浅色模式主标题、侧边栏品牌锚点与主正文色（深色模式为 #F1F5F9）
- **皇家信赖蓝** `#2563EB` — 主交互操作、当前导航胶囊、进度条填充与新增批注图钉
- **翡翠通过绿** `#10B981` — 已批准交付物、已支付账单徽章与已完成里程碑
- **琥珀待办黄** `#F59E0B` — 待审阅交付物、修改请求与即将到期账单徽章
- **柔和岩灰** `#64748B` — 次级标签、时间戳与元信息（深色模式为 #94A3B8）

## 字体排版
- **区块标题与项目名称** — Plus Jakarta Sans（OFL），字重 600/700。请自托管字体文件。
- **工作台界面与消息正文** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **账单编号、预算金额与图钉序号** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：桌面端常驻 256px 左侧边栏（移动端 < 1024px 切换为滑出抽屉），右侧搭配 max-w-[1200px] 主工作区，内边距 24px–32px，卡片间距 20px。
- 圆角：利落现代 SaaS 几何比例：卡片与审阅框 14px，按钮与导航胶囊 10px，状态徽章与图钉标记 9999px。

## 动效语言
- 平滑 180ms 标签页/视图切换过渡，以及点击画布放置新审阅标记时的图钉弹出缩放动效。
- 所有过渡动画均遵循 prefers-reduced-motion。

## 视觉与图像风格
丰富且高精度的代码绘制 UI 交付物样机（以 JSX/SVG 精细渲染的交互式网页线框板、品牌识别规范样张与响应式组件规格图），让客户可在画布任意位置点击落点批注，彻底杜绝外部图片破损。

## 品牌语气
清晰明了、可靠稳健、条理分明、从容冷静且具备专业客户交付质感。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/freelancer-agency-client-portal · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
