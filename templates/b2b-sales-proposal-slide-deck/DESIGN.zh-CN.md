---
name: "B2B 销售提案幻灯片"
name_en: "B2B Sales Proposal Slide Deck"
colors:
  ivory_canvas: "#F8F7F4"
  slate_ink: "#0F172A"
  royal_cobalt: "#2563EB"
  emerald_outcome: "#10B981"
  warm_stone: "#E6E4DD"
  muted_slate: "#475569"
typography:
  display_serif_headings: { family: "Fraunces", weights: [600, 700] }
  ui_and_body_copy: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  metrics_codes_and_slide_counters: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "桌面端采用居中 16:9 演示舞台（最大宽度 1320px，内部水平留白 48px / 垂直留白 40px），在底部 56px 演示控制栏上方保持克制留白。移动端（<768px）切换为全宽可滚动幻灯片卡片，内边距 20px，采用单列堆叠布局。"
radius: "指标与方案卡片 12px，架构节点与按钮 8px，状态胶囊标签 999px。"
---

# B2B 销售提案幻灯片 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **象牙画布** `#F8F7F4` — 主幻灯片背景与舞台底色
- **板岩墨黑** `#0F172A` — 主标题、正文文字及深色高管对比卡片背景
- **皇家钴蓝** `#2563EB` — 主强调色、激活状态的架构连线、交互控件及封面视觉锚点
- **祖母绿收益** `#10B981` — ROI 收益、SLA 承诺、正向增幅及认证徽章
- **暖石浅灰** `#E6E4DD` — 极细边框、卡片分割线及网格轨道
- **沉静岩灰** `#475569` — 次级说明文字、坐标轴标签及元数据

## 字体排版
- **展示衬线标题** — Fraunces（OFL），字重 600/700。请自托管字体文件。
- **UI 与正文字体** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **指标数据、代码与页码计数器** — IBM Plex Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：桌面端采用居中 16:9 演示舞台（最大宽度 1320px，内部水平留白 48px / 垂直留白 40px），在底部 56px 演示控制栏上方保持克制留白。移动端（<768px）切换为全宽可滚动幻灯片卡片，内边距 20px，采用单列堆叠布局。
- 圆角：指标与方案卡片 12px，架构节点与按钮 8px，状态胶囊标签 999px。

## 动效语言
- 切页时采用利落的水平交叉平移过渡（220ms cubic-bezier(0.22, 1, 0.36, 1)），在 prefers-reduced-motion 模式下自动关闭。
- 查看架构节点时，沿激活连接线呈现 SVG 数据流脉冲动画。
- 拖动 ROI 计算器滑块时，各项财务读数平滑过渡更新。
- 所有幻灯片内容默认即刻可见，无滚动裁剪陷阱。

## 视觉与图像风格
100% 代码绘制矢量视觉：架构管道图、SVG 柱状与回本曲线图、带实时交易摘要面板的几何封面图形，以及清晰利落的 Lucide 图标。不使用实拍照片或外部图片。

## 品牌语气
自信、理性分析、简明扼要、契合董事会汇报气质；以扎实的运营指标说话，杜绝夸大渲染与空泛热词。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/b2b-sales-proposal-slide-deck · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
