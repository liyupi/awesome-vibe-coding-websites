---
name: "街机游戏工作室落地页"
name_en: "Arcade Game Studio Landing Page"
colors:
  night_navy: "#0b0d1f"
  screen_black: "#05060f"
  cabinet_panel: "#141836"
  bezel_edge: "#2a2f5c"
  hot_magenta: "#ff2e88"
  phosphor_green: "#39ff8a"
  score_amber: "#ffb627"
  phosphor_white: "#e6e8ff"
  dim_lavender: "#8a8fb8"
  far_skyline: "#1b1f4a"
typography:
  display_headings_buttons_nav_hud_labels_scores_always_uppercase_letter_spacing_0_04em: { family: "Press Start 2P", weights: [400] }
  body_paragraphs_card_descriptions_form_text_fine_print_sentence_case_base_size_22px_desktop_20px_mobile_line_height_1_25: { family: "VT323", weights: [400] }
spacing: "4px 像素基准单位，所有尺寸均为 4 的倍数。容器最大宽 1240px，左右内边距 32px（720px 以下为 20px）。区块上下内边距桌面端 120px / 移动端 72px。网格间距桌面端 32px / 移动端 20px。展示字号：H1 为 clamp(26px, 4vw, 52px)、行高 1.3；H2 为 clamp(18px, 2.4vw, 28px)；标签与按钮 12px；Canvas HUD 文字 8px。"
radius: "全站圆角为 0。边角仅通过阶梯像素缺口呈现「伪圆角」：以四向 box-shadow 构成 4px 外环（0 -4px 0 0、0 4px 0 0、-4px 0 0 0、4px 0 0 0，取边框色），令四角像素镂空。全站唯一真正的弧度是 CRT 玻璃屏幕：border-radius 18px / 14px。"
---

# 街机游戏工作室落地页 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **深夜藏蓝** `#0b0d1f` — 页面主背景（--bg）
- **荧幕漆黑** `#05060f` — Canvas 夜空、跑马灯底带、硬边投影、品红按钮文字（--screen）
- **机台面板** `#141836` — 机台边框、高分榜、卡带卡片与表单面板（--panel）
- **边框靛灰** `#2a2f5c` — 像素阶梯边框、分隔线、游戏地面（--edge）
- **霓虹品红** `#ff2e88` — 唯一主强调色：主按钮、机台灯牌标题辉光、悬停投影、报错文字（--magenta）
- **荧光翠绿** `#39ff8a` — 次强调色：现已发售状态、成功提示、地面高亮顶线、闪烁光标、新纪录高亮（--green）
- **计分琥珀** `#ffb627` — 仅用于小面积高光：分数、统计数字、开发中状态、提灯与月亮（--amber）
- **荧光浅白** `#e6e8ff` — 主文字与星空像素点（--ink）
- **淡薰衣灰** `#8a8fb8` — 次要文字、占位提示与烟囱障碍物（--muted）
- **远景天际** `#1b1f4a` — 游戏背景与工作室像素插画中的远方城市剪影

## 字体排版
- **展示字体：标题、按钮、导航、HUD、标签、分数（英文全大写，字距 0.04em）** — Press Start 2P（OFL），字重 400。请自托管字体文件。
- **正文字体：段落、卡带说明、表单文本、小字附注（常规大小写，桌面端基准 22px / 移动端 20px，行高 1.25）** — VT323（OFL），字重 400。请自托管字体文件。

## 间距与圆角
- 间距：4px 像素基准单位，所有尺寸均为 4 的倍数。容器最大宽 1240px，左右内边距 32px（720px 以下为 20px）。区块上下内边距桌面端 120px / 移动端 72px。网格间距桌面端 32px / 移动端 20px。展示字号：H1 为 clamp(26px, 4vw, 52px)、行高 1.3；H2 为 clamp(18px, 2.4vw, 28px)；标签与按钮 12px；Canvas HUD 文字 8px。
- 圆角：全站圆角为 0。边角仅通过阶梯像素缺口呈现「伪圆角」：以四向 box-shadow 构成 4px 外环（0 -4px 0 0、0 4px 0 0、-4px 0 0 0、4px 0 0 0，取边框色），令四角像素镂空。全站唯一真正的弧度是 CRT 玻璃屏幕：border-radius 18px / 14px。

## 动效语言
- 按钮（.px-btn）：4px 阶梯像素环配 6px 硬边投影（环外底部 0 10px 0 0 #05060f）。悬停：translateY(-2px)。按下：translateY(6px) 并移除投影，呈现真实下压手感。过渡为 80ms steps(2)。
- 机台屏幕 CRT 闪烁：通过 ::after 浮层以 steps(3) 在 0.18s 内让透明度于 0.96 与 1 之间无限循环。另有一条 80px 高的亮带（rgba(230,232,255,0.05) 线性渐变）每 7s 自上而下匀速滚动扫描。
- 全页扫描线：固定定位且 pointer-events:none 的浮层（repeating-linear-gradient 0–2px 透明、2–3px rgba(0,0,0,0.18)），透明度 0.5，层级位于除高分署名弹窗外的一切元素之上。
- 闪烁提示文本（按空格开始、光标、倒计时）：以 steps(1) 每 1s 在透明度 1 与 0 之间切换。
- 区块标题在首次进入视口时逐字打出（IntersectionObserver，阈值 0.4）。字符在 400ms 内依次显现，末尾跟随绿色方块光标闪烁 3 次后消失。
- 卡带卡片以 4 步阶梯（steps(4)）在 320ms 内从 translateY(24px) 透明度 0 落位显现，每张卡片交错延迟 80ms。
- 跑马灯轨道容纳两份完整内容副本，以 40s 线性无限循环执行 translateX(0 → -50%)，鼠标悬停时暂停。
- 订阅成功彩屑：代码生成 24 颗 8×8 像素方块（品红、翠绿、琥珀、荧光白）自按钮以随机角度迸发，受重力下落飞行 60–140px 并在 900ms 内淡出。
- 工作室统计数字在首次可见时，于 600ms 内分 10 个离散步阶从 0 递增到目标值。
- prefers-reduced-motion: reduce 下关闭屏幕闪烁、滚动亮带、闪烁文字、逐字打字（直接显现全文）、卡片逐格入场、跑马灯滚动（条目静态居中换行排列）、彩屑、数字递增、Canvas 震屏与结束闪白。静态扫描线与暗角保留。游戏仍可正常游玩，但绝不自动开局且星空不再闪烁。

## 视觉与图像风格
全部画面均为代码绘制的原创像素艺术：sprites.ts 中的字符串点阵负责 Canvas 精灵，SVG <rect> 点阵（shape-rendering crispEdges）负责卡带封面画、工作室像素场景、像素硬币标志、跑马灯星标以及方向键与手势提示图标。严格限定使用上述调色板。角色造型原创抽象，不与任何现有游戏角色、精灵或图块雷同。不使用任何照片或位图。

## 品牌语气
俏皮、温暖而笃定。大字展示行采用经典街机机台口吻（投币开玩、玩家 1 就绪、是否继续？），正文采用平易近人的短句。绝不油滑世故，绝不官僚商业化。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/arcade-game-studio-landing-page · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
