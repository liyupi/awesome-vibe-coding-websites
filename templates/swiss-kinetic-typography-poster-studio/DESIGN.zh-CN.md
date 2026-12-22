---
name: "瑞士动态字体海报工作室"
name_en: "Swiss Kinetic Typography Poster Studio"
colors:
  raw_newsprint: "#F3EFE6"
  carbon_black: "#111111"
  vermilion_red: "#E03124"
  klein_blue: "#1842D8"
  signal_yellow: "#F5B700"
  drafting_rule: "#D8D2C5"
typography:
  monumental_neo_grotesque_poster_headlines: { family: "Space Grotesk", weights: [500, 600, 700] }
  dense_swiss_column_copy_inspector_ui: { family: "Inter", weights: [400, 500, 600, 700, 800, 900] }
  catalog_numbers_grid_coordinates_phase_timestamps: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "1440x900 桌面端采用利落的分栏工作台：左侧 340px 检视器侧栏 + 右侧/中央开阔的海报画板，配可选印刷套准裁切线与画幅比例选择器；390x844 移动端呈现清爽的上下堆叠预览与参数区。"
radius: "锋利如裁纸的 0px–2px 瑞士海报直角，以及利落的 6px 工作室检视控件圆角。"
---

# 瑞士动态字体海报工作室 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **原浆新闻纸** `#F3EFE6` — 经典瑞士海报纸张底色与浅色工作室台面背景
- **碳黑油墨** `#111111` — 纪念碑式无衬线字体、网格标线与高对比主墨色
- **朱红印色** `#E03124` — 标志性瑞士构成主义主强调色与激活态控件
- **克莱因蓝** `#1842D8` — 第二种明艳瑞士展览油墨，用于双色调几何构图
- **信号黄** `#F5B700` — 第三种包豪斯几何三原色色样
- **制图细线** `#D8D2C5` — 利落的 1px 工作室边框与可选叠加的 12 列海报网格线

## 字体排版
- **纪念碑式新无衬线海报主标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **紧凑瑞士分栏文案与检视器界面** — Inter（OFL），字重 400/500/600/700/800/900。请自托管字体文件。
- **展品编号、网格坐标与相位时间戳** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：1440x900 桌面端采用利落的分栏工作台：左侧 340px 检视器侧栏 + 右侧/中央开阔的海报画板，配可选印刷套准裁切线与画幅比例选择器；390x844 移动端呈现清爽的上下堆叠预览与参数区。
- 圆角：锋利如裁纸的 0px–2px 瑞士海报直角，以及利落的 6px 工作室检视控件圆角。

## 动效语言
- 基于 requestAnimationFrame 的顺滑 60fps 动态几何与文字波浪/交错/轨道运动，支持一键播放/暂停与手动相位拖拽（严格遵循 prefers-reduced-motion，开启时默认保持干净暂停态）
- 全部 6 套海报构图原型与 6 套油墨配色间零延迟瞬时切换

## 视觉与图像风格
以实时参数化 SVG 绘制的纯数学瑞士矢量视觉：斜切色带、同心声学圆环、光学半调圆点阵列、大胆裁切的新无衬线字形以及印刷套准十字标记。

## 品牌语气
中世纪苏黎世展览印制工坊——无畏的三原色油墨对比、精准如刃的数学网格与零冗余视觉噪点。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/swiss-kinetic-typography-poster-studio · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
