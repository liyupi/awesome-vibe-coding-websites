---
name: "3D 交响音乐厅声学体验馆"
name_en: "3D Symphony Concert Hall Acoustics"
colors:
  walnut_shadow: "#120D0A"
  mahogany_hud: "#211711"
  honeyed_birch: "#D9A15B"
  velvet_crimson: "#8F1D2C"
  stage_lamp_glow: "#FFE7B8"
  acoustic_wave_cyan: "#5EEAD4"
typography:
  hall_wordmark_concert_program_title: { family: "Cormorant Garamond", weights: [600, 700] }
  seat_selectors_movement_tabs_mixer_controls: { family: "Inter", weights: [400, 500, 600] }
  rt60_reverb_time_2_1s_bpm_db_meters_timecode: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "全出血 1440x900 音乐厅剧场视口：精致 50px 顶栏（`[HALL_NAME]`、5 组座席机位、3 段乐章、`声学射线`、`导出`）、璀璨金色 3D 大厅主体，以及底部悬浮四声部管弦乐混音台（`播放/暂停`、`弦乐`、`木管`、`铜管`、`定音鼓`、`速度` 及实时 `RT60 混响` 徽章）。移动端 390x844 将金色管风琴与舞台清晰框定在触控控件上方。"
radius: "温润建筑精工倒角：6px 混音胶囊、12px 桃花心木玻璃坞座。"
---

# 3D 交响音乐厅声学体验馆 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **胡桃深影** `#120D0A` — 深邃建筑级演奏厅暗部底色
- **桃花心木 HUD** `#211711` — 半透明控制顶栏与混音台坞座
- **蜜色桦木金** `#D9A15B` — 声学天花云板、管风琴音管与激活高亮
- **丝绒绯红** `#8F1D2C` — 阶梯式包厢座椅与播放交响乐主按钮
- **谱灯暖辉** `#FFE7B8` — 温暖白炽乐谱台灯光晕与衬线大标题
- **声波青光** `#5EEAD4` — 可切换的 3D 声波传播扩散环

## 字体排版
- **音乐厅字标与演出曲目标题** — Cormorant Garamond（OFL），字重 600/700。请自托管字体文件。
- **座席选择、乐章标签与混音台控件** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **RT60 混响时间（2.1s）、BPM、dB 电平表与时间码** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：全出血 1440x900 音乐厅剧场视口：精致 50px 顶栏（`[HALL_NAME]`、5 组座席机位、3 段乐章、`声学射线`、`导出`）、璀璨金色 3D 大厅主体，以及底部悬浮四声部管弦乐混音台（`播放/暂停`、`弦乐`、`木管`、`铜管`、`定音鼓`、`速度` 及实时 `RT60 混响` 徽章）。移动端 390x844 将金色管风琴与舞台清晰框定在触控控件上方。
- 圆角：温润建筑精工倒角：6px 混音胶囊、12px 桃花心木玻璃坞座。

## 动效语言
- 金色舞台灯光随激活的管弦乐声部同步脉动，并层层展开 3D 声波球壳。
- 在指挥台、前排池座与皇家包厢之间流畅阻尼推拉镜头。
- EQ 与混响遥测数据随座席位置切换即时响应更新。

## 视觉与图像风格
100% 程序化 Three.js 葡萄园音乐厅建筑、金色管风琴音管、温暖舞台灯光与 3D 声波可视化。

## 品牌语气
宏大欧陆爱乐厅温润格调：雕塑感蜜色原木、深邃丝绒绯红、温暖谱架灯晕与丰润共鸣和声。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-symphony-concert-hall-acoustics · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
