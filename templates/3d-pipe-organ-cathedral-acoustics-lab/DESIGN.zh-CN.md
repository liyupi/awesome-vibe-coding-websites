---
name: "3D 大教堂管风琴声学实验室"
name_en: "3D Cathedral Pipe Organ Acoustics Lab"
rounded: "full"
colors:
  nave_midnight_obsidian: "#06070B"
  smoked_oak_glass: "#101219"
  burnished_bronze_hairline: "#232634"
  ivory_parchment: "#F5EFE4"
  pewter_organ_tin: "#A4AAB8"
  gilded_cathedral_gold: "#D9A441"
  harmonic_resonance_cyan: "#4ECDC4"
  reed_trumpet_vermilion: "#C85A3A"
typography:
  monumental_organ_hall_title_and_opus_plaques: { family: "Cinzel", weights: [500, 600, 700] }
  console_ui_controls_stop_descriptions_and_hall_copy: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  acoustic_frequencies_rt60_decay_pipe_lengths_and_wind_pressure: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "视口锚定式大教堂舞台布局：顶部 56px 厅堂导航栏（双端清晰显示 [BRAND] 与 [HALL_CITY]），桌面端 100vw × 100vh 全屏 3D 舞台配右侧 368px 可折叠停靠栏（16px 边距）与左下 2 个八度可演奏键盘；移动端 < 768px 为顶部 48vh 宽裕 3D 舞台（管风琴占约 92% 宽）、3×2 视角网格、触控键盘与零重叠标签面板，触控目标 >= 44px。"
radius: "精雕建筑级圆角：外层控制栏 14px，音栓卡片与频谱视口 10px，工程仪表与琴键倒角 6px，相机与音栓状态胶囊 999px。"
---

# 3D 大教堂管风琴声学实验室 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **中殿午夜曜石** `#06070B` — 主全屏暗调大教堂拱顶背景与 WebGL 中殿空间氛围底色
- **烟熏橡木玻璃** `#101219` — 半透明声学控制停靠栏、键盘底座与悬浮 HUD 面板
- **抛光青铜细线** `#232634` — 1px 建筑级分隔框线、音栓面板边框与声学频谱网格线
- **象牙羊皮纸白** `#F5EFE4` — Cinzel 主展示标题、激活音栓标签、象牙白琴键与高对比度数值
- **锡管铅灰银** `#A4AAB8` — 次级标签、声学单位（Hz、dB、RT60、mmWG）与符合 WCAG-AA 对比度的辅助文案
- **教堂鎏金琥珀** `#D9A441` — 标志性建筑贴金装饰、主音栓/演奏台辉光、主导出按钮及温暖升腾气柱光晕
- **泛音共振碧青** `#4ECDC4` — Flute 4' 与 Mixture IV 高次泛音微光、实时 FFT 频谱峰值与 RT60 衰减包络
- **铜管簧鸣朱红** `#C85A3A` — Trumpet 8' 黄铜簧管指示灯、高风压风箱负载高亮与独奏激活强调色

## 字体排版
- **纪念性音乐厅标题与作品铭牌** — Cinzel（OFL），字重 500/600/700。请自托管字体文件。
- **演奏台界面控件、音栓说明与场馆文案** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **声学频率、RT60 衰减、音管长度与风压读数** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：视口锚定式大教堂舞台布局：顶部 56px 厅堂导航栏（双端清晰显示 [BRAND] 与 [HALL_CITY]），桌面端 100vw × 100vh 全屏 3D 舞台配右侧 368px 可折叠停靠栏（16px 边距）与左下 2 个八度可演奏键盘；移动端 < 768px 为顶部 48vh 宽裕 3D 舞台（管风琴占约 92% 宽）、3×2 视角网格、触控键盘与零重叠标签面板，触控目标 >= 44px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化博物馆级 Three.js 3D 建筑管风琴与暗调大教堂音乐厅：对称五区鎏金深橡木琴壳（左右 16' 斑锡低音塔、阶梯中音列、中央 8' 主音冠塔、后排闭口橡木 Bourdon 与水平黄铜 Trumpet 簧管，总计 64 根以上渐变音管及内置上升发光气柱）、柔光雕刻木质演奏台配 25 键 3D 键盘与 5 枚机械拉杆、侧方玻璃窗内脉动楔形风箱，外围衬以深石拱柱与暖琥珀高窗光束。

## 形状与圆角
- 圆角规范：精雕建筑级圆角：外层控制栏 14px，音栓卡片与频谱视口 10px，工程仪表与琴键倒角 6px，相机与音栓状态胶囊 999px。（规范档位：`full`）

## 动效语言
- 平滑阻尼 OrbitControls（enableDamping: true，dampingFactor: 0.06）配合 800ms 三次缓入缓出镜头切换，涵盖六大建筑视角。
- 发声 3D 音管内部实时升腾发光气柱与谐波光环，按激活音栓融合光色，松键后与大教堂 RT60 混响尾音同步柔缓衰减。
- 实体 3D 机械联动：2 个八度 3D 琴键下压、机械音栓拉杆沿橡木侧板向前物理滑出（260ms 弹簧曲线）、表情百叶开合及楔形风箱随复音风量持续呼吸。
- 温暖高窗光束中缓缓浮游的细微教堂尘埃微粒（prefers-reduced-motion 下自动静止）。
- 60fps 实时谐波 FFT 频谱柱与风压指针，由 Web Audio AnalyserNode 驱动并在静音时切换精准数学谐波模型。

## 品牌语气
宏伟庄重、音乐厅级典藏奢华与严谨声学精密感并重——温润鎏金工艺与清晰实验室遥测平衡融合，拒绝廉价浮夸或拥挤堆砌。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-pipe-organ-cathedral-acoustics-lab · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
