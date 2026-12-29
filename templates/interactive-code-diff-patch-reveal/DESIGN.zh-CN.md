---
name: "交互式代码差异补丁揭示动效"
name_en: "Interactive Code Diff Patch Reveal"
rounded: "full"
colors:
  deep_obsidian_void: "#070B12"
  terminal_slate_surface: "#0D131F"
  crimson_legacy_tint: "#F43F5E"
  emerald_async_glow: "#10B981"
  phosphor_syntax_ink: "#E6EDF7"
  electric_cyan_keyword: "#38BDF8"
  gutter_steel_slate: "#64748B"
typography:
  code_diff_lines_line_numbers_diff_markers_code_drawer: { family: "JetBrains Mono", weights: [400, 500, 600, 700] }
  live_benchmark_flip_pill_280ms_14ms_20x_faster_patch_header: { family: "Space Grotesk", weights: [500, 600, 700] }
  controls_popover_preset_buttons_floating_capsule_labels: { family: "Inter", weights: [400, 500, 600] }
spacing: "全出血 100vw x 100dvh 深黑曜石（#070B12）舞台，零页面滚动与常驻工具栏。1440x900 桌面端居中约 84% 焦点悬浮 1120px x 660px 左右分屏终端差异卡与底部延迟对比条；390x844 竖屏移动端无缝转为上下统一差异视图占约 94% 宽（胶囊上方预留 >= 72px 安全净空）。右下角唯一折叠胶囊距边缘 16px（高度 <= 40px）。"
radius: "黑曜石终端差异卡 16px；内部代码井 10px；基准翻牌徽章与右下角悬浮胶囊 999px 全胶囊圆角；控制/导出弹层 14px；输入框、预设与色块 8px。"
---

# 交互式代码差异补丁揭示动效 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **深黑曜石虚空** `#070B12` — 全出血 100dvh 工作室舞台，辅以极细工程微点网格与克制环境暗角
- **终端板岩面板** `#0D131F` — 悬浮代码差异主窗口面板，饰以 1px 利落板岩细描边（#1E293B）
- **绯红旧码着色** `#F43F5E` — 旧版 − 差异槽标、瓶颈动态删除线与重构前 280ms 延迟徽章
- **翡翠异步辉光** `#10B981` — 优化版 + 差异槽标、异步高光扫描带、14ms · 20x Faster 徽章与代码抽屉复制勾选色
- **荧光语法墨白** `#E6EDF7` — 高对比锐利 JetBrains Mono 代码标识符、窗口路径顶栏与遥测文字
- **电青关键字光** `#38BDF8` — async/await/const 等语法关键字、活动扫描光束边缘辉光与函数调用高亮
- **行号槽板岩灰** `#64748B` — 行号、差异块头（@@ -12,6 +12,6 @@）与底部延迟标尺刻度

## 字体排版
- **代码差异行、行号、差异符（− / +）与代码抽屉** — JetBrains Mono（OFL），字重 400/500/600/700。请自托管字体文件。
- **实时基准翻牌胶囊（280ms → 14ms · 20x Faster）与补丁顶栏** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **控制弹层、预设按钮与悬浮胶囊标签** — Inter（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全出血 100vw x 100dvh 深黑曜石（#070B12）舞台，零页面滚动与常驻工具栏。1440x900 桌面端居中约 84% 焦点悬浮 1120px x 660px 左右分屏终端差异卡与底部延迟对比条；390x844 竖屏移动端无缝转为上下统一差异视图占约 94% 宽（胶囊上方预留 >= 72px 安全净空）。右下角唯一折叠胶囊距边缘 16px（高度 <= 40px）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化高 DPI HTML5 Canvas 2D 黑曜石开发者终端代码差异画面：微点暗场（#070B12）、磨砂终端面板、语法分词绯红旧码与翡翠异步代码、动态删除线扫描、3D 翻牌延迟徽章与对比标尺。零外部截图或软件商标。

## 形状与圆角
- 圆角规范：黑曜石终端差异卡 16px；内部代码井 10px；基准翻牌徽章与右下角悬浮胶囊 999px 全胶囊圆角；控制/导出弹层 14px；输入框、预设与色块 8px。（规范档位：`full`）

## 动效语言
- 严格由流逝秒数 t 驱动的确定性 60fps 7.0 秒无缝循环（420 帧，支持 0.5x–2.0x 变速），经由 renderCodeDiffFrame(ctx, w, h, t, config) 计算并暴露 window.__vfSeek(t)，确保光束、删除线与翻牌 100% 像素级可复现。
- 关键第 0 帧即刻锐利可读（0.00s–1.20s）：t = 0.00s 时绯红旧码与翡翠异步代码均已完整语法高亮呈现，扫描光束已照亮首行瓶颈且基准徽章就位。
- 旧版瓶颈删除线扫描（0.00s–1.60s）：绯红高光扫描束顺流划过串行阻塞代码并绘出利落删除线，旧码柔和降暗凸显对比。
- 异步翡翠逐行点亮与机械翻牌（1.40s–2.80s）：青翠光波点亮异步替换行，t = 2.05s–2.45s 顶栏徽章立体翻牌由 280ms 切换至发光 14ms · 20x Faster，延迟对比条骤缩至 5%。
- 锐利成果定格与无痕回环（2.45s–7.00s）：2.45s–5.60s 稳持峰值对比成果，末段柔顺回归第 0 帧；遵循 prefers-reduced-motion: reduce 时静停于 t = 2.80s。

## 品牌语气
手术刀般精准的系统工程美学——深邃黑曜石玻璃、克制凌厉的绯红对比翡翠语法光晕、精准延迟遥测与零冗余装饰。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/interactive-code-diff-patch-reveal · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
