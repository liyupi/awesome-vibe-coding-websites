---
name: "人体心脏如何工作"
name_en: "How the Human Heart Works"
colors:
  aubergine_ground: "#16081A"
  aubergine_panel: "#26102C"
  hairline: "#4B2A55"
  cobalt: "#1F4BFF"
  cobalt_wall: "#0F2A9E"
  cobalt_text: "#7F9CFF"
  scarlet: "#FF1F3D"
  scarlet_wall: "#A80F2A"
  scarlet_text: "#FF4A5E"
  muscle: "#6A1B45"
  muscle_line: "#8E2A5A"
  phosphor: "#39FF88"
  leaflet: "#FFE6D6"
  lung_tissue: "#2A1033"
  text: "#F8EEF4"
  muted_text: "#C9B6CE"
typography:
  display_h1_and_section_headings_sentence_case_line_height_1_02_h1_is_84px_on_desktop_and_42px_on_mobile_section_headings_are_56px_and_34px: { family: "Gloock", weights: [400] }
  text_body_at_18px_with_line_height_1_6_step_captions_buttons_at_15px_weight_600: { family: "Hanken Grotesk Variable", weights: [400, 500, 600] }
  instrument_eyebrows_diagram_labels_readouts_and_table_numbers_12_14px_uppercase_with_0_08em_tracking_for_labels_the_rate_readout_is_64px_weight_500: { family: "Martian Mono Variable", weights: [400, 500] }
spacing: "8px 基准。页面最大宽度 1320px，桌面端左右留白 40px，移动端 16px。区块上下内边距桌面端 120px，移动端 72px。区块之间通过 1px #4B2A55 细线分隔，不采用交替背景色。"
radius: "卡片与步骤面板 14px。按钮与标签芯片为全圆角胶囊形。波形条为直角且全宽贯通屏幕左右边缘。"
---

# 人体心脏如何工作 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **深茄紫底色** `#16081A` — 页面背景与英雄区底色；同时用作绯红与荧光绿填充上的文字颜色
- **茄紫面板** `#26102C` — 卡片、步骤面板与波形条背景色
- **细线紫** `#4B2A55` — 边框、分隔线与滑块刻度线
- **钴蓝** `#1F4BFF` — 心腔与血管内的低氧血填充色
- **钴蓝管壁** `#0F2A9E` — 钴蓝侧血管管壁描边色
- **钴蓝文字** `#7F9CFF` — 深色背景上的钴蓝侧文字与亮粒子色
- **绯红** `#FF1F3D` — 心腔与血管内的富氧血填充色
- **绯红管壁** `#A80F2A` — 绯红侧血管管壁描边色
- **绯红文字** `#FF4A5E` — 深色背景上的绯红侧文字
- **心肌紫红** `#6A1B45` — 心肌壁填充色
- **心肌线条** `#8E2A5A` — 心脏外轮廓与肌纤维斜纹线色
- **荧光绿** `#39FF88` — 心电波形、电信号火花、滑块手柄、激活态与主 CTA 按钮填充色
- **瓣叶浅杏** `#FFE6D6` — 瓣膜瓣叶与铰链圆点颜色
- **肺叶深紫** `#2A1033` — 肺部填充色，搭配 #6B4A78 描边
- **正文白** `#F8EEF4` — 标题与正文文字色
- **柔灰紫** `#C9B6CE` — 次要文字与图注颜色

## 字体排版
- **展示字体：H1 与区块标题，正常句式大小写，行高 1.02；H1 桌面端 84px、移动端 42px；区块标题桌面端 56px、移动端 34px** — Gloock（OFL），字重 400。请自托管字体文件。
- **正文字体：正文 18px 行高 1.6、步骤说明文字、按钮 15px 字重 600** — Hanken Grotesk Variable（OFL），字重 400/500/600。请自托管字体文件。
- **仪表等宽字体：眉标、图解标注、实时读数与表格数字，标签 12–14px 全大写、字距 0.08em；速率主读数 64px 字重 500** — Martian Mono Variable（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：8px 基准。页面最大宽度 1320px，桌面端左右留白 40px，移动端 16px。区块上下内边距桌面端 120px，移动端 72px。区块之间通过 1px #4B2A55 细线分隔，不采用交替背景色。
- 圆角：卡片与步骤面板 14px。按钮与标签芯片为全圆角胶囊形。波形条为直角且全宽贯通屏幕左右边缘。

## 动效语言
- src/model.ts 中的节律模型（秒，R 波峰值 t = 0）：RR = 60 / rate；Ts = 0.16 + 0.12 * RR（收缩期）；Td = RR - Ts（舒张期）；PR = 0.06 + 0.08 * min(1, RR)；Tic = 0.05；Tir = min(0.07, 0.25 * Td)；Tf = RR - PR - Ts - Tir（充盈期）。
- 五个阶段顺序：1 收缩启动（0 至 Tic）；2 射血期（Tic 至 Ts）；3 舒张松弛（Ts 至 Ts + Tir）；4 快速充盈（Ts + Tir 至 RR - PR）；5 心房补压（RR - PR 至 RR）。
- 心室缩放系数 v：F = 0.74 + 0.22 * (1 - exp(-Tf / 0.05))，E = F + 0.04。阶段 1 保持 E；阶段 2 缓入缓出缩至 0.74；阶段 3 保持 0.74；阶段 4 按 0.74 + 0.22 * (1 - exp(-tau / 0.05)) 充盈；阶段 5 由 F 缓出升至 E。高心率下充盈被压缩，心室充盈幅度肉眼可见减小。
- 心房缩放系数 a：除阶段 5 外恒为 1；阶段 5 时 a = 1 - 0.12 * sin(pi * x)（x 为 0 到 1 进度）。
- 瓣膜开合度（0 到 1）：入口瓣膜（三尖瓣、二尖瓣）在阶段 1 前 0.03 s 从 1 降至 0，阶段 2–3 保持 0，阶段 4 前 min(0.04, Tf) 从 0 升至 1，阶段 5 保持 1；出口瓣膜（肺动脉瓣、主动脉瓣）在阶段 2 前 0.03 s 从 0 升至 1，阶段 3 前 min(0.03, Tir) 从 1 降至 0，其余为 0。
- 波形由高斯函数之和 A * exp(-((t' - c)^2) / (2 * s^2)) 合成（t' 折算至 -RR/2 至 RR/2）。P: A 0.15, c -PR, s 0.025；Q: A -0.12, c -0.025, s 0.009；R: A 1.0, c 0, s 0.011；S: A -0.22, c 0.028, s 0.011；T: A 0.30, c Ts - 0.05, s 0.045。
- 调节速率时保留当前周期进度比 (t / RR) 防止跳帧，滑块输入在同一帧内即时生效。
- 电信号火花：t' = -PR - 0.02 至 -PR + 0.06 时，7 单位荧光绿圆点沿心房传导段移动（与 P 同步）；t' = -0.03 至 0.04 时沿室间隔与双分支移动（与 QRS 同步），途经节点闪烁且传导路径不透明度由 0.25 提亮至 1。
- 区块显现：标题与卡片借 ScrollTrigger 用 0.5s 上浮 16px 淡入（仅一次）；按钮按下缩放至 0.97；聚光暗化过渡 0.35s。
- prefers-reduced-motion：停止时钟，所有剖面图静态渲染，英雄区定格阶段 2 中点，波形绘制两段静止搏动，隐藏粒子，并在英雄区剖面图下方显示上一步/下一步按钮以切换五阶段；滚动步骤无过渡切换聚光与说明，血滴停在站点。

## 视觉与图像风格
无照片与外部下载图片。全部图形以纯代码绘制为扁平利落的解剖几何形状，心肌附带细腻斜纹：呈现现代科学版画的质感，严格依据本提示词坐标原创绘制，绝不描摹医学图谱或教材。若更换为其他 [TOPIC]，须在相同画布上用相同的平涂填充、双层管壁、斜纹、瓣叶色与荧光信号线绘制同样简洁的剖面图。

## 品牌语气
清晰、好奇且精准，如同站在白板前娓娓道来的好老师。多用短句与具象动词，不渲染夸张情绪，不戏剧化，且不提供任何医疗健康建议。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/how-the-human-heart-works · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
