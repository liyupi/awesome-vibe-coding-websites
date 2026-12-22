---
name: "3D 大管风琴声学大教堂"
name_en: "3D Grand Pipe Organ Acoustic Cathedral"
colors:
  sanctuary_obsidian: "#0D0B0A"
  carved_oak: "#1A1613"
  burnished_brass: "#D8AA52"
  rose_sapphire: "#3B82F6"
  ivory_key: "#F7F2E8"
  stone_rule: "#2D2722"
typography:
  monumental_sanctuary_headings_and_opus_inscriptions: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  draw_stop_registration_labels_and_prelude_pickers: { family: "Inter", weights: [400, 500, 600] }
  pipe_footage_32_16_8_4_rt60_reverb_sec_active_pitch_hz_and_timecode: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "全视口 1440x900 圣殿舞台：顶部 48px 前奏曲/光影/机位/导出栏、中央主视觉 Three.js 大教堂管风琴视口、右侧 304px 拉栓配栓与声学抽屉（`8 枚音栓`、`增音箱 Swell`、`混响 RT60`、`实时 FFT`），以及底部 104px 可弹奏交互键盘 + 演奏回放栏。390x844 移动端将宏伟音管置于上方，下方切换弹奏/音栓/前奏曲选项卡。"
radius: "建筑传世克制比例：象牙/橡木控件 4px、抽屉面板 8px、拉栓圆钮 999px。"
---

# 3D 大管风琴声学大教堂 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **圣殿黑曜石** `#0D0B0A` — 主大教堂深色环绕底色
- **雕花橡木** `#1A1613` — 音栓拉杆侧板、琴台控制区与演奏栏
- **抛光古黄铜** `#D8AA52` — 激活音栓拉钮、发声音管光晕与导出 WebM 按钮
- **玫瑰蓝宝石** `#3B82F6` — 彩绘玻璃光影点缀与 FFT 谐波曲线
- **象牙琴键白** `#F7F2E8` — 主圣殿杂志感排版文字
- **建筑石线** `#2D2722` — 1px 细腻建筑分隔边框

## 字体排版
- **纪念碑式圣殿主标题与作品铭文** — Cormorant Garamond（OFL），字重 500/600/700。请自托管字体文件。
- **拉栓配栓标签与前奏曲选择器** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **音管尺数（32'/16'/8'/4'）、RT60 混响秒数、当前音高 Hz 与时间码** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：全视口 1440x900 圣殿舞台：顶部 48px 前奏曲/光影/机位/导出栏、中央主视觉 Three.js 大教堂管风琴视口、右侧 304px 拉栓配栓与声学抽屉（`8 枚音栓`、`增音箱 Swell`、`混响 RT60`、`实时 FFT`），以及底部 104px 可弹奏交互键盘 + 演奏回放栏。390x844 移动端将宏伟音管置于上方，下方切换弹奏/音栓/前奏曲选项卡。
- 圆角：建筑传世克制比例：象牙/橡木控件 4px、抽屉面板 8px、拉栓圆钮 999px。

## 动效语言
- 梯度黄铜与锡制音管随当前发声音高同步绽放柔和金色声学微光。
- 缓缓漂浮的体积彩窗光尘微粒与平滑的物理 3D 琴键下压动画。
- 庄严大气的大教堂电影镜头巡游，流畅掠过中殿、琴台与音管塔。

## 视觉与图像风格
100% 实时 Three.js 拱顶大教堂建筑、48 根梯度金属管风琴音管、雕花橡木琴台与彩绘玻璃光束。

## 品牌语气
庄严肃穆的建筑宏伟感：高耸拱顶石柱、熠熠生辉的抛光黄铜音管、温润共鸣的雕花橡木。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-grand-pipe-organ-acoustic-cathedral · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
