---
name: "桌面到移动端响应式变形动效"
name_en: "Desktop to Mobile Responsive Morph"
rounded: "full"
colors:
  obsidian_slate_stage: "#090C13"
  viewport_glass_shell: "#101624"
  bento_tile_surface: "#151D30"
  glass_hairline_border: "#26334D"
  electric_cobalt_primary: "#3B82F6"
  luminous_violet_accent: "#8B5CF6"
  mint_emerald_signal: "#10B981"
  warm_coral_highlight: "#F97316"
  studio_crisp_white: "#F8FAFC"
  slate_muted_ink: "#94A3B8"
typography:
  saas_bento_hero_kpis_workspace_app_brand: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  bento_card_labels_navigation_items_controls_ui: { family: "Inter", weights: [400, 500, 600] }
  live_tabular_pixel_width_ticker_1440px_768px_390px_code_drawer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全出血 100vw x 100dvh 黑曜石板（#090C13）舞台，零页面滚动、零常驻顶栏/侧栏/底栏。1440x900 桌面端悬浮视口在 1440px 态宽达约 82%，平滑收缩至 768px 态约 50%、390px 态约 28%；9:16 与 390x844 移动端动态缩放取景至约 90% 宽度，有效字号 >= 12px，并在悬浮胶囊上方预留 >= 72px 安全净空。右下角唯一折叠态悬浮操作胶囊距视口边缘 16px（高度 <= 40px）。"
radius: "外层视口圆角连续平滑插值：16px（Desktop 1440px）→ 22px（Tablet 768px）→ 28px（Mobile 390px）；内部 Bento 卡片采用 14px 圆角；像素宽度标尺胶囊、断点胶囊、增长徽标与右下角悬浮胶囊采用 999px 全胶囊圆角；控制/导出弹层采用 16px 圆角；配色色块、输入框与代码标签页采用 10px 圆角。"
---

# 桌面到移动端响应式变形动效 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **黑曜石板舞台** `#090C13` — 包裹响应式变形视口的全出血 100dvh 摄影棚纯暗底色
- **磨砂玻璃视壳** `#101624` — 带有微弱顶部镜面高光的悬浮抽象磨砂玻璃设备外框
- **便当卡片表面** `#151D30` — 内部抬升式 SaaS Bento 卡片（折线主卡、KPI 卡、分段条形卡、实时动态流）
- **玻璃细线描边** `#26334D` — 勾勒外层视口边框、Bento 卡片与像素游标卡尺的 1px 利落描边
- **电光钴蓝主色** `#3B82F6` — 主折线图曲线、当前桌面/平板/移动断点指示高亮及标尺刻度色
- **辉光紫罗兰点缀** `#8B5CF6` — 曲线面积次级渐变、径向占比环及交互激活微光
- **翡翠信号确认绿** `#10B981` — 实时增长徽标、活跃健康圆点与代码抽屉复制确认色
- **暖珊瑚高亮点缀** `#F97316` — 次级 Bento 柱条高亮及延迟转化呼应指示色
- **影棚锐白主字** `#F8FAFC` — 等宽像素宽度计数器（1440px）、核心 KPI 数值与应用工作区标题
- **静谧石板次墨** `#94A3B8` — 次级卡片标签、导航轨文案、栅格列数读数与坐标刻度

## 字体排版
- **SaaS Bento 核心指标与工作区应用品牌** — Plus Jakarta Sans（OFL），字重 500/600/700。请自托管字体文件。
- **Bento 卡片标签、导航项与控制面板界面** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **实时等宽像素宽度标尺（1440px / 768px / 390px）与代码抽屉** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全出血 100vw x 100dvh 黑曜石板（#090C13）舞台，零页面滚动、零常驻顶栏/侧栏/底栏。1440x900 桌面端悬浮视口在 1440px 态宽达约 82%，平滑收缩至 768px 态约 50%、390px 态约 28%；9:16 与 390x844 移动端动态缩放取景至约 90% 宽度，有效字号 >= 12px，并在悬浮胶囊上方预留 >= 72px 安全净空。右下角唯一折叠态悬浮操作胶囊距视口边缘 16px（高度 <= 40px）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化高 DPI HTML5 Canvas 2D 黑曜石板（#090C13）磨砂玻璃响应式 SaaS 视口：建筑微网格与游标卡尺细线、原创抽象磨砂玻璃外框、5 枚带发光折线与圆环进度的弹簧插值 Bento 卡片、自适应侧栏/底栏及等宽像素宽度标尺胶囊。零外部截图、零设备样机图、零硬件商标。

## 形状与圆角
- 圆角规范：外层视口圆角连续平滑插值：16px（Desktop 1440px）→ 22px（Tablet 768px）→ 28px（Mobile 390px）；内部 Bento 卡片采用 14px 圆角；像素宽度标尺胶囊、断点胶囊、增长徽标与右下角悬浮胶囊采用 999px 全胶囊圆角；控制/导出弹层采用 16px 圆角；配色色块、输入框与代码标签页采用 10px 圆角。（规范档位：`full`）

## 动效语言
- 严格由流逝秒数 t 驱动的确定性 60fps 8.0 秒三断点无缝循环（480 帧，支持 0.5x–2.0x 变速），经由 renderResponsiveMorphFrame(ctx, w, h, t, config) 纯函数计算并对外暴露 window.__vfSeek(t)，确保外框尺寸、圆角、Bento 卡片矩形与像素计数器逐像素 100% 可复现。
- 关键第 0 帧即刻丰满登场（0.00s–1.10s）：抽象磨砂玻璃悬浮视口在 t = 0.00s 首帧即以鲜活 1440px 桌面三栏 Bento 布局居中亮相，配备左侧导航轨、主折线卡、双 KPI 卡、柱状卡、事件流卡与顶悬等宽像素标尺。
- Desktop 1440px → Tablet 768px 弹簧变形（1.10s–2.45s，停留 2.45s–3.55s）：外框水平收缩、圆角柔化、侧栏折叠为紧凑顶栏，5 枚 Bento 卡片沿 FLIP 弹簧轨迹优雅重组为双栏平板网格，游标标尺平滑跳降至 768px。
- Tablet 768px → Mobile 390px 弹簧变形（3.55s–4.95s，停留 4.95s–6.25s）：视口收束为修长竖屏比例（28px 圆角配极简底部 4 图标栏，零商业手机刘海），Bento 卡片顺畅流排为单列纵向堆栈，标尺锁定 390px。
- Mobile 390px → Desktop 1440px 弹性回展与减弱动效（6.25s–8.00s）：视口弹性回展至 1440px 全幅三栏并无缝衔接回 t = 0.00s；遵循 prefers-reduced-motion: reduce 时定格在清晰展示帧且全部交互与导出保持可用。

## 品牌语气
极简、磨砂玻璃建筑精密感、富触感的 Bento 流体秩序——深邃黑曜石板底色与电光钴蓝-紫罗兰高光边线、翡翠绿实时指标及丝滑布局几何相得益彰。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/desktop-to-mobile-responsive-morph · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
