---
name: "代码 Diff 一键合并上线功能发布短片特效"
name_en: "Code Diff Ship Feature Reel FX"
rounded: "full"
colors:
  deep_obsidian_stage: "#05070A"
  editor_slate_glass: "#0B0F17"
  surface_hairline_border: "#1E293B"
  emerald_ship_glow: "#10B981"
  rose_diff_removal: "#FB7185"
  syntax_cyan_token: "#38BDF8"
  syntax_violet_keyword: "#C084FC"
  crisp_terminal_ivory: "#F8FAFC"
  muted_telemetry_slate: "#94A3B8"
typography:
  shipped_feature_preview_card_headline_hero_latency_numeral_magnetic_cta_button: { family: "Space Grotesk Variable", weights: [500, 600, 700] }
  syntax_highlighted_code_diff_lines_gutter_indices_n_m_diff_badge_regional_latency_pills_timecode_code_export: { family: "JetBrains Mono Variable", weights: [400, 500, 600, 700] }
  collapsed_studio_drawer_form_labels_snippet_textarea_controls_export_buttons: { family: "Inter Variable", weights: [400, 500, 600] }
spacing: "全视口锁定无滚动工作室画布（`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 pb-24 sm:px-6 sm:py-20`）；横屏桌面端在 `calc(100dvh - 160px)` 内对称居中 16:9，390x844 竖屏移动端自动默认 9:16 并保留 14px 顶距与 >= 76px 底部间距；画布内部保持 5.5% 外缘呼吸边距与 20–24px 卡片内边距。"
radius: "极简窗口与实时功能预览卡片 16px 圆角，磁吸按钮、状态徽章与底部悬浮控制胶囊 9999px 圆角，磨砂工作台抽屉 16px 圆角。"
---

# 代码 Diff 一键合并上线功能发布短片特效 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **深曜石舞台黑** `#05070A` — 全视口纯净无冗余工作室背景底色，托起居中的 16:9 或 9:16 动效画布
- **编辑器岩灰玻璃** `#0B0F17` — 清晰代码 Diff 编辑器窗口、上线功能预览卡片与右下角磨砂悬浮控制胶囊主表面
- **界面极细岩灰线** `#1E293B` — 精密 1px 结构窗口边框、行号分隔线与趋势折线图细腻背景网格线
- **翡翠上线辉光** `#10B981` — 默认 [ACCENT_COLOR]，点亮 '+' 增行高亮、磁吸按钮光环、径向蜕变光环与实时上线遥测
- **玫瑰删行提示** `#FB7185` — 利落的 '-' 删行边栏指示条、轻柔删除底色与负向 Diff 计数文字
- **语法青色标识** `#38BDF8` — 函数标识符、TypeScript 类型标注与细腻代码高光
- **语法紫罗兰关键字** `#C084FC` — 语言关键字（`export`、`async`、`const`、`return`），提供一目了然的开发者语法辨识度
- **终端象牙白** `#F8FAFC` — 高对比功能预览主标题、活跃代码标识符与核心指标数字
- **遥测静谧灰** `#94A3B8` — 行号、文件路径、克制注释与辅助指标说明

## 字体排版
- **上线功能预览卡片主标题、核心延迟数字与磁吸触发按钮** — Space Grotesk Variable（OFL），字重 500/600/700。请自托管字体文件。
- **语法高亮代码 Diff 行、行号索引、+N/-M Diff 徽章、区域节点延迟胶囊、时间码与代码导出** — JetBrains Mono Variable（OFL），字重 400/500/600/700。请自托管字体文件。
- **折叠工作台抽屉表单标签、代码片段文本框与导出按钮** — Inter Variable（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全视口锁定无滚动工作室画布（`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 pb-24 sm:px-6 sm:py-20`）；横屏桌面端在 `calc(100dvh - 160px)` 内对称居中 16:9，390x844 竖屏移动端自动默认 9:16 并保留 14px 顶距与 >= 76px 底部间距；画布内部保持 5.5% 外缘呼吸边距与 20–24px 卡片内边距。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化高 DPI HTML5 Canvas 2D 开发者动效图形：暗色科技点阵底纹、红绿语法高亮代码 Diff 窗口、动态矢量光标与磁吸光环、发光翡翠径向横扫及带动画折线图的实时上线功能预览卡片，零外部图片。

## 形状与圆角
- 圆角规范：极简窗口与实时功能预览卡片 16px 圆角，磁吸按钮、状态徽章与底部悬浮控制胶囊 9999px 圆角，磨砂工作台抽屉 16px 圆角。（规范档位：`full`）

## 动效语言
- 确定性 60fps renderAt(ctx, width, height, tSeconds, config) 8.0 秒无缝循环并挂载 window.__VF_RENDER_AT__(t)，初始加载从完整代码 Diff 峰值主帧 t = 2.35s 起播（prefers-reduced-motion 下定格于 t = 2.35s）。
- 阶段 1（t = 0.00s 至 2.90s）：逐行流式展开语法高亮红绿 Diff 代码行与精确 '+N -M' 计数，光标顺滑滑向 '[CTA_LABEL]' 按钮触发磁吸光晕与按压阻尼。
- 阶段 2（t = 2.90s 至 3.45s）：发光翡翠径向光波在 0.55s 内自按钮中心疾速扩散，干脆交替代码 Diff 面板与实时上线功能预览卡片，零文字重影或裁切。
- 阶段 3（t = 3.45s 至 7.35s）：3.90s 清晰展示实时上线功能预览卡片，绘制翡翠延迟折线图（`148ms -> 14ms · -90.5%`）、三区域节点延迟徽章与底部合并 Diff 溯源条。
- 阶段 4（t = 7.35s 至 8.00s）：平滑无缝回归至已填充内容的阶段 1 代码 Diff 状态（t = 8.00s === 0.00s），全程零黑屏空帧。

## 品牌语气
极简暗黑未来感开发者工艺：深曜石精密结构、剃刀般清晰的等宽语法可读性、克制的外科手术式 Diff 底色、磁吸弹簧按压阻尼与发光翡翠上线辉光。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/code-diff-ship-feature-reel-fx · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
