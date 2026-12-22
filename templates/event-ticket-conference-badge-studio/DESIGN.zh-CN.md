---
name: "活动门票会议胸牌工作室"
name_en: "Event Ticket Conference Badge Studio"
colors:
  darkroom_matte: "#101216"
  inspector_panel: "#181B22"
  swiss_card_white: "#FAF9F6"
  signal_vermilion: "#E63946"
  holographic_cyan: "#22D3EE"
  acid_pass_lime: "#C8FF2E"
  cobalt_track: "#2563EB"
  studio_chalk: "#F8FAFC"
typography:
  attendee_display_name_event_headline: { family: "Space Grotesk", weights: [500, 600, 700] }
  studio_controls_role_titles_back_schedule: { family: "Inter", weights: [400, 500, 600, 700] }
  pass_id_serials_gate_codes_barcode_captions: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "1440x900 桌面端呈现宽敞的创意工作室分屏：左侧 400px 可滚动检查器 + 中央充裕的暗房舞台悬展示带挂绳的实体胸牌卡片；390x844 移动端切换为预览优先的利落纵向堆叠。"
radius: "实体模切胸牌几何造型：16px 圆角厚卡纸通行证配顶部内凹横向冲孔挂绳槽、8px 检查器输入框以及 999px 等级胶囊。"
---

# 活动门票会议胸牌工作室 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暗房哑光黑** `#101216` — 令胸牌卡片脱颖而出的深色实体工作室桌面背景
- **检查器面板灰** `#181B22` — 左侧证件配置面板与顶部工作室工具栏
- **瑞士卡纸白** `#FAF9F6` — 默认瑞士网格印刷厚卡纸胸牌底色
- **信号朱红** `#E63946` — 主旨演讲嘉宾色带与默认瑞士网格主强调色
- **全息电光青** `#22D3EE` — 全息午夜箔主题强调色与激活选中外圈
- **酸性荧光青柠** `#C8FF2E` — 粗野主义酸性通行证主题高亮与 VIP 强调色
- **钴蓝赛道** `#2563EB` — 构建者等级徽章与「导出 2x PNG」主按钮
- **工作室粉笔白** `#F8FAFC` — 高对比度工作室界面标签文字

## 字体排版
- **参会者大号姓名与大会主标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **工作室控件、头衔职位与背面日程** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。
- **通行证序列号、闸机核验码与条码标注** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：1440x900 桌面端呈现宽敞的创意工作室分屏：左侧 400px 可滚动检查器 + 中央充裕的暗房舞台悬展示带挂绳的实体胸牌卡片；390x844 移动端切换为预览优先的利落纵向堆叠。
- 圆角：实体模切胸牌几何造型：16px 圆角厚卡纸通行证配顶部内凹横向冲孔挂绳槽、8px 检查器输入框以及 999px 等级胶囊。

## 动效语言
- 点击「翻转正/背面」时呈现丝滑的 CSS 3D 翻转过渡（rotateY 180deg，在 prefers-reduced-motion 下切换为即时切面）
- 鼠标悬停在「全息午夜箔」胸牌上时呈现细腻的交互式倾斜镭射光泽高光

## 视觉与图像风格
纯粹的实体印刷厚卡纸 CSS/SVG/Canvas 渲染，精细刻画模切挂绳槽、顶部编织卡扣挂带装饰、确定性程序化二维二维码矩阵、线性 Code-128 条形码，以及锐利的几何大会徽标。

## 品牌语气
刊物级印刷工坊——利落的瑞士网格排版、真实的挂绳实体感、零花哨干扰。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/event-ticket-conference-badge-studio · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
