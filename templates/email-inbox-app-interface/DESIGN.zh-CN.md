---
name: "邮件收件箱应用界面"
name_en: "Email Inbox App Interface"
colors:
  slate: "#0F172A"
  panel: "#1E293B"
  raised: "#273449"
  line: "#334155"
  text: "#F8FAFC"
  muted: "#94A3B8"
  accent: "#FF6B5A"
  white: "#FFFFFF"
  ink: "#1E293B"
  mist: "#E2E8F0"
  slatemuted: "#64748B"
typography:
  ui_everything_in_the_interface: { family: "Onest Variable", weights: [400, 500, 600, 700] }
  mono_timestamps_keyboard_hints_attachment_sizes: { family: "JetBrains Mono Variable", weights: [400, 500] }
spacing: "高信息密度：列表行高 56px（含摘要行时为 72px），侧栏条目 32px，窗格内边距 12px，4px 基准节奏；阅读窗格正文 15px、行高 1.6、最大宽度 640px。"
radius: "面板与写信器 12px；按钮 8px；标签胶囊与头像 rounded-full；输入框 8px。"
---

# 邮件收件箱应用界面 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **深岩底** `#0F172A` — 深色主题应用主背景
- **面板岩灰** `#1E293B` — 深色主题侧栏与顶栏；浅色主题主文字色
- **浮起面板** `#273449` — 深色主题悬停行、选中胶囊与写信器背景
- **分隔线灰** `#334155` — 深色主题边框与分割线
- **浅雪白** `#F8FAFC` — 深色主题正文文字
- **柔和灰** `#94A3B8` — 深色主题次要文字
- **暖珊瑚红** `#FF6B5A` — 暖珊瑚强调色：未读圆点与加粗未读提示、配岩灰文字的主按钮、选中标识与写信按钮
- **纯白** `#FFFFFF` — 浅色主题背景与按钮
- **墨岩色** `#1E293B` — 浅色主题正文；暖珊瑚色上的文字
- **雾灰线** `#E2E8F0` — 浅色主题边框
- **浅岩灰** `#64748B` — 浅色主题次要文字

## 字体排版
- **界面 / 全部常规文字** — Onest Variable（OFL），字重 400/500/600/700。请自托管字体文件。
- **等宽 / 时间戳、快捷键提示、附件大小** — JetBrains Mono Variable（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：高信息密度：列表行高 56px（含摘要行时为 72px），侧栏条目 32px，窗格内边距 12px，4px 基准节奏；阅读窗格正文 15px、行高 1.6、最大宽度 640px。
- 圆角：面板与写信器 12px；按钮 8px；标签胶囊与头像 rounded-full；输入框 8px。

## 动效语言
- 窗格切换 150ms 交叉淡入淡出；归档或删除时列表行 200ms 滑出。
- 写信器从 0.98 缩放并淡入打开（220ms）；轻提示（toast）200ms 上滑出现并在 3 秒后消失。
- 批量操作栏从工具栏下方 200ms 下滑展开；悬停态过渡 120ms。
- 稍后提醒与星标控件按下时缩放至 0.9 并回弹。
- prefers-reduced-motion：全部状态即时切换，无任何淡入淡出或滑动。

## 视觉与图像风格
无图片。不使用任何照片或插画：头像为根据发件人姓名生成底色的圆形，内嵌白色首字/首字母；图标均来自 lucide；首屏视觉完全由界面的高密度与精致质感撑起。

## 品牌语气
冷静、紧凑、克制中性。界面标签简短直白，预置邮件读起来就像真实的工作往来。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/email-inbox-app-interface · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
