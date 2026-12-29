---
name: "交互式步骤时间轴卡片"
name_en: "Interactive Step Timeline Card"
rounded: "full"
colors:
  warm_archival_paper: "#F6F3EC"
  cotton_ledger_ivory: "#FCFBF7"
  pressed_vellum_tray: "#F2EDE3"
  archival_hairline: "#DFD7C8"
  carbon_letterpress_ink: "#1F1B18"
  warm_umber_secondary: "#685D53"
  terracotta_kiln_accent: "#B8533A"
  terracotta_blush_well: "#FBF0EC"
  archival_sage_verified: "#356854"
  warm_stone_muted: "#9C9184"
typography:
  dossier_heading_completion_seal_title: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  milestone_stage_names_workshop_notes_buttons_controls_ui: { family: "Inter", weights: [400, 500, 600] }
  order_code_progress_fraction_3_5_batch_telemetry_chips_tsx_code: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "全屏 100dvh 居中弹性画廊舞台，将一枚精细排版的编排步骤时间轴卡片正中置于充裕 #F6F3EC 暖纸留白中。桌面端宽 clamp(460px, 42vw, 556px)，内边距 26px，5 阶段纵向进度脊配 14px 行韵律与顺滑手风琴详情；390x844 手机端宽 calc(100vw - 24px)、行高 >=44px 且 0px 水平溢出；右下角控制胶囊固定于 16px 边距（bottom-4 right-4）。"
radius: "20px 典藏账簿卡片配 1px #DFD7C8 毛边细线与柔和暖调阴影；12px 展开工坊遥测托盘与推进主按钮；9999px 全圆角阶段盖章徽记、质检遥测胶囊、进度分数徽标与右下角控制胶囊。"
---

# 交互式步骤时间轴卡片 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖调典藏纸张** `#F6F3EC` — 默认 100dvh 均匀纯色画廊舞台画布
- **棉纸象牙账簿** `#FCFBF7` — 居中编排步骤时间轴卡片与角落控制胶囊底面
- **压纹羊皮细节托盘** `#F2EDE3` — 展开后的里程碑工坊笔记托盘与等宽遥测胶囊底色
- **典藏细框线** `#DFD7C8` — 1px 账簿卡片边框、水平分隔线与未激活纵向进度轨底色
- **碳黑活版主墨** `#1F1B18` — 编排衬线标题、已完成盖章徽记、动态进度墨线与主文案（对比度 >15:1）
- **暖赭次级墨** `#685D53` — 展开工坊笔记、待办阶段名称与耗时遥测文案（对比度 >5.6:1）
- **窑烧赤陶强调** `#B8533A` — 激活阶段双环光晕、进行中徽章与推进按钮悬停高亮
- **赤陶浅晕底槽** `#FBF0EC` — 当前激活里程碑状态徽章的柔和暖色底晕
- **典藏鼠尾草核验绿** `#356854` — 全阶段派发完成核验徽章与质检通过指示色
- **暖石静谧灰** `#9C9184` — 待办排队阶段序号与次级分隔符色

## 字体排版
- **档案主标题与完成印章标题** — Cormorant Garamond（OFL），字重 500/600/700。请自托管字体文件。
- **里程碑阶段名、工坊笔记、按钮与 Controls 界面** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **订单编号、进度分数（3 / 5）、批次遥测胶囊与 TSX 代码** — IBM Plex Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全屏 100dvh 居中弹性画廊舞台，将一枚精细排版的编排步骤时间轴卡片正中置于充裕 #F6F3EC 暖纸留白中。桌面端宽 clamp(460px, 42vw, 556px)，内边距 26px，5 阶段纵向进度脊配 14px 行韵律与顺滑手风琴详情；390x844 手机端宽 calc(100vw - 24px)、行高 >=44px 且 0px 水平溢出；右下角控制胶囊固定于 16px 边距（bottom-4 right-4）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码编排细线规则、动态墨线连接器、盖章对勾 SVG 徽记与 Lucide 矢量图标——零外部图片、音频文件或 CDN 链接。

## 形状与圆角
- 圆角规范：20px 典藏账簿卡片配 1px #DFD7C8 毛边细线与柔和暖调阴影；12px 展开工坊遥测托盘与推进主按钮；9999px 全圆角阶段盖章徽记、质检遥测胶囊、进度分数徽标与右下角控制胶囊。（规范档位：`full`）

## 动效语言
- 动态碳墨进度线：每段纵向连线在推进阶段时以 380ms cubic-bezier(0.22, 1, 0.36, 1) 顺滑注满碳黑墨色（#1F1B18），即便展开手风琴笔记也始终与节点中心严丝合缝。
- 盖章对勾回弹：新完成阶段徽记呈现 360ms 物理弹簧盖印过冲（scale 1.3 -> 0.94 -> 1.0），伴随清脆 Web Audio 落墨印章与黄铜微响。
- 手风琴详情展开：点击任意里程碑以 240ms 平滑 grid-template-rows（0fr -> 1fr）展开笔记与遥测胶囊，配柔和机械嘀嗒音。
- 减弱动态兼容：遵循 prefers-reduced-motion: reduce，手风琴展开与阶段推进干净切换，不触发弹簧过冲或呼吸光环。

## 品牌语气
暖调典藏纸张编排美学、精密活版细线排版、赤陶火漆墨色点缀与清脆机械克制触感。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/interactive-step-timeline-card · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
