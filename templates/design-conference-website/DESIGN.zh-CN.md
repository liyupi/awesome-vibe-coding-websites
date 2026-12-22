---
name: "设计会议网站"
name_en: "Design Conference Website"
colors:
  paper: "#F3EFE6"
  shade: "#E7E1D4"
  ink: "#141414"
  mute: "#6E6A62"
  signal: "#FF4A1C"
  signal_deep: "#D93A12"
typography:
  display_poster_headline_section_titles_speaker_names_prices_big_times: { family: "Anybody Variable", weights: [300, 600, 800, 900] }
  body_paragraphs_bios_faq_answers_buttons: { family: "Inter Variable", weights: [400, 500, 600] }
  mono_meta_rows_labels_track_names_marquee_map_labels_session_times_on_mobile: { family: "JetBrains Mono", weights: [400, 700] }
spacing: "12 栏网格，最大宽度 1440px，左右内边距桌面端 40px / 移动端 20px，栏间距 24px。各区块以全出血 2px 油墨黑细线分隔，上下内边距桌面端 120px / 移动端 72px，卡片内边距 24px。每区块以 SectionHead 开场：信号朱红编号（Anybody 900，20px，如「02」）接 Anybody 800（font-stretch 85%、全大写、clamp(40px, 6vw, 88px)、行高 0.9）标题，下方 32px 间距配 2px 油墨黑线。"
radius: "全站 0px 直角：按钮、卡片、芯片、弹窗与输入框均为锐利直角。仅有的圆形元素出现在图形视觉中（英雄区圆盘、抽象肖像几何体、地图坐标点）。"
---

# 设计会议网站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **纸张米白** `#F3EFE6` — 除油墨黑区块外全站页面背景色
- **浅灰纸** `#E7E1D4` — 讲者肖像底色、日程休息行底色、地图陆地与卡片悬停背景色
- **油墨黑** `#141414` — 全部文字、2px 分隔线与边框、跑马灯与页脚背景色、激活标签页背景色
- **柔炭灰** `#6E6A62` — 次要文字：头衔、元信息标签、时长与地图街名标注
- **信号朱红** `#FF4A1C` — 全站唯一强调色：主按钮、英雄区叠印圆盘（multiply）、区块编号、售罄印章、地图坐标点、CTA 色带背景与焦点环
- **深朱红** `#D93A12` — 仅用于信号朱红按钮的悬停状态

## 字体排版
- **展示字体（海报主标题、区块标题、讲者姓名、票价、大号起始时间）** — Anybody Variable（OFL），字重 300/600/800/900。请自托管字体文件。
- **正文字体（段落、讲者简介、FAQ 回答、按钮）** — Inter Variable（OFL），字重 400/500/600。请自托管字体文件。
- **等宽字体（元信息行、标签、分会场名、跑马灯、地图标注、移动端议程时间）** — JetBrains Mono（OFL），字重 400/700。请自托管字体文件。

## 间距与圆角
- 间距：12 栏网格，最大宽度 1440px，左右内边距桌面端 40px / 移动端 20px，栏间距 24px。各区块以全出血 2px 油墨黑细线分隔，上下内边距桌面端 120px / 移动端 72px，卡片内边距 24px。每区块以 SectionHead 开场：信号朱红编号（Anybody 900，20px，如「02」）接 Anybody 800（font-stretch 85%、全大写、clamp(40px, 6vw, 88px)、行高 0.9）标题，下方 32px 间距配 2px 油墨黑线。
- 圆角：全站 0px 直角：按钮、卡片、芯片、弹窗与输入框均为锐利直角。仅有的圆形元素出现在图形视觉中（英雄区圆盘、抽象肖像几何体、地图坐标点）。

## 动效语言
- 海报主标题：逐字包裹 span；桌面端 pointermove 驱动 requestAnimationFrame，依据光标与字心距离 d 及 t = 1 − smoothstep(0, 360px, d) 计算 font-variation-settings：wght = 300 + 600·t、wdth = 60 + 80·t，每帧以 0.14 系数缓动逼近；光标移出后回落至 wght 300、wdth 60。
- 在 (pointer: coarse) 设备或 4 秒无指针移动时，启用主标题垂直中线上的虚拟光标左右往返扫描，7 秒完成一周期（x = centre + sin(time) · half width）。
- 主标题字号自适应：加载与窗口缩放时计算 font-size，确保全字处于 wght 900 / wdth 140 满宽状态仍完整贴合容器（上限 300px），绝不折行或溢出。
- 区块显现：SectionHead 与各区首块在可见 20% 时（Motion whileInView，once: true）以 600ms ease [0.2, 0.7, 0.2, 1] 上浮 24px 淡入。
- 跑马灯：油墨黑底色带，单轨重复渲染两份内容，40s linear infinite 从 translateX(0) 滚至 -50%，悬停暂停。
- 按钮：悬停切为深朱红（油墨黑按钮切为信号朱红）且箭头右移 4px（150ms）；focus-visible 显示 3px 信号朱红轮廓（偏移 3px）。
- 减弱动态效果：主标题定格 wght 800 / wdth 100 且停用光标追踪，跑马灯静态换行，关闭显现动画，地图直接呈现全貌，日程与手风琴瞬时切换。

## 视觉与图像风格
零照片、零位图。全部图形纯代码绘制：英雄区圆盘（CSS）、由讲者姓名种子生成的抽象几何肖像（SVG）、会场街道地图（内联 SVG）与 favicon（SVG）；图标仅用 lucide-react。朱红图形与油墨黑元素采用 mix-blend-mode: multiply 实现双色套印般的深红黑叠印效果。

## 品牌语气
自信、冷幽默且态度鲜明，仿佛设计师写给同行的印刷海报。短句干脆，给出具体数字，绝不堆砌吹捧热词，不使用感叹号。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/design-conference-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
