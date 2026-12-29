---
name: "浏览器标签推镜切换转场动效"
name_en: "Browser Tab Zoom Transition Motion"
rounded: "full"
colors:
  obsidian_slate_void: "#080B12"
  frosted_browser_shell: "#101624"
  bento_card_surface: "#161E31"
  glass_hairline_border: "#27334C"
  electric_indigo: "#6366F1"
  luminous_sky_cyan: "#38BDF8"
  signal_emerald: "#10B981"
  crisp_snow_ink: "#F8FAFC"
  muted_slate_ink: "#94A3B8"
typography:
  browser_tab_labels_dashboard_kpis_card_headings_controls_popover: { family: "Inter", weights: [400, 500, 600, 700] }
  morphing_url_address_bar_commit_hashes_latency_readouts_code_drawer: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "全出血 100vw x 100dvh 黑曜石板（#080B12）舞台，零页面滚动、零常驻顶栏/侧栏/底栏。1440x900 桌面端悬浮磨砂玻璃浏览器窗在 1.00x 下居中占据约 74% 宽 × 70% 高，1.18x 推镜时仍完整留于视口内零裁边；9:16 与 390x844 竖屏移动端自适应为利落竖版浏览器卡（推镜限制 <= 1.07x，标签 >= 12px，胶囊上方预留 >= 72px 安全净空）。右下角折叠悬浮胶囊距边缘 16px（高度 <= 40px）。"
radius: "悬浮浏览器外框采用 18px 利落圆角并配 1px 顶部高光棱；滑移激活标签胶囊与 URL 地址栏采用 10px 圆角；微缩 Bento 卡片采用 12px 圆角；状态徽章与右下角悬浮胶囊采用 999px 全胶囊圆角；控制/导出弹层采用 16px 圆角。"
---

# 浏览器标签推镜切换转场动效 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **黑曜石板深幕** `#080B12` — 全出血 100dvh 利落黑曜石板摄影棚背景，辅以柔和环境光晕
- **磨砂玻璃窗壳** `#101624` — 悬浮玻璃浏览器窗口主体、顶部标签栏以及精致悬浮投影
- **微缩 Bento 卡片面** `#161E31` — 锐利微缩仪表盘 KPI 磁贴、曲线卡片、工作流节点与发布列表行
- **玻璃发丝描边** `#27334C` — 精密 1px 磨砂浏览器外框、地址栏描边与微缩 Bento 卡片分割线
- **电光靛蓝** `#6366F1` — 标签 1（Analytics）激活指示强调色、平滑趋势曲线描边及控制弹层主高亮
- **澄澈天青蓝** `#38BDF8` — 标签 2（Automations）工作流连线、实时信号光点与激活标签光泽
- **信号翡翠绿** `#10B981` — 标签 3（Deployments）健康在线状态徽章、可用率标签与代码抽屉复制确认色
- **极净雪白** `#F8FAFC` — 高对比度激活标签文字、微缩仪表盘核心 KPI 数值与工作区标题
- **沉静石板灰** `#94A3B8` — 未激活标签文字、URL 域名前缀、坐标轴刻度与次级指标说明

## 字体排版
- **浏览器标签名、仪表盘 KPI、卡片标题与控制弹层** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。
- **动态变形 URL 地址栏、提交哈希、延迟读数与代码抽屉** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：全出血 100vw x 100dvh 黑曜石板（#080B12）舞台，零页面滚动、零常驻顶栏/侧栏/底栏。1440x900 桌面端悬浮磨砂玻璃浏览器窗在 1.00x 下居中占据约 74% 宽 × 70% 高，1.18x 推镜时仍完整留于视口内零裁边；9:16 与 390x844 竖屏移动端自适应为利落竖版浏览器卡（推镜限制 <= 1.07x，标签 >= 12px，胶囊上方预留 >= 72px 安全净空）。右下角折叠悬浮胶囊距边缘 16px（高度 <= 40px）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化高 DPI HTML5 Canvas 2D 黑曜石板（#080B12）悬浮磨砂玻璃 SaaS 浏览器窗口：自适应环境光晕、3 标签滑移指示胶囊、实时变形 URL 栏及三套深色微缩 Bento 仪表盘。零外部截图、零浏览器商标、零硬件轮廓。

## 形状与圆角
- 圆角规范：悬浮浏览器外框采用 18px 利落圆角并配 1px 顶部高光棱；滑移激活标签胶囊与 URL 地址栏采用 10px 圆角；微缩 Bento 卡片采用 12px 圆角；状态徽章与右下角悬浮胶囊采用 999px 全胶囊圆角；控制/导出弹层采用 16px 圆角。（规范档位：`full`）

## 动效语言
- 严格由流逝秒数 t 驱动的确定性 60fps 7.5 秒无缝循环（450 帧，支持 0.5x–2.0x 变速），经由 renderBrowserZoomFrame(ctx, w, h, t, config) 计算并对外暴露 window.__vfSeek(t)，运用解析弹簧曲线保证每帧 100% 可复现。
- 关键第 0 帧即刻丰满清晰（0.00s–1.55s）：悬浮磨砂玻璃浏览器窗口在 t = 0.00s 首帧即 1.00x 锐利居中，展示 3 枚标签、同步 URL 栏与完整 Analytics 微缩 Bento 仪表盘。
- 推镜拉近与切换 1 —— Analytics 至 Automations（1.55s–2.65s）：虚拟镜头由 1.00x 顺滑推近至 1.18x（移动端 <= 1.07x），激活标签胶囊弹性滑向 Automations，URL 精准过渡并弹性切入 3 节点工作流视图。
- Automations 停留与切换 2 —— Automations 至 Deployments（2.65s–5.20s）：天青光点沿连线流动后再次推镜至 1.18x，标签滑移至 Deployments，URL 过渡为 /deployments 并弹性切入绿色健康发布清单。
- Deployments 停留与无缝回环至 Analytics（5.20s–7.50s）：镜头平滑退回 1.00x，标签与 URL 复位至 Analytics 实现无缝回环；遵循 prefers-reduced-motion: reduce 时定格在 t = 0.00s。

## 品牌语气
极简高工艺现代 SaaS 产品演示质感——黑曜石板深邃氛围、纤细磨砂玻璃窗框、克制的电光靛蓝/天青/翡翠工作流强调色以及丝滑弹性触感物理。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/browser-tab-zoom-transition-motion · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
