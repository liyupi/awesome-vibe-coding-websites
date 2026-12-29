---
name: "实体油墨核验印章落印动效"
name_en: "Ink Stamp Verified Seal Drop FX"
rounded: "none"
colors:
  warm_archival_cotton: "#F4EFE4"
  dossier_specimen_card: "#FBF8F1"
  vermilion_press_ink: "#C8281E"
  cobalt_archive_ink: "#1D4ED8"
  brutalist_graphite_ink: "#1A1917"
  archival_charcoal_stage: "#121210"
  aged_rule_taupe: "#C7BDA8"
  muted_proof_slate: "#6B6559"
typography:
  bold_impact_stamp_wordmark_geometric_seal_header: { family: "Space Grotesk Variable", weights: [600, 700] }
  studio_drawer_controls_helper_labels: { family: "Inter Variable", weights: [400, 500, 600] }
  stamp_subtitle_authority_band_serial_reference_timecode_code_export: { family: "JetBrains Mono Variable", weights: [500, 600, 700] }
spacing: "全视口锁定零滚动展台画布（`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 pb-20 sm:p-6`）。画布在 `16:9`、`1:1` 与 `9:16` 间按比例自适应，确保在 1440x900 桌面端与 390x844 移动端均与右下角控制胶囊保持 >= 72px 净空。在 `renderAt()` 中，几何油墨印章光学居中并动态缩放（`sealWidth = min(width * 0.72, height * 0.96)`，倾角 `-7.5deg`），即使在峰值冲击缩放与镜头微震下，完整切角双框边框与径向飞溅墨点亦稳居安全边距内，绝不裁切边角。"
radius: "利落野兽派 4px 印章外框配 2px 双线内框与可选切角缺口，9999px 深炭档案浮动控制胶囊，16px 磨砂石墨 Studio 抽屉。"
---

# 实体油墨核验印章落印动效 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖色档案棉纸** `#F4EFE4` — 默认暖纸杂志感展台画布，叠加克制的程序化棉纸纤维颗粒
- **档案样张纸页** `#FBF8F1` — 托承印章落印的内层档案样张卡片，饰以压纹套准参考线
- **朱红活版印泥** `#C8281E` — 默认 [INK_COLOR]，驱动粗犷几何印框、核心印章字标、半调点阵做旧与冲击墨点
- **钴蓝档案印泥** `#1D4ED8` — Studio 定制色板中可选的机构级蓝色活版印泥预设
- **野兽派石墨墨** `#1A1917` — 锐利套准十字线、档案样张元信息标尺与高对比浮动控制胶囊底色
- **深炭档案展台** `#121210` — 可选暗色杂志感展台预设，强烈反衬朱红或象牙白印迹
- **复古标尺灰褐** `#C7BDA8` — 发丝级杂志版式网格线、四角套准刻度与虚线落印靶框
- **沉静校样岩灰** `#6B6559` — 克制的档案样张角标序号、检验刻度与 Studio 辅助说明文案

## 字体排版
- **粗犷冲击印章字标与几何印章主标** — Space Grotesk Variable（OFL），字重 600/700。请自托管字体文件。
- **Studio 抽屉控件与说明标签** — Inter Variable（OFL），字重 400/500/600。请自托管字体文件。
- **印章副标题、机构铭文带、档案参考编号、时间码与代码导出** — JetBrains Mono Variable（OFL），字重 500/600/700。请自托管字体文件。

## 间距与布局
- 间距系统：全视口锁定零滚动展台画布（`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 pb-20 sm:p-6`）。画布在 `16:9`、`1:1` 与 `9:16` 间按比例自适应，确保在 1440x900 桌面端与 390x844 移动端均与右下角控制胶囊保持 >= 72px 净空。在 `renderAt()` 中，几何油墨印章光学居中并动态缩放（`sealWidth = min(width * 0.72, height * 0.96)`，倾角 `-7.5deg`），即使在峰值冲击缩放与镜头微震下，完整切角双框边框与径向飞溅墨点亦稳居安全边距内，绝不裁切边角。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化高清 HTML5 Canvas 2D 触感活版与档案美术：暖色棉纸纤维肌理、野兽派四角套准十字线、带切角点缀的双线几何核验印章、程序化半调网点与活版点画做旧遮罩、26 颗确定性径向微墨滴以及动态冲击落影，零外部图片。

## 形状与圆角
- 圆角规范：利落野兽派 4px 印章外框配 2px 双线内框与可选切角缺口，9999px 深炭档案浮动控制胶囊，16px 磨砂石墨 Studio 抽屉。（规范档位：`none`）

## 动效语言
- 确定性 60fps renderAt(ctx, width, height, tSeconds, config) 无缝 5.0 秒循环并挂载至 window.__VF_RENDER_AT__(t)。实时加载自 t = 0.75s 平滑起播，确保粗犷几何朱红印章开屏即以清晰落定、细腻网点颗粒与径向墨点姿态完整亮相（绝无空白或空荡首帧！）。启用 prefers-reduced-motion 时静态定格于 t = 0.85s。
- 阶段 1（t = 0.00s 至 0.46s — 凌空重压下落）：自 t = 0.00s 起暖棉纸档案样张与锐利野兽派十字落印靶标即明亮就位，同时粗犷几何印章自正上方猛然下砸（`scale` 以三次加速自 1.95 -> 1.03 急速收束，`opacity` 由 0.65 -> 1.0，柔和动态落影随距纸面缩短迅速收紧），确保 t = 0.40s 时印章已硕大醒目、居中疾降。
- 阶段 2（t = 0.46s 至 0.75s — 实体撞击与阻尼震动）：在 t = 0.48s 印章正面重击纸面（`scale` 瞬间由 1.03 -> 0.95 -> 1.00 阻尼回弹），触发干脆的指数衰减双轴镜头微震（`amplitude = 8.5px * exp(-11 * dt) * sin(58 * dt)` 并于 t = 0.74s 精准归零）、26 颗确定性半调微墨滴自四角放射飞溅、一圈淡雅干压冲击波环，并在用户解除静音后同步奏响扎实的 Web Audio 盖章闷响。
- 阶段 3（t = 0.75s 至 4.25s — 锐利落印档案驻留）：双线几何油墨印章以 100% 锐利清晰姿态稳稳定格，展露细腻确定性活版半调镂空墨粒、内嵌菱星冲孔装饰与轻柔油墨渗纸质感，同时四角套准标尺保持沉稳均衡。
- 阶段 4（t = 4.25s 至 5.00s — 实体翻纸复位过渡）：暖纸/深炭模式下由一道利落的杂志样张抽换擦除滑过，透明模式下采用斜向半调网点干净消隐，无缝衔接回 t = 5.00s === 0.00s 的下砸印章入场，绝无黑屏或空白闪烁。

## 品牌语气
触感瑞士野兽派档案杂志气质：厚重暖棉纸温润肌理、高饱和朱红活版印泥、锐利双框几何构图、真实凸版墨粒颗粒与干脆利落的机械顿挫力。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/ink-stamp-verified-seal-drop-fx · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
