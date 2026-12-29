---
name: "3D 移动应用发布展示动效工作台"
name_en: "3D Mobile App Promo Showcase FX"
rounded: "full"
colors:
  studio_void_obsidian: "#06080E"
  anodized_monolith_body: "#111622"
  glass_screen_well: "#0B0F19"
  luminous_cyan_rim: "#38BDF8"
  electric_violet_glow: "#8B5CF6"
  signal_emerald_pulse: "#10B981"
  frosted_pill_glass: "#161C2C"
  pure_specular_white: "#F8FAFC"
  mist_slate_secondary: "#94A3B8"
typography:
  showcase_headline_floating_feature_callouts_app_ui_headers: { family: "Plus Jakarta Sans Variable", weights: [500, 600, 700, 800] }
  tabular_screen_metrics_timecode_code_export_drawer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全视口 100vw×100vh 零外边距曜石画布舞台占据 85%+ 视口；在 1440×900 桌面端与 390×844 移动端均围绕 3D 公转三屏与悬浮标注保留舒朗安全边距；紧凑悬浮播控条以 16px 内距固定于右下角（fixed bottom-4 right-4）。"
radius: "无边框几何曜石玻璃板采用 28px 纯净对称圆角矩形（零刘海或摄像头环），悬浮特性胶囊 9999px，右下角控制条 9999px，折叠抽屉 20px。"
---

# 3D 移动应用发布展示动效工作台 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **深邃曜石画布** `#06080E` — 实心模式下占据 85%+ 视口的深哑光曜石动效舞台底色
- **阳极氧化极简机身** `#111622` — 无边框 3D 倒角曜石玻璃板本体与侧边厚壁倒角填充
- **深色玻璃屏槽** `#0B0F19` — 柔和内嵌于每块玻璃板内的高对比度程序化应用 UI 屏幕底面
- **冰青光学轮廓** `#38BDF8` — 主光学轮廓高光（[ACCENT_HEX]），点亮屏幕趋势曲线、镜面边缘微光与标注锚点
- **电光紫环境背光** `#8B5CF6` — 次级工作室边缘背光与三块 3D 玻璃板后方的柔和径向大气辉光
- **信号翡翠脉冲** `#10B981` — 应用屏幕内的正向涨幅微标（+24.8%）、实时脉冲状态点与确认高亮
- **烟熏磨砂胶囊** `#161C2C` — 半透明深色磨砂悬浮特性标注胶囊与右下角紧凑工作室控制条
- **纯净镜面霜白** `#F8FAFC` — 锐利 [BRAND] 展示主标题、特性标注文字及三块应用屏幕的核心等宽指标
- **雾银板岩辅助字** `#94A3B8` — 发布标语 [TAGLINE]、克制的等宽时间码读数与屏幕次级说明

## 字体排版
- **展示主标题、悬浮特性标注与应用界面顶栏** — Plus Jakarta Sans Variable（OFL），字重 500/600/700/800。请自托管字体文件。
- **等宽屏幕指标、时间码与代码导出抽屉** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全视口 100vw×100vh 零外边距曜石画布舞台占据 85%+ 视口；在 1440×900 桌面端与 390×844 移动端均围绕 3D 公转三屏与悬浮标注保留舒朗安全边距；紧凑悬浮播控条以 16px 内距固定于右下角（fixed bottom-4 right-4）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化 Canvas 2D 3D 透视投影引擎，含真实 3×3 旋转矩阵、多层倒角厚壁侧边、冰青紫菲涅尔轮廓高光、透视细分高分屏应用纹理、体积背光、玻璃扫光与悬浮特性胶囊。零外部图片或商业手机轮廓。

## 形状与圆角
- 圆角规范：无边框几何曜石玻璃板采用 28px 纯净对称圆角矩形（零刘海或摄像头环），悬浮特性胶囊 9999px，右下角控制条 9999px，折叠抽屉 20px。（规范档位：`full`）

## 动效语言
- 确定性 8.0 秒无缝循环：t=0.00s 至 t=1.60s 间中央无边框曜石玻璃板抬升至主视倾角，左右侧翼玻璃板沿 3D 弧线错峰展开形成清晰景深。
- t=1.60s 至 t=5.40s 间三块玻璃板执行丝滑正弦 3D 对向公转与倾转（偏航 ±22deg、俯仰 ±10deg），持续透视映射动态应用屏并伴随斜向玻璃镜面扫光。
- t=1.40s 至 t=6.40s 间三枚磨砂特性胶囊（[CALLOUT_ONE]、[CALLOUT_TWO]、[CALLOUT_THREE]）错峰弹簧浮现，通过发光锚点与引线追踪 3D 坐标。
- 全程 8.0 秒离屏程序化应用画布持续驱动中央收益面积曲线、左侧遥测柱状均衡图与右侧金库确认光环微动效。
- t=6.40s 至 t=8.00s 间特性标注柔和淡收，三屏队形精准回归 t=0.00s 初始姿态实现无缝循环。
- 开启 prefers-reduced-motion: reduce 时自动暂停于 4.20s 黄金定格帧，手动拖拽与导出保持 100% 可用。

## 品牌语气
曜石工作室精度、冰青紫光学轮廓辉光、从容优雅的 3D 空间姿态与锐利清晰的可读性。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-mobile-app-promo-showcase-fx · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
