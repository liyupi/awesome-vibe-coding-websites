---
name: "互动课程幻灯片"
name_en: "Interactive Lesson Slides"
colors:
  paper: "#F6F0E2"
  panel: "#FFFBF1"
  line: "#DDD2BA"
  ink: "#25302A"
  muted: "#5E695D"
  board: "#1F4A3C"
  board_deep: "#173A2F"
  console: "#122B23"
  chalk: "#F3F0E3"
  chalk_dim: "#B9C9B8"
  marker: "#F5CF3A"
  mint: "#8FD3A8"
  clay: "#E58E73"
  sky: "#9CCBE0"
  ledge: "#C8B48F"
typography:
  display_slide_headlines_big_numbers_lesson_name_in_the_outline_line_height_1_02_tracking_0_01em: { family: "Fraunces Variable", weights: [500, 600] }
  text_ui_body_copy_quiz_options_chosen_for_classroom_legibility_line_height_1_45: { family: "Atkinson Hyperlegible", weights: [400, 700] }
  mono_editor_console_slide_numbers_kickers_keyboard_keys_kickers_are_uppercase_with_0_08em_tracking: { family: "JetBrains Mono Variable", weights: [400, 600] }
spacing: "4px 基础单位。应用外壳：大纲侧边栏展开 280px、收起 60px；控制栏高 56px；舞台四周留白 24px。在 1280x720 幻灯片画布内：外边距 64px，主区块间距 32px，组内间距 16px。画布字号：常规标题 56px，封面大标题 88px，题目 38px，正文 24px，选项 22px，眉标 18px，代码 18px。"
radius: "幻灯片表面顶部两角 14px，底部与木槽衔接处直角；卡片、输入框与选项行 10px；按钮 8px；标签胶囊与批注工具条为全圆角胶囊；幻灯片照片 6px 并带 10px Panel 白边。"
---

# 互动课程幻灯片 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **讲义纸白** `#F6F0E2` — 舞台四周的应用底色
- **卡片暖白** `#FFFBF1` — 侧边栏、控制栏、测验选项卡与浮层
- **纸线浅棕** `#DDD2BA` — 纸面上的细分隔线与面板边框
- **墨深绿** `#25302A` — 纸面与面板上的主文字
- **灰苔绿** `#5E695D` — 纸面上的辅助文字
- **黑板绿** `#1F4A3C` — 粉笔绿幻灯片舞台主底色
- **深板绿** `#173A2F` — 黑板上的代码编辑器背景与内嵌面板
- **终端墨绿** `#122B23` — 控制台输出面板
- **粉笔白** `#F3F0E3` — 黑板上的标题、文字与图解线条
- **淡粉笔灰** `#B9C9B8` — 黑板上的辅助文字与代码注释
- **粉笔黄** `#F5CF3A` — 唯一强调色：当前页、主按钮、活动柱条、下划线；其上文字为墨深绿
- **薄荷绿** `#8FD3A8` — 仅用于正确反馈（必配对勾图标）及代码字符串高亮
- **陶土红** `#E58E73` — 仅用于错误反馈与报错（必配叉号图标）及代码数字高亮
- **天空蓝** `#9CCBE0` — 仅用于手写批注色板，绝不用于界面控件
- **木槽棕** `#C8B48F` — 幻灯片底部的 6px 粉笔槽条

## 字体排版
- **展示字体：幻灯片大标题、大数字、大纲课程名；行高 1.02，字距 -0.01em** — Fraunces Variable（OFL），字重 500/600。请自托管字体文件。
- **正文字体：界面、正文、测验选项，专为课堂易读性精选；行高 1.45** — Atkinson Hyperlegible（OFL），字重 400/700。请自托管字体文件。
- **等宽字体：编辑器、控制台、页码、眉标、键盘按键；眉标全大写配 0.08em 字距** — JetBrains Mono Variable（OFL），字重 400/600。请自托管字体文件。

## 间距与圆角
- 间距：4px 基础单位。应用外壳：大纲侧边栏展开 280px、收起 60px；控制栏高 56px；舞台四周留白 24px。在 1280x720 幻灯片画布内：外边距 64px，主区块间距 32px，组内间距 16px。画布字号：常规标题 56px，封面大标题 88px，题目 38px，正文 24px，选项 22px，眉标 18px，代码 18px。
- 圆角：幻灯片表面顶部两角 14px，底部与木槽衔接处直角；卡片、输入框与选项行 10px；按钮 8px；标签胶囊与批注工具条为全圆角胶囊；幻灯片照片 6px 并带 10px Panel 白边。

## 动效语言
- 翻页使用 180ms ease-out 淡入并沿翻页方向轻移 12px。应用外壳其余部分保持静止。
- 进度条宽度在 240ms 内缓动过渡。大纲中的当前页指示条瞬间切换，无过渡动画。
- 测验反馈时，已选选项播放一次 320ms 的 Mint 或 Clay 向外光环脉冲，解析面板在 160ms 内淡入。
- 封面标题下的 Marker SVG 下划线通过 stroke-dashoffset 在 600ms 内绘制一次；分步器柱条采用 220ms transform 位移过渡；第 9 页对比柱条首次出现时在 400ms 内生长一次。
- 在 prefers-reduced-motion: reduce 下关闭上述所有动效（含分步器自动播放），所有状态变更即时生效。

## 视觉与图像风格
同一组纪实风格温暖课堂摄影，低角度窗光、橡木课桌、布面精装书与绿色黑板，用于第 1、2、12 页及讲师头像。照片如实拍冲印相片贴在黑板上，配 10px Panel 边框、轻微倾角与两条 CSS 绘制的半透明纸胶带。所有图解均为原创内联 SVG，带粗糙粉笔笔触（在 Chalk 描边上应用 scale=2 的 feTurbulence 加 feDisplacementMap 滤镜）。黑板背景带微弱粉笔擦痕：两层 4% 透明度的 Chalk 大径向渐变叠加一层 5% 透明度的内联 SVG feTurbulence 噪点。不使用任何人物卡通插画。

## 品牌语气
温润的课堂编辑风。像一位好老师在讲话：平实、具体、鼓励人心、带一点冷幽默。短句为主，用具体数字说话，杜绝职场腔与感叹号。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/interactive-lesson-slides · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
