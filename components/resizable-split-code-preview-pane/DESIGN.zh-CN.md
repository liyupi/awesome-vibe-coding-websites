---
name: "可拖拽双栏代码与实时预览面板组件"
name_en: "Resizable Split Code Preview Pane"
rounded: "full"
colors:
  alabaster_porcelain: "#F8FAFC"
  pure_architectural_white: "#FFFFFF"
  preview_stage_tint: "#F1F5F9"
  hairline_architectural_slate: "#E2E8F0"
  terminal_ink_surface: "#0F172A"
  deep_ink_primary: "#0F172A"
  porcelain_slate_muted: "#64748B"
  token_accent_indigo: "#4F46E5"
  token_accent_emerald: "#059669"
  token_accent_coral: "#E11D48"
typography:
  toolbar_title_preview_mini_card_heading_controls_titles: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  ratio_pills_preview_card_copy_copy_css_stage_chrome: { family: "Inter", weights: [400, 500, 600] }
  interactive_css_token_code_live_ratio_percentage_tsx_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全视口 100dvh 居中弹性布局摄影棚舞台，在均一纯色 #F8FAFC 上将单一清朗瓷白配深墨的双栏分屏工作台严格居中并保留充裕建筑留白。1440x900 桌面端工作台宽 max-w-[780px]，含 50px 顶栏与 388px 双栏主体（总高约 440px）。390x844 移动端在 calc(100vw - 24px) 内转为上代码下预览垂直堆叠且 0px 横向溢出。右下角舞台控件距边 16px（bottom-4 right-4）。"
radius: "双栏工作台主容器 20px，预览内框 14px（迷你卡片由 --radius 实时控制 8px / 16px / 24px），比例胶囊与令牌芯片 10px，磁吸点、手柄与舞台胶囊 9999px，Controls 浮层 16px，Code 抽屉左侧 14px。"
---

# 可拖拽双栏代码与实时预览面板组件 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **雪花瓷白** `#F8FAFC` — 满屏 100dvh 均一纯色摄影棚画布底色，零渐变或网格纹样
- **建筑纯净白** `#FFFFFF` — 居中双栏工作台主外壳、顶部工具栏与实时预览迷你卡片表层
- **预览浅灰瓷底** `#F1F5F9` — 右侧实时预览画布底色与快捷比例胶囊轨道槽底
- **建筑细线石板灰** `#E2E8F0` — 1px 工作台外框、拖拽分隔轨细线与舞台胶囊边框
- **终端深墨底** `#0F172A` — 左侧交互式 CSS 令牌代码面板底色，塑造锐利极简终端对比
- **深墨主字** `#0F172A` — 顶栏标题、激活态比例胶囊文案与预览卡片主标题色
- **瓷灰静默字** `#64748B` — 未选中比例标签、CSS 行号与次级元信息说明色
- **令牌主色靛蓝** `#4F46E5` — 默认交互 --accent 色彩令牌、手柄磁吸点亮与预览主按钮色
- **令牌主色翠绿** `#059669` — 可选 --accent 色板、CSS 值高亮与复制成功确认色
- **令牌主色珊瑚红** `#E11D48` — 可选 --accent 色板与温暖高对比度点缀选项

## 字体排版
- **顶栏标题、预览迷你卡片标题与 Controls 浮层标题** — Plus Jakarta Sans（OFL），字重 500/600/700。请自托管字体文件。
- **比例胶囊、预览卡片文案、Copy CSS 按钮与舞台控件** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **交互式 CSS 令牌代码、实时比例读数与 TSX 代码** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全视口 100dvh 居中弹性布局摄影棚舞台，在均一纯色 #F8FAFC 上将单一清朗瓷白配深墨的双栏分屏工作台严格居中并保留充裕建筑留白。1440x900 桌面端工作台宽 max-w-[780px]，含 50px 顶栏与 388px 双栏主体（总高约 440px）。390x844 移动端在 calc(100vw - 24px) 内转为上代码下预览垂直堆叠且 0px 横向溢出。右下角舞台控件距边 16px（bottom-4 right-4）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 代码精密渲染的雪花瓷白 Bento 工作台几何、交互式语法高亮 CSS 令牌编辑器、几何折射衬底图形、实时磨砂迷你 UI 卡片与 Lucide 矢量图标（零照片、零第三方商标、零外部网络资源）。

## 形状与圆角
- 圆角规范：双栏工作台主容器 20px，预览内框 14px（迷你卡片由 --radius 实时控制 8px / 16px / 24px），比例胶囊与令牌芯片 10px，磁吸点、手柄与舞台胶囊 9999px，Controls 浮层 16px，Code 抽屉左侧 14px。（规范档位：`full`）

## 动效语言
- 磁吸可拖拽垂直分隔手柄：60fps 指针捕获在 30% 至 70% 间调节双栏，并在 35%、50%、65% 触发磁吸锁止与圆点点亮。
- 快捷比例胶囊平滑过渡：点击 35/65、50/50、65/35 后双栏在 260ms cubic-bezier(0.22, 1, 0.36, 1) 内平滑过渡。
- 实时 CSS 令牌瞬态响应：点击 --accent、--radius 或 --blur 触发 220ms 代码行微亮并驱动右侧预览卡片 240ms 丝滑变形。
- 手势门控 Web Audio 磁吸刻度轻响：跨越磁吸点发出清脆微动声，点选令牌伴随轻敲，遵循静音开关与 prefers-reduced-motion。

## 品牌语气
建筑级雪花瓷白通透秩序融合深墨终端代码锋芒——触感精准、零冗余杂讯、一眼可读且即时反馈。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/resizable-split-code-preview-pane · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
