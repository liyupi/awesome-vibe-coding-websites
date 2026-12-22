---
name: "活动门票数字邀请函工作室"
name_en: "Event Ticket Digital Invite Studio"
colors:
  studio_workbench_charcoal: "#121418"
  inspector_carbon: "#1A1D24"
  gallery_cotton_stock_default_ticket: "#FAF7F0"
  signal_vermilion: "#E63946"
  electric_cobalt: "#2563EB"
  emerald_verified: "#10B981"
  hairline_border: "#272C36"
typography:
  tech_conference_ticket_headlines_and_studio_branding: { family: "Space Grotesk", weights: [600, 700] }
  editorial_wedding_invite_minimal_gallery_display_serif: { family: "Instrument Serif", weights: [400] }
  editor_labels_venue_details_and_attendee_metadata: { family: "Inter", weights: [400, 500, 600] }
  ticket_serial_sc_0842_gate_row_codes_barcode_digits_and_export_specs: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "1440x900 桌面端采用利落工作室工作台布局：顶部 52px 指令栏（品牌、横向票根/竖向吊牌切换、2x PNG 就绪胶囊、打印裁切页、朱砂红下载 PNG (2x) 主按钮）、左侧 360px 可滚动实时编辑栏，以及居中 3D 门票预览舞台与透视提示。390x844 移动端呈现单行紧凑顶栏 + 首屏全宽门票舞台 + 单行底部标签（「风格」「信息」「配色」「导出」）。"
radius: "富有实物触感的印刷物曲线：门票主体 18px 圆角配主副券间半圆形撕票缺口，工作室控件与风格卡片为 8px 圆角。"
---

# 活动门票数字邀请函工作室 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **工作室炭黑台面** `#121418` — 中性深色工作台背景，让 5 种票纸与烫印质感清晰跃然纸上
- **检查器碳灰** `#1A1D24` — 左侧实时编辑栏与顶部工具栏底色
- **画廊棉纸白（默认票面）** `#FAF7F0` — 默认极简画廊通行证票面材质——温润米白触感纸张，避开俗套黑底紫光
- **信号朱砂红** `#E63946` — 默认强调色卡、主行动按钮「导出 2x PNG」与票号烫印色
- **电光钴蓝** `#2563EB` — 可选强调色卡与建筑感门票标线色
- **核验祖母绿** `#10B981` — 实时「2x PNG 就绪」状态胶囊、二维码已核验印章与导出成功轻提示
- **细线边框灰** `#272C36` — 利落 1px 中性工作室分割线

## 字体排版
- **科技/峰会门票主标题与工作室品牌标识** — Space Grotesk（OFL），字重 600/700。请自托管字体文件。
- **编辑风婚礼请柬与极简画廊展示衬线标题** — Instrument Serif（OFL），字重 400。请自托管字体文件。
- **编辑器字段标签、场馆信息与嘉宾元数据** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **门票序列号（#SC-0842）、检票口/排座编码、条形码数字与导出规格** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：1440x900 桌面端采用利落工作室工作台布局：顶部 52px 指令栏（品牌、横向票根/竖向吊牌切换、2x PNG 就绪胶囊、打印裁切页、朱砂红下载 PNG (2x) 主按钮）、左侧 360px 可滚动实时编辑栏，以及居中 3D 门票预览舞台与透视提示。390x844 移动端呈现单行紧凑顶栏 + 首屏全宽门票舞台 + 单行底部标签（「风格」「信息」「配色」「导出」）。
- 圆角：富有实物触感的印刷物曲线：门票主体 18px 圆角配主副券间半圆形撕票缺口，工作室控件与风格卡片为 8px 圆角。

## 动效语言
- 平滑的 3D CSS 透视倾斜与跟随鼠标坐标掠过票面的斜向虹彩烫印高光（附翻转背面查看须知按钮；prefers-reduced-motion 下呈平整静态展示）。
- 在 5 套截然不同的门票艺术风格之间瞬间形态切换。

## 视觉与图像风格
丰富的程序化印刷物工艺细节：半圆形撕票齿孔缺口、精密微雕团花建筑防伪 SVG 线稿、触感烫印徽章印记、21x21 确定性 SVG 二维码矩阵、竖向线性条形码以及微妙纸张纤维肌理——零空洞空白区域。

## 品牌语气
纸本印刷物的温润匠心、利落的工作室精密度与恰如其分的庆典仪式感。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/event-ticket-digital-invite-studio · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
