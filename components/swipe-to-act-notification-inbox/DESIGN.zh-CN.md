---
name: "滑动操作通知收件箱"
name_en: "Swipe-to-Act Notification Inbox"
rounded: "full"
colors:
  crisp_porcelain_canvas: "#F7F8FA"
  frosted_alabaster_glass: "#FFFFFF"
  recessed_mist_rail: "#EEF1F6"
  specular_hairline_border: "#E2E6EE"
  deep_graphite_ink: "#111827"
  cool_pewter_secondary: "#5B6577"
  cobalt_unread_dot: "#2563EB"
  amber_archive_tray: "#D97706"
  warm_amber_wash: "#FEF3C7"
  emerald_mark_read_tray: "#059669"
  mint_emerald_wash: "#D1FAE5"
typography:
  popover_heading_segmented_tab_labels_drawer_headings: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  notification_headlines_excerpt_bodies_undo_banner_controls_ui: { family: "Inter", weights: [400, 500, 600] }
  live_unread_count_pill_relative_timestamps_2m_14m_mention_chips_tsx_code: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "全屏 100dvh 居中弹性画廊舞台，将一枚悬浮磨砂瓷白通知浮层正中置于充裕的 #F7F8FA 留白之中。桌面端宽 clamp(420px, 34vw, 480px)，顶栏内边距 18px，行内垂直 14px / 水平 16px 内边距，触控热区 >=44px，滑动行程延展至 132px；390x844 手机端宽 calc(100vw - 24px)、视口 0px 水平溢出；右下角控制胶囊固定于 16px 边距（bottom-4 right-4）。"
radius: "悬浮瓷白玻璃浮层外壳 22px 圆角配 1px 镜面细边与多层柔和瓷器投影；分段标签轨与撤销横幅 12px 圆角；激活标签滑块与悬停操作键 10px 圆角；未读计数胶囊、状态圆点、姓名缩写圆章与右下角控制胶囊均为 9999px 全圆角。"
---

# 滑动操作通知收件箱 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **清透瓷白舞台** `#F7F8FA` — 默认 100dvh 均匀纯色画廊舞台背景
- **磨砂雪花玻璃** `#FFFFFF` — 半透明悬浮通知浮层表面（配背景模糊）与激活分段标签滑块
- **凹槽雾灰轨道** `#EEF1F6` — 分段标签底槽、行悬停柔和表面与头像缩写底色
- **镜面高光细线** `#E2E6EE` — 1px 浮层外框玻璃边线、行分隔线与角落控制胶囊边框
- **深石墨主墨色** `#111827` — 浮层主标题、未读发件人姓名、激活标签文字与主文案（对比度 >15:1）
- **冷锡灰次级色** `#5B6577` — 已读通知摘要、相对时间戳与未激活标签文字（对比度 >5.7:1）
- **钴蓝未读圆点** `#2563EB` — 实时未读状态点、未读计数胶囊高亮与 @提及徽章强调色
- **琥珀归档动作** `#D97706` — 左滑显露的归档图标、文案与悬停归档强调色
- **暖琥珀操作槽** `#FEF3C7` — 左滑拉出时呈现的归档动作槽底色
- **翠绿已读动作** `#059669` — 右滑显露的标为已读图标、清扫高亮与复制成功确认态
- **薄荷翠绿底槽** `#D1FAE5` — 右滑拉出时呈现的标为已读动作槽底色

## 字体排版
- **浮层标题、分段标签文案与抽屉标题** — Plus Jakarta Sans（OFL），字重 500/600/700。请自托管字体文件。
- **通知主旨、摘要正文、撤销横幅与 Controls 界面** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **实时未读计数胶囊、相对时间戳（2m/14m）、@提及标签与 TSX 代码** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：全屏 100dvh 居中弹性画廊舞台，将一枚悬浮磨砂瓷白通知浮层正中置于充裕的 #F7F8FA 留白之中。桌面端宽 clamp(420px, 34vw, 480px)，顶栏内边距 18px，行内垂直 14px / 水平 16px 内边距，触控热区 >=44px，滑动行程延展至 132px；390x844 手机端宽 calc(100vw - 24px)、视口 0px 水平溢出；右下角控制胶囊固定于 16px 边距（bottom-4 right-4）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码磨砂瓷白玻璃层次、淡彩几何姓名缩写徽章、双向滑动操作槽与 Lucide 矢量图标——零位图图片、外部头像 URL 或外部字体。

## 形状与圆角
- 圆角规范：悬浮瓷白玻璃浮层外壳 22px 圆角配 1px 镜面细边与多层柔和瓷器投影；分段标签轨与撤销横幅 12px 圆角；激活标签滑块与悬停操作键 10px 圆角；未读计数胶囊、状态圆点、姓名缩写圆章与右下角控制胶囊均为 9999px 全圆角。（规范档位：`full`）

## 动效语言
- 指针拖拽/滑动物理：1:1 水平跟随配方向锁死区、超过 115px 施加橡皮筋阻尼、越过阈值时动作图标动态缩放（0.82 至 1.12），未达阈值松手时以 240ms cubic-bezier(0.22, 1, 0.36, 1) 弹性回弹。
- 归档折叠收起过渡：200ms 水平滑出紧接 240ms 平滑高度与透明度收缩，其余通知自然上移无跳动。
- 分段标签滑块滑移：220ms cubic-bezier(0.22, 1, 0.36, 1) 磨砂白胶囊在全部/未读/提及间顺滑移位。
- 全部标为已读波浪清扫：每行错开 55ms 依次掠过翠绿柔光波纹并淡出未读蓝点。
- 撤销横幅入场：卡片底部 200ms 上滑淡入配线性倒计时细线；遵循 prefers-reduced-motion: reduce 时干脆落位无弹性过冲。

## 品牌语气
清透瓷白极简主义、磨砂触感玻璃、轻羽弹簧物理与高信噪比工作区清晰度。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/swipe-to-act-notification-inbox · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
