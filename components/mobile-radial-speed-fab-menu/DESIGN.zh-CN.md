---
name: "移动端扇形展开悬浮操作菜单"
name_en: "Mobile Radial Speed FAB Menu"
rounded: "full"
colors:
  porcelain_daylight_canvas: "#F5F7FA"
  frosted_cloud_card: "#FFFFFF"
  crisp_mist_hairline: "#E2E8F0"
  deep_slate_ink: "#0F172A"
  cool_slate_secondary: "#64748B"
  luminous_cobalt_fab: "#4F46E5"
  fresh_mint_scan: "#10B981"
  playful_violet_voice: "#8B5CF6"
  sunlit_amber_note: "#F59E0B"
  vibrant_coral_camera: "#F43F5E"
typography:
  workspace_heading_floating_radial_labels_snippet_titles_buoyant_action_toast_and_drawer_controls: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  relative_snippet_timestamps_2m_ago_arc_angle_radius_telemetry_in_controls_and_tsx_css_code_viewer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "光学居中的纯净明亮零干扰展台（min-h-[100dvh] w-full bg-[#F5F7FA] flex items-center justify-center p-4 py-8 overflow-x-hidden），无外围顶栏、主视觉标题或可见页脚。独立日光磨砂移动端工作区卡片尺寸为 w-[min(392px,calc(100vw-32px))] h-[584px] max-h-[82dvh] relative overflow-hidden，内边距 22px，速记条目垂直间距 12px，60px 圆形主 FAB 锚定于 bottom-6 right-6，4 枚 50px 磨砂快捷气泡以 132px 半径舒展排列，在 390x844 移动端与 1440x900 桌面端均零重叠、零溢出。"
radius: "日光磨砂预览卡片 32px（rounded-[32px]），内部速记条目卡片 20px，主 FAB 与 4 枚径向气泡全圆（9999px），悬浮标签、轻盈操作提示条与右下角 Controls/Code 胶囊采用全胶囊圆角（9999px），向上弹层 18px。"
---

# 移动端扇形展开悬浮操作菜单 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **瓷白日光展台** `#F5F7FA` — 纯净明亮、零干扰的全视口展台底色，承托独立移动端组件
- **磨砂云白卡片** `#FFFFFF` — 悬浮半透明日光预览卡片表面（bg-white/88 backdrop-blur-2xl）与悬浮操作胶囊标签
- **浅雾建筑细边** `#E2E8F0` — 1px 建筑感卡片描边、柔和速记条目分隔线与磨砂胶囊轮廓
- **深岩板主墨色** `#0F172A` — 卡片主标题、扇形操作悬浮胶囊文字与高对比度 WCAG AAA 正文
- **清冷板岩次色** `#64748B` — 相对时间戳（「2m ago」）、卡片元信息与克制抽屉提示
- **亮钴蓝主按钮** `#4F46E5` — 旋转触感加号/关闭主 FAB 渐变核心（from-[#3B82F6] to-[#4F46E5]）与焦点光环
- **清新薄荷扫描** `#10B981` — 扫描气泡图标主题色与采集确认光点
- **灵动紫罗兰语音** `#8B5CF6` — 语音气泡图标主题色与迷你 SVG 声波指示条
- **暖阳琥珀笔记** `#F59E0B` — 笔记气泡图标主题色与速记分类胶囊
- **活力珊瑚相机** `#F43F5E` — 相机气泡图标主题色与灵动快门徽章

## 字体排版
- **工作区标题、扇形悬浮标签、速记标题、轻盈操作提示条与抽屉控件** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **相对时间戳（「2m ago」）、Controls 中的弧角/半径遥测读数与 TSX/CSS 代码检视器** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：光学居中的纯净明亮零干扰展台（min-h-[100dvh] w-full bg-[#F5F7FA] flex items-center justify-center p-4 py-8 overflow-x-hidden），无外围顶栏、主视觉标题或可见页脚。独立日光磨砂移动端工作区卡片尺寸为 w-[min(392px,calc(100vw-32px))] h-[584px] max-h-[82dvh] relative overflow-hidden，内边距 22px，速记条目垂直间距 12px，60px 圆形主 FAB 锚定于 bottom-6 right-6，4 枚 50px 磨砂快捷气泡以 132px 半径舒展排列，在 390x844 移动端与 1440x900 桌面端均零重叠、零溢出。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的日光磨砂玻璃几何、定制 [BRAND] 圆润鹅卵石几何 SVG 标识、轻盈虚线径向四分之一弧 SVG 轨道线、语音条目内的极简内联声波 SVG 微图形以及 Lucide 1.85px 细线图标——零外部图片链接。

## 形状与圆角
- 圆角规范：日光磨砂预览卡片 32px（rounded-[32px]），内部速记条目卡片 20px，主 FAB 与 4 枚径向气泡全圆（9999px），悬浮标签、轻盈操作提示条与右下角 Controls/Code 胶囊采用全胶囊圆角（9999px），向上弹层 18px。（规范档位：`full`）

## 动效语言
- 点击 60px 亮钴主 FAB 时，利落的 Plus 图标以弹性弹簧（stiffness: 420, damping: 24）旋转 45 度（rotate: 45），同时柔和淡入日光磨砂遮罩层（bg-[#F5F7FA]/58 backdrop-blur-[5px]）与精致虚线四分之一圆弧轨道导引线。
- 4 枚磨砂快捷操作气泡（[PRIMARY_ACTION]、语音、笔记、相机）从 FAB 圆心沿三角四分之一圆弧向量以 42ms 错峰顺势弹射展开，具备灵动过冲弹簧质感（灵动回弹模式 stiffness: 380, damping: 22，或干脆利落模式 stiffness: 540, damping: 32）。
- 每枚径向气泡旁的悬浮磨砂胶囊标签伴随淡入轻滑 6px 精准对齐，确保不与相邻标签或卡片边界碰撞。
- 点选任意快捷操作触发细腻轻弹反馈，将 4 枚气泡顺滑收回旋转中的主 FAB，同时以柔和入场动效在实时速记列表顶部新增对应真实条目，并浮起带交互式「撤销」按钮的磨砂确认提示条。
- 所有弹簧过冲、FAB 旋转、遮罩淡入与提示条浮现均遵循 prefers-reduced-motion: reduce，提供利落清晰的即时切换。

## 品牌语气
通透日光磨砂玻璃质感、灵动轻快的弹簧物理手感、纯净瓷白通透亮度、鲜活微点缀色彩与愉悦的微交互工艺。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/mobile-radial-speed-fab-menu · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
