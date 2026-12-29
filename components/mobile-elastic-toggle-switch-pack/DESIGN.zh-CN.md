---
name: "移动端弹性拨动开关组件包"
name_en: "Mobile Elastic Toggle Switch Pack"
rounded: "full"
colors:
  studio_daylight_canvas: "#F5F7FA"
  frosted_porcelain_card: "#FFFFFF"
  glass_hairline_border: "#E2E8F0"
  recessed_switch_well: "#E9EEF5"
  obsidian_slate_ink: "#0F172A"
  muted_slate_copy: "#64748B"
  liquid_optical_cobalt: "#2563EB"
  sunlit_amber_gold: "#F59E0B"
  twilight_indigo: "#312E81"
  verified_sync_emerald: "#10B981"
typography:
  card_heading_preference_row_titles_and_drawer_headers: { family: "Plus Jakarta Sans Variable", weights: [500, 600, 700] }
  preference_subtitles_async_state_helper_copy_and_stage_controls: { family: "Inter Variable", weights: [400, 500, 600] }
  active_state_counters_latency_readouts_and_tsx_css_code_snippets: { family: "JetBrains Mono Variable", weights: [400, 500, 600] }
spacing: "全视口居中零装饰明亮工作室舞台（390px 移动端为 min-h-[100dvh] w-full flex items-center justify-center px-4 py-6，1440px 桌面端为 p-8），严格 0px 水平溢出。独立磨砂设置卡片限宽 w-full max-w-[396px]，配 20px 外内边距，内含 4 行高度均不小于 64px 的均衡偏好设置行，以 1px 发丝线分隔，每个开关与顶栏静音按钮均确保不小于 44px 无障碍触控热区。"
radius: "设置卡片 28px（rounded-[28px]），液态玻璃与异步开关轨为全胶囊圆角（9999px），机械定位轨为 12px 精工胶囊（rounded-[12px]）配 9px 滑块倒角，日/月胶囊全圆角（9999px），声效胶囊全圆角（9999px），右下角 Controls/Code 胶囊全圆角（9999px）。"
---

# 移动端弹性拨动开关组件包 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **工作室日光底** `#F5F7FA` — 纯净明亮的零装饰工作室画布，让磨砂玻璃设置卡片从容悬浮
- **磨砂瓷白卡面** `#FFFFFF` — 半透明抬升设置卡片表面（rgba(255,255,255,0.84) 配 backdrop-blur-xl）与顶部内折射高光倒角
- **玻璃细钢描边** `#E2E8F0` — 利落 1px 磨砂卡片外轮廓、行间发丝分隔线与机械轨内凹边框
- **微凹开关底槽** `#E9EEF5` — 未激活开关轨底色、精工定位槽凹陷面与柔和静音胶囊底色
- **曜墨石板字** `#0F172A` — 核心偏好标题、卡片主标、机械滑块内核与 WCAG AAA 高对比文字
- **静谧石板灰** `#64748B` — 行副标题、设备区域说明、异步状态读数与未激活标签
- **液态光学钴蓝** `#2563EB` — 折射液态玻璃胶囊激活态发光填充、通透高光渐变与主焦点环
- **日光琥珀金** `#F59E0B` — 日/月形变开关日光态轨道暖辉与放射状太阳核心图标填充
- **暮色深靛蓝** `#312E81` — 日/月形变开关月夜态深空底轨，点缀细腻闪烁星点
- **同步校验翡翠绿** `#10B981` — 异步加载旋转开关确认激活态及机械继电器状态指示灯

## 字体排版
- **卡片标题、偏好行名称与抽屉标题** — Plus Jakarta Sans Variable（OFL），字重 500/600/700。请自托管字体文件。
- **偏好副标题、异步状态辅助说明与舞台控件** — Inter Variable（OFL），字重 400/500/600。请自托管字体文件。
- **激活计数徽章、延迟数值读数与 TSX/CSS 代码片段** — JetBrains Mono Variable（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全视口居中零装饰明亮工作室舞台（390px 移动端为 min-h-[100dvh] w-full flex items-center justify-center px-4 py-6，1440px 桌面端为 p-8），严格 0px 水平溢出。独立磨砂设置卡片限宽 w-full max-w-[396px]，配 20px 外内边距，内含 4 行高度均不小于 64px 的均衡偏好设置行，以 1px 发丝线分隔，每个开关与顶栏静音按钮均确保不小于 44px 无障碍触控热区。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的磨砂玻璃矢量界面：定制几何 [BRAND] 徽标 SVG、多层 CSS 折射高光倒角与光学内边、定制 SVG 精工定位刻度轨、带微光星点的动态日/月星象 SVG、双弧异步 SVG 加载环以及 Lucide React 图标。零位图、零外部音频文件、零外部链接。

## 形状与圆角
- 圆角规范：设置卡片 28px（rounded-[28px]），液态玻璃与异步开关轨为全胶囊圆角（9999px），机械定位轨为 12px 精工胶囊（rounded-[12px]）配 9px 滑块倒角，日/月胶囊全圆角（9999px），声效胶囊全圆角（9999px），右下角 Controls/Code 胶囊全圆角（9999px）。（规范档位：`full`）

## 动效语言
- 按住任意开关时，滑块沿行进方向弹性拉伸 +5px，松手后以物理 Motion 弹簧过冲回弹（默认 Crisp：stiffness 520、damping 30、mass 0.85；Bouncy：stiffness 420、damping 19；Weighted：stiffness 320、damping 34）
- 液态玻璃胶囊滑块在轨道上滑动时，同步交叉淡化内层光学高光扫影与悬浮玻璃球体的半透明折射环阴影
- 机械定位轨滑块以 140ms 紧致回弹越过三道微雕内凹中线刻度，利落落入定位档位并点亮内嵌 5px 指示 LED
- 日/月图标形变开关将 SVG 图形平滑旋转 180deg，在 8 道光芒的太阳与雕塑感新月之间无缝变形，同时暮色深靛蓝轨道上渐显微光星点
- 异步加载旋转开关在配置的提交延迟期间（默认 780ms）锁定指针输入，将滑块内核收束为顺滑 360deg 旋转的双弧 SVG 加载环，随后弹性跃入确认状态并闪现利落勾选微动效
- 全部弹簧过冲、太阳光芒旋转、星点闪烁与加载循环均严格遵循 prefers-reduced-motion: reduce，降级为干净即时的状态切换

## 品牌语气
折射磨砂玻璃质感、日光建筑极简、精密机械触感、灵动弹性弹簧物理与轻盈克制的微交互声学工艺。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/mobile-elastic-toggle-switch-pack · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
