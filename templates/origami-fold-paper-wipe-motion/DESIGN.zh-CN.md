---
name: "建筑折纸翻页转场动效"
name_en: "Origami Fold Paper Wipe Motion"
rounded: "none"
colors:
  pure_alabaster_paper: "#F8F8F6"
  sunlit_ridge_white: "#FFFFFF"
  soft_celadon_shadow: "#D8E2DC"
  deep_celadon_valley: "#B7C8BE"
  warm_parchment_crease: "#E8EAE5"
  charcoal_architectural_ink: "#1A1C1E"
  graphite_drafting_slate: "#5C646B"
  architectural_sage_confirm: "#2F7D6D"
typography:
  stark_geometric_architectural_title_lockups_scene_a_scene_b: { family: "Space Grotesk", weights: [400, 500, 600, 700] }
  controls_popover_inputs_palette_switchers_capsule_labels: { family: "Inter", weights: [400, 500, 600] }
  elevation_plate_ticks_fold_angle_readout_code_drawer: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "全出血 100vw x 100dvh 纯雪花石膏卡纸（#F8F8F6）舞台，零滚动、零常驻顶栏/侧栏/底栏。1440x900 桌面端 Miura-ori 折纸侧翼框定约 88% 宽 × 82% 高建筑视窗；9:16 与 390x844 竖屏移动端重构为竖版建筑海报构图（约 92% 宽 × 78% 高，胶囊上方预留 >= 72px 安全净空）。右下角唯一折叠胶囊距边缘 16px（高度 <= 40px）。"
radius: "所有折纸折痕与多边形顶点严格采用 0px 刀锋直角；右下角悬浮操作胶囊采用 999px 全胶囊圆角；控制/导出弹层采用 14px 圆角；输入框、预设与色板芯片采用 8px 圆角。"
---

# 建筑折纸翻页转场动效 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **纯雪花石膏纸白** `#F8F8F6` — 全出血 100dvh 哑光建筑卡纸舞台与平展受光折纸纸面
- **迎光折脊高白** `#FFFFFF` — 承接美术馆侧射日光的上倾山折纸面高光
- **柔和青瓷折影** `#D8E2DC` — 招牌清润青瓷多边形投影，落于扬起三角纸翼与谷折下方
- **深青瓷折谷灰** `#B7C8BE` — 手风琴折展中段大倾角铰接纸背的最深折谷阴影
- **暖羊皮折痕底** `#E8EAE5` — 细腻内凹折痕斜边、静态构图侧翼及建筑立面定位外框
- **炭黑建筑墨色** `#1A1C1E` — 冷峻几何 Space Grotesk 双场景主标题（FOLDED SPACE · PAVILION 04 与 ARCHITECTURAL LIGHT）
- **石墨制图青灰** `#5C646B` — 精致山折/谷折虚线折痕、坐标刻度与工作室图版编号
- **建筑鼠尾草确认绿** `#2F7D6D` — 激活态悬浮胶囊高亮、实时指示圆点与代码抽屉复制确认色

## 字体排版
- **冷峻几何建筑双场景主标题（场景 A 与场景 B）** — Space Grotesk（OFL），字重 400/500/600/700。请自托管字体文件。
- **控制弹层输入框、色板切换与胶囊标签** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **立面图版刻度、折角读数与代码抽屉** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：全出血 100vw x 100dvh 纯雪花石膏卡纸（#F8F8F6）舞台，零滚动、零常驻顶栏/侧栏/底栏。1440x900 桌面端 Miura-ori 折纸侧翼框定约 88% 宽 × 82% 高建筑视窗；9:16 与 390x844 竖屏移动端重构为竖版建筑海报构图（约 92% 宽 × 78% 高，胶囊上方预留 >= 72px 安全净空）。右下角唯一折叠胶囊距边缘 16px（高度 <= 40px）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化高 DPI HTML5 Canvas 2D 哑光雪花石膏卡纸肌理（#F8F8F6）、3D 投影 Miura-ori 三角与平行四边形折纸网格配朗伯定向光照、柔和青瓷投影（#D8E2DC / #B7C8BE）与建筑制图定位刻度。零外部贴图或商标。

## 形状与圆角
- 圆角规范：所有折纸折痕与多边形顶点严格采用 0px 刀锋直角；右下角悬浮操作胶囊采用 999px 全胶囊圆角；控制/导出弹层采用 14px 圆角；输入框、预设与色板芯片采用 8px 圆角。（规范档位：`none`）

## 动效语言
- 严格由流逝秒数 t 驱动的确定性 60fps 8.0 秒无缝循环（480 帧，支持 0.5x–2.0x 变速），经由 renderOrigamiFrame(ctx, w, h, t, config) 计算并对外暴露 window.__vfSeek(t)，保证首尾坐标完全重合。
- 关键第 0 帧即刻立体呈现（0.00s–1.40s）：雕塑感 Miura-ori 三角纸面配迎光 #FFFFFF 折脊、青瓷投影（#D8E2DC）与 FOLDED SPACE · PAVILION 04 标题在 t = 0.00s 即已锐利呈现。
- 正向铰接 Miura-ori 折纸翻页（1.40s–3.40s）：错落斜向推进的铰接三角纸面自左向右折展扫过视窗，以动态青瓷投影与朗伯光照平滑裁切切换至 ARCHITECTURAL LIGHT · FORM & SHADOW。
- 场景 B 建筑定格展陈（3.40s–5.40s）：场景 B 端稳居中并由镜像青瓷折影纸翼托举，柔和日光微光掠过折痕。
- 逆向回折转场与无缝循环（5.40s–8.00s）：5.40s–7.40s 自右向左平滑回折揭示场景 A，7.40s–8.00s 落回精确 t = 0.00s；prefers-reduced-motion: reduce 时确定性定格于 t = 0.45s。

## 品牌语气
建筑折纸精密美学——日光纯雪花石膏卡纸、柔和青瓷多边形投影、数学化 Miura-ori 折展运动学、利落炭黑瑞士几何排版与静谧美术馆克制感。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/origami-fold-paper-wipe-motion · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
