---
name: "互联网工作原理图解"
name_en: "How the Internet Works Explainer"
colors:
  ink: "#0A1222"
  panel: "#0F1A30"
  raised: "#15233F"
  grid: "#1F2E4D"
  hairline: "#2B3C61"
  fog: "#E6ECF7"
  haze: "#95A3BF"
  paper: "#F2ECDF"
  paper_ink: "#18202F"
  paper_muted: "#5A6274"
  paper_rule: "#DDD3C0"
  signal: "#34E2F2"
  amber: "#F4A93B"
  loss: "#FF6B81"
typography:
  display_hero_headline_64_68px_desktop_40_44px_mobile_weight_600_tracking_0_02em_scene_headlines_40_46px_desktop_30_36px_mobile_weight_600_wordmark_17px_weight_600_stage_labels_in_the_rail_12px_weight_500_uppercase_tracking_0_08em: { family: "Space Grotesk Variable (@fontsource-variable/space-grotesk)", weights: [500, 600, 700] }
  text_hero_deck_21_32px_weight_400_beat_paragraphs_19_30px_desktop_17_27px_mobile_weight_400_emphasis_weight_600_glossary_definitions_16_25px: { family: "Source Serif 4 Variable (@fontsource-variable/source-serif-4)", weights: [400, 600] }
  mono_ip_addresses_ports_headers_dns_records_kickers_03_across_the_network_hop_and_latency_labels_inside_svg_11_12px_the_round_trip_timer_15px_weight_600_tabular_figures_callout_blocks_14_22px: { family: "IBM Plex Mono (@fontsource/ibm-plex-mono)", weights: [400, 500, 600] }
spacing: "8px 基准单位。内容容器最大宽度 1280px，桌面端左右内边距 32px（移动端 16px）。场景上下内边距桌面端 120px、移动端 72px；阅读节拍之间桌面端间隔 60vh、移动端 40svh。卡片内边距 20-30px；图解内部标注与画布边缘至少保留 24px 间距。"
radius: "图解面板 20px，首屏视觉卡片与总结回放面板 24px，阅读卡片 16px（移动端 14px），等宽注释块与输入框 10px，词汇表卡片 14px，按钮、标签芯片与计时器胶囊 999px，数据包小方块 3px，响应数据包瓷砖 4px。"
---

# 互联网工作原理图解 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **深海墨蓝 ink** `#0A1222` — 页面主背景（深海军蓝）以及 88% 不透明度的顶栏背景
- **面板夜蓝 panel** `#0F1A30` — 图解面板与首屏视觉卡片底色
- **浮层靛蓝 raised** `#15233F` — 图解内部抬升表面：笔记本顶盖、服务器机架单元、节点填充、控件栏
- **点阵深蓝 grid** `#1F2E4D` — 点阵背景、抽象陆地点阵、未激活链路
- **细线钢蓝 hairline** `#2B3C61` — 面板、标签与轨道分隔的 1px 边框
- **雾白 fog** `#E6ECF7` — 深蓝底上的主文字（标题、首屏、词汇表标题）
- **浅灰蓝 haze** `#95A3BF` — 深蓝底上的次要文字与等宽标签
- **宣纸米白 paper** `#F2ECDF` — 阅读节拍卡片与词汇表卡片底色
- **纸面深墨 paper-ink** `#18202F` — 纸面卡片上的正文文字
- **纸面淡灰 paper-muted** `#5A6274` — 纸面上的眉标、图注与脚注
- **纸面细线 paper-rule** `#DDD3C0` — 纸面上的分隔线与等宽注释块边框；注释块填充 #E9E1D0
- **信号青 signal** `#34E2F2` — 唯一信号强调色：数据包、激活路径、轨道当前阶段、焦点环、主按钮（按钮文字用 ink）
- **琥珀金 amber** `#F4A93B` — 握手与加密锁状态：TCP 箭头、TLS 消息、证书卡片、安全锁徽标、缓存命中标签
- **丢包红 loss** `#FF6B81` — 仅用于丢失数据包、失败查询与重传标签

## 字体排版
- **展示字体：首屏主标题桌面 64/68px、移动端 40/44px、字重 600、字距 -0.02em；场景标题桌面 40/46px、移动端 30/36px、字重 600；字标 17px 字重 600；轨道阶段标签 12px 字重 500 大写字距 0.08em** — Space Grotesk Variable (@fontsource-variable/space-grotesk)（OFL），字重 500/600/700。请自托管字体文件。
- **正文字体：首屏导语 21/32px 字重 400；节拍段落桌面 19/30px、移动端 17/27px、字重 400；强调字重 600；词汇表释义 16/25px** — Source Serif 4 Variable (@fontsource-variable/source-serif-4)（OFL），字重 400/600。请自托管字体文件。
- **等宽字体：IP 地址、端口、HTTP 头部、DNS 记录、眉标（「03 · 穿越网络」）、SVG 内跳点与延迟标签（11-12px）、往返计时器（15px 字重 600，等宽数字）、注释块 14/22px** — IBM Plex Mono (@fontsource/ibm-plex-mono)（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：8px 基准单位。内容容器最大宽度 1280px，桌面端左右内边距 32px（移动端 16px）。场景上下内边距桌面端 120px、移动端 72px；阅读节拍之间桌面端间隔 60vh、移动端 40svh。卡片内边距 20-30px；图解内部标注与画布边缘至少保留 24px 间距。
- 圆角：图解面板 20px，首屏视觉卡片与总结回放面板 24px，阅读卡片 16px（移动端 14px），等宽注释块与输入框 10px，词汇表卡片 14px，按钮、标签芯片与计时器胶囊 999px，数据包小方块 3px，响应数据包瓷砖 4px。

## 动效语言
- 场景结构使用 CSS position: sticky 吸顶图解（非 GSAP pin），GSAP ScrollTrigger 仅用于检测激活节拍。每张节拍卡配一个 ScrollTrigger（start 'top 65%'、end 'bottom 65%'，onToggle 在 isActive 时更新节拍索引 0-2）。节拍变化触发 0.7s 'power3.inOut' GSAP 时间轴（overwrite 'auto'）从当前态过渡至目标态，向上回滚时平滑可逆。
- 节拍卡片：未激活态 opacity 0.45；激活态 0.4s 'power2.out' 升至 opacity 1 并由 y 12px 移至 0。
- 数据包：12×12px signal 色圆角方块（rx 3），顶三分之一处带 3px ink 横纹（包头），由 GSAP 对代理 {t: 0 → 1} 补间并调用 path.getPointAtLength(t * length) 沿 SVG 路径运动；节点间匀速（ease 'none'），每个路由器停顿 0.12s 且外环脉冲（scale 1 → 1.6、opacity 0.8 → 0，0.5s）。
- 虚线轨迹：激活链路为 1.5px signal 路径配 stroke-dasharray '3 6'，由第二条遮罩路径将 stroke-dashoffset 从总长同步补间至 0 随数据包展开；展开后虚线持续漂移（stroke-dashoffset 每秒 -18 匀速无限循环）。
- 顶栏往返计时器通过 GSAP 在 0.6s 'power2.out' 内上下滚动计数至新里程碑并取整毫秒；轨道激活数据包圆点 0.5s 'power3.inOut' 在站点间滑移。
- 首屏：加载时眉标、标题、导语与按钮依次上浮 16px 淡入（错峰 0.08s，各 0.6s）；笔记本地址栏 URL 以每字符 32ms 逐字键入，配 2px signal 闪烁光标（steps(1) 1s）；首屏数据包每 3.2s 沿路径无限循环。
- 安全锁：TLS 锁由 SVG 绘制，锁梁自 y -6px（开启态，绕右锁脚旋转 -18deg）以 0.5s 'back.out(2)' 闭合，徽标伴随一次琥珀金闪烁。
- 微交互：按钮与芯片悬停上浮 1px（150ms 过渡）；focus-visible 显示 2px signal 外框加 2px 偏移；分段控件 0.25s 滑移 raised 滑块至选中项下。
- prefers-reduced-motion：禁用打字、循环数据包、漂移虚线、补间与吸顶图解。各场景直接将图解终态以普通区块置于导言之后，节拍以普通卡片跟随，全部控件保持可用并 0s 即时更新。

## 视觉与图像风格
无照片、无位图。全部视觉均为代码绘制的内联 SVG：中立通用的笔记本（圆角顶盖、简约窗口栏配单一地址框，无 Logo、无交通灯按钮、无任何可辨识系统或浏览器特征）、通用服务器机架（堆叠机箱配 LED 点）、路由器节点（6px 圆点配 1.5px 环）、数学生成的抽象点阵陆地地图（重叠椭圆加正弦扰动边缘内的网格点，不描摹真实地理）、时序图、数据包瓷砖与笔记本屏上的简约模拟网页。统一 1.5px 描边与柔和圆角，严格限定上述色板。数据包始终为抽象圆角方块，绝不拟人化。Lucide 图标仅用于 UI 控件。

## 品牌语气
沉着、精准而友善，宛如一位出色的科普编辑：短句为主，克制地使用日常类比，精确数字以等宽字体呈现，不搞浮夸营销，也不拿读者开玩笑。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/how-the-internet-works-explainer · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
