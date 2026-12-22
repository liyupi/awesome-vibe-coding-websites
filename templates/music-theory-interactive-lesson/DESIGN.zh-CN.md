---
name: "乐理互动课"
name_en: "Music Theory Interactive Lesson"
colors:
  stage: "#1B0B4B"
  pit: "#120634"
  curtain: "#2A0F73"
  panel: "#351A8C"
  coral: "#FF5A47"
  acid: "#E6FF2E"
  text: "#F6F1FF"
  muted: "#C9BEF2"
  ivory_key: "#F1EBFF"
  pc_c: "#FF5A47"
  pc_g: "#FF8A2B"
  pc_d: "#FFC21F"
  pc_a: "#E6FF2E"
  pc_e: "#8CF23C"
  pc_b: "#2EE87F"
  pc_gb: "#1FE5C4"
  pc_db: "#29C9FF"
  pc_ab: "#6FA3FF"
  pc_eb: "#A98BFF"
  pc_bb: "#E872FF"
  pc_f: "#FF5CB0"
typography:
  display_headlines_chapter_numerals_chord_and_key_names_weight_800_line_height_1_04_letter_spacing_0_02em: { family: "Unbounded Variable", weights: [500, 800] }
  text_body_at_18px_desktop_and_16px_mobile_line_height_1_55_buttons_at_weight_700: { family: "Figtree Variable", weights: [400, 500, 700] }
  mono_note_names_on_keys_half_step_counts_score_key_caps_small_labels_at_12_to_14px_uppercase_with_0_08em_tracking_where_labels_are_words: { family: "JetBrains Mono Variable", weights: [500, 700] }
spacing: "基准单位 8px。页面容器最大宽度 1320px，桌面端左右留白 40px，移动端 16px。章节上下内边距桌面端 120px、移动端 72px。组件面板内边距桌面端 32px、移动端 16px。面板组间距 24px。"
radius: "面板 28px，卡片 20px，按钮与胶囊全圆角（999px），钢琴键顶部直角，白键底部 10px，黑键底部 6px。"
---

# 乐理互动课 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **深紫外 stage** `#1B0B4B` — 深紫外页面主底色；首屏遮罩色调与奇数章节底色
- **乐池黑紫 pit** `#120634` — 最深底色，用于顶栏、底部 Dock、页脚，以及所有高饱和亮色上的深色文字
- **幕布紫 curtain** `#2A0F73` — 高饱和紫罗兰底色，用于偶数章节
- **面板紫 panel** `#351A8C` — 互动组件面板与卡片底色
- **电光珊瑚 coral** `#FF5A47` — 电光珊瑚红：次级按钮、答错反馈、收尾横幅、第 1 章强调色，必须在首屏大面积呈现
- **酸柠檬黄 acid** `#E6FF2E` — 酸柠檬黄：主按钮、成就条、答对反馈、五度圈指针、焦点环，必须在首屏大面积呈现
- **主文字白 text** `#F6F1FF` — 暗色底上的正文与标题文字色
- **柔和紫灰 muted** `#C9BEF2` — 暗色底上的次级文字色
- **浅丁香白键 ivory-key** `#F1EBFF` — 浅丁香白自然钢琴白键
- **音级 C (pc-C)** `#FF5A47` — 音级 C
- **音级 G (pc-G)** `#FF8A2B` — 音级 G
- **音级 D (pc-D)** `#FFC21F` — 音级 D
- **音级 A (pc-A)** `#E6FF2E` — 音级 A
- **音级 E (pc-E)** `#8CF23C` — 音级 E
- **音级 B (pc-B)** `#2EE87F` — 音级 B
- **音级 F#/Gb (pc-Gb)** `#1FE5C4` — 音级 F#/Gb
- **音级 C#/Db (pc-Db)** `#29C9FF` — 音级 C#/Db
- **音级 G#/Ab (pc-Ab)** `#6FA3FF` — 音级 G#/Ab
- **音级 D#/Eb (pc-Eb)** `#A98BFF` — 音级 D#/Eb
- **音级 A#/Bb (pc-Bb)** `#E872FF` — 音级 A#/Bb
- **音级 F (pc-F)** `#FF5CB0` — 音级 F

## 字体排版
- **展示字：主标题、章节大编号、和弦与调性名称。字重 800，行高 1.04，字距 -0.02em。** — Unbounded Variable（OFL），字重 500/800。请自托管字体文件。
- **正文字：正文桌面端 18px、移动端 16px，行高 1.55；按钮字重 700。** — Figtree Variable（OFL），字重 400/500/700。请自托管字体文件。
- **等宽字：琴键音名、半音数、分数、键帽字母、12 至 14px 小标签（英文标签全大写配 0.08em 字距）。** — JetBrains Mono Variable（OFL），字重 500/700。请自托管字体文件。

## 间距与圆角
- 间距：基准单位 8px。页面容器最大宽度 1320px，桌面端左右留白 40px，移动端 16px。章节上下内边距桌面端 120px、移动端 72px。组件面板内边距桌面端 32px、移动端 16px。面板组间距 24px。
- 圆角：面板 28px，卡片 20px，按钮与胶囊全圆角（999px），钢琴键顶部直角，白键底部 10px，黑键底部 6px。

## 动效语言
- 舞台光束：每次按下首屏钢琴键时，一道与该音级同色的垂直光束自该键升至首屏顶部，宽 2 个键宽，线性渐变向上淡至透明，120 ms 内 scaleY 从 0 伸展至 1，随后 600 ms 淡出。多道光束可重叠出现。这是全站标志性效果。
- 按键反馈：被按下的琴键在 60 ms 内下沉 3px，填充变为对应音级色并泛起柔和同色外发光；松开后 140 ms 复原。
- 五度圈旋转：Motion 弹簧动画（stiffness 180，damping 22），沿最短路径吸附至最近的 30 度刻度。拖拽时直接跟随指针，每当新扇区经过指针即触发一次 tick()。扇区文字反向旋转以始终保持正向直立。
- 成就条：虚线边框内部在 350 ms 内自左向右填满酸柠檬黄，勾选图标弹簧弹出（scale 0.4 至 1），顶栏成就计数弹跳放大至 1.2 再回弹。
- 和弦切换：音符胶囊以 40 ms 错峰上移 8px 并淡入；和弦几何多边形通过弹簧（stiffness 140，damping 18）形变至新顶点。
- 滚动显影：章节文字与面板进入视口时在 500 ms 内上移 24px 并淡入，仅触发一次。
- 首屏待机光波：加载时一道持续 2.4 s 的光波自左向右扫过钢琴色带，仅播放一次且不出声。
- 在 prefers-reduced-motion 下：取消光束、待机光波与滚动显影；五度圈无弹簧直接跳转至目标角度；按键仅变色不位移。发声与全部互动组件仍正常工作。

## 视觉与图像风格
深夜演出舞台。四张同一拍摄风格的摄影图（紫外雾光、珊瑚红主光、细微酸柠檬黄点缀）营造首屏、讲师、晚间课堂与收尾横幅氛围。所有交互图形均用 SVG 与 HTML 绘制：钢琴、五度圈、和弦几何环与色带。乐器上不出现任何品牌标识。

## 品牌语气
生动、果敢、直白易懂，就像深夜小舞台上讲得透彻的好老师。句子简短，用日常语言描述声音听感，既不学院派，也不刻意卖萌。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/music-theory-interactive-lesson · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
