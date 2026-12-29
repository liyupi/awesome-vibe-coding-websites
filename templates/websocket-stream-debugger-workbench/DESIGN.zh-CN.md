---
name: "WebSocket 事件流调试工作台"
name_en: "WebSocket Stream Debugger Workbench"
rounded: "full"
colors:
  technical_paper: "#F5F6F3"
  sheet_surface: "#FFFFFF"
  obsidian_ink: "#11161D"
  electric_cobalt: "#0F4EE8"
  international_orange: "#E54814"
  signal_emerald: "#0D8A52"
  amber_warning: "#B4690E"
  slate_technical: "#4E5A68"
  grid_rule: "#D5DBE1"
typography:
  display_grotesque: { family: "Space Grotesk", weights: [500, 600, 700] }
  interface_sans: { family: "IBM Plex Sans", weights: [400, 500, 600, 700] }
  wire_monospace: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "精密 8px 网格并辅以帧台账及十六进制视图内的 4px 微步距；1px 网格细线分隔各窗格；最大宽度 1440px 工程外壳，桌面端内边距 20px，移动端 12px。"
radius: "利落的 2px 工程面板转角，按钮与筛选芯片为 4px，9999px 全圆角仅保留给状态信标圆点。"
---

# WebSocket 事件流调试工作台 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **工程白纸** `#F5F6F3` — 主瑞士日间工程工作台画布底色
- **洁白表单** `#FFFFFF` — 抬升控制台面板、帧台账行与检视器表面
- **黑曜墨黑** `#11161D` — 主文案、结构标题、利落边框与当前选中帧高亮框
- **脉冲钴蓝** `#0F4EE8` — 首屏主信号色，用于入站（IN）帧、实时连接信标、激活标签与 p50 延迟参考线
- **国际信号橙** `#E54814` — 首屏第二信号色，用于出站（OUT）帧、p99 长尾抖动尖峰、故障注入提示与 Diff 删除项
- **信号翠绿** `#0D8A52` — 握手已连接徽章、SSE 流指示、ACK 确认响应与 Diff 新增项
- **琥珀预警** `#B4690E` — 慢帧延迟标记（> 80ms）、重连提醒与 Diff 字段修改值
- **工程岩灰** `#4E5A68` — 次级标签、字节数、相对会话偏移（+00:04.218s）与线协议类型徽章
- **网格细线** `#D5DBE1` — 分隔工作台栏位与数据表行的 1px 建筑级细边框

## 字体排版
- **展示无衬线** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **界面无衬线** — IBM Plex Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **线协议等宽** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：精密 8px 网格并辅以帧台账及十六进制视图内的 4px 微步距；1px 网格细线分隔各窗格；最大宽度 1440px 工程外壳，桌面端内边距 20px，移动端 12px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 代码绘制的瑞士工程风 SVG 图形：几何脉冲帧品牌标识、支持交互选帧与 p50/p99 虚线参考线的多阶段 SVG 延迟瀑布图、实时抖动微线图与精密工程状态徽章；零外部照片或位图。

## 形状与圆角
- 圆角规范：利落的 2px 工程面板转角，按钮与筛选芯片为 4px，9999px 全圆角仅保留给状态信标圆点。（规范档位：`full`）

## 动效语言
- 帧选中切换、检视器标签切换与 JSON 树节点展开采用 150ms 疾速诊断过渡（cubic-bezier(0.2, 0, 0, 1)）。
- 新生成的实时帧插入台账顶部时触发 400ms 脉冲钴蓝或国际信号橙柔和行闪亮提示。
- 实时 SVG 延迟瀑布图柱高与分位基准线平滑更新，零布局抖动。
- 完整遵守 prefers-reduced-motion：关闭行闪亮与信标脉冲动画，保持即时的功能数据更新。

## 品牌语气
瑞士日间工程精密感：利落清晰、高信息密度而呼吸感充足、易于扫读、强诊断导向且无营销浮夸。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/websocket-stream-debugger-workbench · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
