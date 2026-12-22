---
name: "动态图形解说落地页"
name_en: "Motion Graphics Explainer Landing Page"
colors:
  tomato: "#FF5A36"
  cobalt: "#2341FF"
  cream: "#FFF4E0"
  ink: "#14110F"
typography:
  display_page_headings_numerals_and_all_kinetic_type_in_the_film_weight_800_only_width_75_font_stretch_for_kinetic_type_big_numerals_and_the_poster_headline_width_100_for_the_wordmark_and_section_headings_letter_spacing_0_02em_line_height_0_92_h2_clamp_40px_6vw_88px_h3_clamp_32px_4vw_56px: { family: "Bricolage Grotesque Variable", weights: [800] }
  text_body_copy_18px_1_55_16px_on_phones_captions_and_buttons_at_weight_600_form_fields_at_500: { family: "Instrument Sans Variable", weights: [400, 500, 600] }
  mono_timecode_chapter_numbers_and_labels_kickers_small_print_13px_uppercase_with_0_06em_letter_spacing_tabular_figures_14px_for_the_timecode: { family: "DM Mono", weights: [400, 500] }
spacing: "采用 8px 基础单位。内容容器最大宽度 1200px，基于 12 列网格与 24px 列间距；桌面端左右内边距 48px，手机端 16px。区块之间桌面端间距 144px，手机端 80px。通栏色带（数据、预约、页脚）左右顶边铺满，内部嵌套内容容器。短片舞台始终保持 16:9 比例，采用 1600 × 900 单位坐标系（下文记为 u）。"
radius: "几何规整且高度统一：按钮与输入框采用全胶囊圆角（999px）；播放器画框与功能面板 28px；页面卡片 20px；短片内任务卡片 16u；复选框 8u。轮廓描边统一为实心墨黑，页面 3px、舞台 6u。禁用任何形式的阴影，包括偏移硬阴影。"
---

# 动态图形解说落地页 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **番茄红** `#FF5A36` — 大面积色场与核心图形：圆点（代表人声）、短片第 4 章底色、主推定价卡片、预约区块、主按钮以及时间轴已播放段。番茄红上的文字始终为墨黑。绝不作为奶油白背景上的文字色使用。
- **钴蓝** `#2341FF` — 大面积色场与核心图形：短片第 2 章底色、首屏半圆装饰、对勾方块、数据色带、截止日任务卡、主标题第二行、奶油白背景上的链接与焦点环。钴蓝上的文字始终为奶油白。绝不作为墨黑或番茄红上的文字色使用。
- **奶油白** `#FFF4E0` — 页面主背景、短片第 1、3、5 章底色、卡片底色、日程列，以及钴蓝与墨黑上的全部文字色。
- **墨黑** `#14110F` — 奶油白与番茄红上的全部文字色、所有描边轮廓（页面 3px，舞台 6 单位）、声波条、杂事任务卡、播放器控制栏以及页脚底色。

## 字体排版
- **展示体：页面标题、超大数字及短片内全部动态文字。仅使用字重 800。动态文字、大号数字与海报主标题采用宽度 75%（font-stretch）；字标与区块标题采用宽度 100%。字距 -0.02em，行高 0.92。H2 clamp(40px, 6vw, 88px)，H3 clamp(32px, 4vw, 56px)。** — Bricolage Grotesque Variable（OFL），字重 800。请自托管字体文件。
- **正文体：正文 18px / 行高 1.55（手机端 16px），字幕与按钮字重 600，表单输入框字重 500。** — Instrument Sans Variable（OFL），字重 400/500/600。请自托管字体文件。
- **等宽体：时间码、章节编号与标签、眉标、页脚小字。13px 大写字母配 0.06em 字距与等宽数字；时间码 14px。** — DM Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：采用 8px 基础单位。内容容器最大宽度 1200px，基于 12 列网格与 24px 列间距；桌面端左右内边距 48px，手机端 16px。区块之间桌面端间距 144px，手机端 80px。通栏色带（数据、预约、页脚）左右顶边铺满，内部嵌套内容容器。短片舞台始终保持 16:9 比例，采用 1600 × 900 单位坐标系（下文记为 u）。
- 圆角：几何规整且高度统一：按钮与输入框采用全胶囊圆角（999px）；播放器画框与功能面板 28px；页面卡片 20px；短片内任务卡片 16u；复选框 8u。轮廓描边统一为实心墨黑，页面 3px、舞台 6u。禁用任何形式的阴影，包括偏移硬阴影。

## 动效语言
- 节拍体系：整部短片锚定在 120 BPM 网格上（每拍 0.5 s，每小节 2 s，共 30 小节）。每次动作均起始于 0.25 s 的整数倍，章节切换与重音敲击严格落在小节线上，每一拍动作之后至少保留 0.5 s 停顿再进入下一个想法。
- 缓动词表按角色严格分工，不得混用：入场 power4.out；退场 power3.in；任何位置移动或尺寸缩放 power4.inOut；弹出 back.out(1.7)；落位回弹 back.out(3)；机械扫描与计数器 linear 或 power1。禁用弹性（elastic）、弹跳（bounce）或随机缓动。
- 时长按角色划分：微交互反馈 0.2 至 0.3 s；文字入场 0.5 s；位移动画 0.7 至 0.8 s；色场圆擦过渡 1.0 s。交错间隔（stagger）控制在 0.05 至 0.125 s。
- 无动机不运动：分镜中的每一段补间都对应明确语义（按下、收拢、归类）。严禁无意义漂浮、呼吸缩放、视差、抖动或装饰性旋转。短片中唯一的环境持续运动是第 1 章漫谈碎词的缓慢旋转，因为「打转」正是该章节的核心意象。
- 场景之间必须通过形态变换衔接，绝不使用硬切或叠化淡入淡出：上一场景的主图形扩张为下一场景的底色（圆形擦除），或通过 MorphSVG 变形为下一场景的主角元素。颜色切换采用瞬间硬切或不超过 0.15 s 的填充过渡，避免画面残留浑浊的中间混合色。
- 动态文字（Kinetic type）逐词或逐行从 clip-path 矩形裁剪框中向上升起入场，退场时滑回裁剪框内。文字绝不整块原地淡入、绝不模糊、绝不做乱码字符跳动。
- 短片之外的页面动效高度克制：区块标题首次进入视口时从裁剪框向上升起一次（0.6 s power4.out，逐行交错 0.06 s）；按钮悬停时在 150 ms 内反转填充与文字色，按下时下沉 2px；FAQ 面板高度以 0.35 s power3.inOut 补间展开收起。禁止滚动搓擦动画、平滑滚动劫持库或滚动锁定。
- 移动端性能：在 390 × 844 尺寸的中端手机上，短片与功能循环均须稳定保持 60 fps。仅对 transform、opacity、fill 与 stroke-dashoffset 做动画；禁用滤镜、模糊、混合模式或 CSS mask；Canvas 设备像素比上限锁为 2；单个场景 SVG 元素不超过 150 个；当播放器可见面积低于 30% 时自动暂停，且仅运行当前位于屏幕内的功能循环。
- 减弱动态模式：当开启 prefers-reduced-motion: reduce 时，页面无任何自动播放的动画。短片切换为五帧静态分镜故事板（见对应区块说明），功能面板展示静止关键帧，标题直接原地呈现，FAQ 无补间直接展开，且永不创建音频引擎。页面打开期间需实时响应媒体查询状态变化。

## 视觉与图像风格
全部视觉元素均由代码绘制：内联 SVG 绘制图形与文字，单块 Canvas 绘制语音声波。无任何照片、外部插画、视频、GIF 或位图文件。图形词表限定为：圆、半圆、四分之一圆、胶囊、圆角正方形、圆角竖条与对勾。每一帧短片与每一个页面区块都应像丝网印刷海报一样构图：两三个大尺幅扁平几何块、与图形等量齐观的超大字号、充沛的奶油白底色，允许图形彼此叠压并出血延伸至画框边缘。严格仅用四种纯色：无第五色、无淡化色阶、不用透明度混色、无渐变、无纹理、无 3D。常驻角色阵容：「圆点」（番茄红实心圆，象征人声）、「声波条」（墨黑圆角竖条，象征声音）、「对勾方块」（钴蓝圆角正方形配奶油白对勾，象征已完成任务）以及「任务卡」（带简短标签的圆角矩形）。[BRAND] 标识即为内嵌墨黑对勾的番茄红圆点。

## 品牌语气
明快、笃定、略带幽默。短句为主，动词直白，不用感叹号，拒绝官腔套话。短片文案应像动态设计师的分镜脚本：一拍一个想法，说完即止。

---
灵感来源：Post about a motion-graphics explainer film drawn entirely in code by an AI model from a short prompt（作者 @MatthewBerman） — https://agihunt.info/en/p/1a1c1b7a7367252d9ae2c698d71
— VibeFather 原创提示词 · https://vibefather.ai/t/motion-graphics-explainer-landing-page · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
