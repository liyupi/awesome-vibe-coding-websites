---
name: "3D 水晶圣诞音乐盒"
name_en: "3D Crystal Christmas Music Box"
colors:
  midnight_sapphire_velvet: "#090D16"
  obsidian_case_panel: "#121725"
  champagne_brass: "#E3BE74"
  cut_crystal_ice: "#B5DBFF"
  velvet_ruby: "#BF3444"
  porcelain_ivory: "#F5F0E6"
typography:
  atelier_display_mark_engraved_brass_plaque_melody_titles: { family: "Cinzel", weights: [500, 600, 700] }
  controls_customizer_drawer_gift_sharing_copy: { family: "Inter", weights: [400, 500, 600] }
  mainspring_tension_bpm_note_pitches_camera_labels: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "全视口 1440x900 珠宝盒展台：52px 半透明黑曜石顶栏（`[ATELIER_NAME]`、镜头预设、水晶典藏色卡、「编排旋律」、「铭刻礼物」、「分享与导出」）、毫无遮挡的居中 3D 水晶音乐盒视口，以及精致的底部制表级播控条（触感长按/点击「拧动发条」按钮 + 主发条张力仪表 `%`、「播放 / 暂停」、曲目下拉选择、「盒盖开/合」开关、「自动上链」、音效开关）。390x844 移动端保持璀璨 3D 音乐盒视觉主导地位，下方紧凑排列两行控制坞。"
radius: "刻面奢华几何：6px 斜角 HUD 按钮、12px 悬浮玻璃抽屉、999px 黄铜指示胶囊。"
---

# 3D 水晶圣诞音乐盒 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **午夜蓝宝石绒** `#090D16` — 深邃珠宝盒展厅背景
- **黑曜石表壳面板** `#121725` — 悬浮 HUD、编曲网格与抽屉表面
- **香槟黄铜** `#E3BE74` — 发条滚筒、上链钥匙、铭牌刻字与激活态音钉
- **切面水晶冰蓝** `#B5DBFF` — 玻璃高光棱边、雪花棱镜与音符火花
- **丝绒红宝石** `#BF3444` — 丝带点缀与分享礼物主按钮
- **瓷白象牙** `#F5F0E6` — 清晰高对比标题与铭刻文字可读性

## 字体排版
- **工坊展示字标、黄铜铭牌刻字与曲目名称** — Cinzel（OFL），字重 500/600/700。请自托管字体文件。
- **控制组件、定制抽屉与礼物分享文案** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **发条张力百分比、BPM 速度、音高标记与机位标签** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：全视口 1440x900 珠宝盒展台：52px 半透明黑曜石顶栏（`[ATELIER_NAME]`、镜头预设、水晶典藏色卡、「编排旋律」、「铭刻礼物」、「分享与导出」）、毫无遮挡的居中 3D 水晶音乐盒视口，以及精致的底部制表级播控条（触感长按/点击「拧动发条」按钮 + 主发条张力仪表 `%`、「播放 / 暂停」、曲目下拉选择、「盒盖开/合」开关、「自动上链」、音效开关）。390x844 移动端保持璀璨 3D 音乐盒视觉主导地位，下方紧凑排列两行控制坞。
- 圆角：刻面奢华几何：6px 斜角 HUD 按钮、12px 悬浮玻璃抽屉、999px 黄铜指示胶囊。

## 动效语言
- 由主发条张力实时驱动的音钉黄铜滚筒、咬合齿轮、飞轮调速器与驯鹿旋转木马平滑运转。
- 每一声合成清音响起的精准毫秒，对应精钢音齿产生肉眼可见的弹性弯曲并绽放金色星尘尾迹。
- 顺滑的铰链水晶盒盖开合动画，联动 Web Audio 低通声学暖度滤波调制。

## 视觉与图像风格
100% 程序化 Three.js PBR 切面水晶折射、拉丝黄铜机芯、瓷器小雕像、Canvas 铭刻铭牌与飘浮光尘。

## 品牌语气
高级制表珠宝奢华美学：澄澈水晶焦散、拉丝黄铜精密质感、幽深静谧的天鹅绒夜色与晶莹剔透的八音盒清音。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-crystal-christmas-music-box · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
