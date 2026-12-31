---
name: "移动端滑动操作收件箱行组件"
name_en: "Mobile Swipeable Inbox Action Row"
rounded: "full"
colors:
  pure_studio_white: "#FFFFFF"
  warm_rag_paper: "#FAF8F4"
  pressed_linen_surface: "#FFFEFC"
  warm_sand_hairline: "#E6DFD3"
  espresso_charcoal_ink: "#1C1917"
  stone_graphite_muted: "#78716C"
  ochre_amber_pin: "#D97706"
  botanical_sage_archive: "#15803D"
  dusk_indigo_snooze: "#4F46E5"
  vermilion_delete: "#DC2626"
typography:
  inbox_title_sender_names_message_subjects_preview_snippets_action_reveal_labels_and_undo_toast: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  relative_timestamps_2m_14m_38m_1h_3h_message_counters_threshold_telemetry_and_copyable_tsx_css_code_viewer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "视觉居中的零杂讯纯白工作室舞台（min-h-[100dvh] w-full flex items-center justify-center p-4 py-8 overflow-x-hidden），无任何外部导航栏、营销大标题、侧边栏或可见页脚。独立暖纸收件箱堆栈宽 w-[min(412px,calc(100vw-32px))]，顶栏左右留白 16px，5 条 76px 高可滑消息行（内边距 14px，触控热区 >=44px），下方居中放置撤销提示胶囊，390x844 与 1440x900 视口严格 0px 横向溢出。"
radius: "28px 触感暖纸卡片外框（rounded-[28px]）、拖拽中前景消息行 16px 动态圆角、12px 圆角矩形暖双色发件人字母徽章、全圆角胶囊（9999px）筛选芯片与撤销提示条及右下角 Controls/Code 触发器，以及 18px 向上弹出浮层。"
---

# 移动端滑动操作收件箱行组件 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **纯净工作室白** `#FFFFFF` — 零杂讯全视口极简纯白工作室画布
- **暖棉纸外框** `#FAF8F4` — 独立触感收件箱堆栈外框、顶栏与浅暖底衬
- **压纹麻纸行面** `#FFFEFC` — 覆盖在操作底轨之上的独立可滑动前景消息卡片
- **暖砂细分隔线** `#E6DFD3` — 1px 外框描边、精致行间分割线与浅色胶囊边框
- **浓缩炭黑主墨** `#1C1917` — 发件人姓名、收件箱标题、未读主题与撤销提示胶囊主体
- **石墨岩灰次墨** `#78716C` — 正文摘要预览、相对时间标注（'2m'、'14m'、'1h'）与手势提示图例
- **赭琥珀置顶色** `#D97706` — 右滑第一阈值（[STAGE1_RIGHT_LABEL]）底轨、置顶缎带徽章与未读圆点
- **植物鼠尾草归档绿** `#15803D` — 右滑第二阈值（[STAGE2_RIGHT_LABEL]）深滑底轨与完成徽章
- **暮蓝靛推迟色** `#4F46E5` — 左滑第一阈值（[STAGE1_LEFT_LABEL]）底轨与稍后计数胶囊
- **朱红删除警示色** `#DC2626` — 左滑第二阈值（删除）破坏性深滑底轨

## 字体排版
- **收件箱标题、发件人姓名、邮件主题、摘要预览、操作显现标签与撤销提示胶囊** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **相对时间（'2m'、'14m'、'38m'、'1h'、'3h'）、消息计数器、阈值遥测与可复制 TSX/CSS 代码视图** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：视觉居中的零杂讯纯白工作室舞台（min-h-[100dvh] w-full flex items-center justify-center p-4 py-8 overflow-x-hidden），无任何外部导航栏、营销大标题、侧边栏或可见页脚。独立暖纸收件箱堆栈宽 w-[min(412px,calc(100vw-32px))]，顶栏左右留白 16px，5 条 76px 高可滑消息行（内边距 14px，触控热区 >=44px），下方居中放置撤销提示胶囊，390x844 与 1440x900 视口严格 0px 横向溢出。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制暖纸编辑感界面，零外部图片请求。包含 [BRAND] 定制几何折纸信封徽标 SVG、暖双色圆角矩形发件人字母徽章、细腻纸缘顶部高光、锐利 Lucide 1.75px 描边图标以及清空收件箱状态的极简 SVG 植物印章。

## 形状与圆角
- 圆角规范：28px 触感暖纸卡片外框（rounded-[28px]）、拖拽中前景消息行 16px 动态圆角、12px 圆角矩形暖双色发件人字母徽章、全圆角胶囊（9999px）筛选芯片与撤销提示条及右下角 Controls/Code 触发器，以及 18px 向上弹出浮层。（规范档位：`full`）

## 动效语言
- 水平拖拽在 180px 内以 1:1 跟随指针，超出后施加平滑对数橡皮筋阻尼，同时为位移前景卡片边缘叠加柔和抬升阴影。
- 跨越第一阈值（默认 60px）时，显现的操作图标触发弹性过冲弹跳（scale 0.72 -> 1.28 -> 1.04）并伴随操作文字标签顺滑浮现。
- 跨越第二阈值（默认 148px）时，底轨色彩丝滑交叉淡变（右滑：赭琥珀 -> 鼠尾草绿；左滑：暮蓝靛 -> 朱红），触发二次卡点脉冲并伴随弹簧弹跳切换图标。
- 在移除阈值外松手时，前景消息行沿轴线干脆滑出（220ms cubic-bezier(0.22, 1, 0.36, 1)），随后执行 260ms 高度与间距折叠使剩余行平滑上移。
- 点击撤销后，消息行通过 280ms 高度展开与渐显弹簧精准回到原列表索引位置，同时收起悬浮撤销提示胶囊。
- 所有滑动弹簧、卡点弹跳、高度折叠与自动演示动作均遵循 prefers-reduced-motion: reduce，提供利落的即时状态更新。

## 品牌语气
极简触感暖纸信笺精密工艺——纯净白工作室舞台衬托细腻米白麻纹卡片、克制校准的语义操作色、沉实利落的弹簧力学与零视觉杂讯。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/mobile-swipeable-inbox-action-row · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
