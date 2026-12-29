---
name: "移动端纵向包裹物流追踪卡片"
name_en: "Mobile Step Vertical Parcel Tracker"
rounded: "full"
colors:
  studio_porcelain_canvas: "#F5F7FA"
  frosted_card_white: "#FFFFFF"
  swiss_recessed_mist: "#EEF2F6"
  hairline_grid_steel: "#DFE5EE"
  obsidian_ink: "#0F172A"
  graphite_muted: "#64748B"
  transit_signal_blue: "#1D5CE5"
  courier_express_orange: "#F9571F"
  verified_arrival_emerald: "#0E9F6E"
typography:
  carrier_brand_header_status_headlines_and_checkpoint_milestone_titles: { family: "Plus Jakarta Sans Variable", weights: [500, 600, 700] }
  hub_descriptions_delivery_courier_telemetry_and_drawer_controls: { family: "Inter Variable", weights: [400, 500, 600] }
  tracking_number_code_live_eta_countdown_digits_relative_scan_durations_and_tsx_css_snippets: { family: "JetBrains Mono Variable", weights: [400, 500, 600, 700] }
spacing: "全视口居中零装饰明亮工作室舞台（390px 移动端为 min-h-[100dvh] w-full flex items-center justify-center px-4 py-6，1440px 桌面端为 p-8），严格 0px 水平溢出。独立磨砂瑞士卡片限宽 w-full max-w-[392px]，配利落 20px 外内边距、16px 纵向区块韵律，状态切换分段、运单号复制按钮与时间轴展开/收起栏均保证不小于 44px 触控高度。"
radius: "独立卡片 24px（rounded-[24px]），承运状态分段切换器全胶囊圆角（9999px），ETA 倒计时与运单复制胶囊全胶囊圆角（9999px），路线进度内凹框 16px（rounded-[16px]），悬浮复制轻提示全胶囊圆角（9999px），角落 Controls/Code 胶囊全胶囊圆角（9999px）。"
---

# 移动端纵向包裹物流追踪卡片 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **工作室瓷白底** `#F5F7FA` — 纯净明亮的零装饰工作室陈列画布，衬托磨砂瑞士风包裹卡片通透悬浮
- **磨砂卡片纯白** `#FFFFFF` — 抬升磨砂日光包裹卡片表面，配 1px 建筑感细描边与柔和日光投影
- **瑞士微凹雾灰** `#EEF2F6` — 内凹承运状态切换槽、路线进度条底轨与运单复制胶囊底色
- **精密细钢线** `#DFE5EE` — 1px 瑞士网格分隔线、纵向时间轴连接轨与利落卡片外描边
- **曜墨正文字** `#0F172A` — 核心节点标题、实时 ETA 数字、快递品牌标题与高对比度正文色
- **石墨静谧灰** `#64748B` — 次级相对扫描时长、分拨点副址、包裹重量说明与未激活选项
- **干线信号蓝** `#1D5CE5` — 运输中状态的路线进度填充、活跃枢纽脉动信标与瑞士遥测强调色
- **派送疾行橙** `#F9571F` — 派送中状态的标志性活跃枢纽信标、动态流光进度条与倒计时 ETA 胶囊高亮色
- **签收安心绿** `#0E9F6E` — 已签收状态信标、已完成节点勾选标与一键复制确认提示徽章色

## 字体排版
- **承运商品牌头、状态主标与物流里程碑节点名** — Plus Jakarta Sans Variable（OFL），字重 500/600/700。请自托管字体文件。
- **枢纽描述、派送员实时遥测与工具抽屉控件** — Inter Variable（OFL），字重 400/500/600。请自托管字体文件。
- **运单追踪号、实时 ETA 倒计时数字、相对扫描时长与 TSX/CSS 代码片段** — JetBrains Mono Variable（OFL），字重 400/500/600/700。请自托管字体文件。

## 间距与布局
- 间距系统：全视口居中零装饰明亮工作室舞台（390px 移动端为 min-h-[100dvh] w-full flex items-center justify-center px-4 py-6，1440px 桌面端为 p-8），严格 0px 水平溢出。独立磨砂瑞士卡片限宽 w-full max-w-[392px]，配利落 20px 外内边距、16px 纵向区块韵律，状态切换分段、运单号复制按钮与时间轴展开/收起栏均保证不小于 44px 触控高度。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的磨砂瑞士风矢量界面：为 [BRAND] 定制的极简几何弧线包裹 SVG 徽标、带枢纽刻度点与流光进度条及脉动活跃信标的精密 SVG 路线走廊、配勾选/信标 SVG 节点的纵向步进轨道，以及 Lucide React 图标。零位图、零外部链接。

## 形状与圆角
- 圆角规范：独立卡片 24px（rounded-[24px]），承运状态分段切换器全胶囊圆角（9999px），ETA 倒计时与运单复制胶囊全胶囊圆角（9999px），路线进度内凹框 16px（rounded-[16px]），悬浮复制轻提示全胶囊圆角（9999px），角落 Controls/Code 胶囊全胶囊圆角（9999px）。（规范档位：`full`）

## 动效语言
- 切换承运状态（运输中 / 派送中 / 已签收）时，磨砂激活胶囊经由 Motion 共享布局弹簧（stiffness 480、damping 34）丝滑滑动，同步在 380ms cubic-bezier(0.22, 1, 0.36, 1) 内插值过渡路线进度条宽度、移动活跃枢纽信标坐标并平滑切换主强调色
- 活跃枢纽信标在路线进度条实时前端与纵向时间轴当前节点旁同步发出清脆的双环同心雷达脉冲（1.8s 平滑缓出循环）
- 展开或收起纵向物流节点时间轴时，在 240ms 内平滑过渡高度并逐行错峰淡入节点透明度，零突兀跳动
- 轻点运单号时，复制图标在 1.8s 内平滑变形为签收绿勾选图标，并在卡片顶部边缘浮出利落轻提示胶囊（「已复制 [TRACKING_ID]」）
- 全部信标脉冲、路线扫光与弹簧过渡严格遵循 prefers-reduced-motion: reduce，在减弱动效偏好下呈现锐利静态光环与即时状态切换

## 品牌语气
磨砂日光通透感、瑞士平面编排美学、极简精密、高信任度物流遥测与利落触感弹簧动效。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/mobile-step-vertical-parcel-tracker · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
