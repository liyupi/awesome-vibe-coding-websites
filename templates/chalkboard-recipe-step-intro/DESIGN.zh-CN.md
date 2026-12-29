---
name: "黑板手绘食谱步骤片头"
name_en: "Chalkboard Recipe Step Intro"
rounded: "full"
colors:
  matte_slate_blackboard: "#1B211E"
  deep_chalkboard_edge: "#121715"
  dusty_chalk_white: "#F4F2EA"
  butter_pastel_chalk: "#FDE68A"
  coral_pastel_chalk: "#FCA5A5"
  sage_chalk_leaf: "#A7C4B5"
  muted_slate_dust: "#94A39C"
  chalk_mint_confirm: "#34D399"
typography:
  expressive_hand_lettered_chalk_title_step_card_headings_daily_craft_pour_over: { family: "Caveat", weights: [500, 600, 700] }
  crisp_recipe_step_sub_captions_controls_popover_capsule_labels: { family: "Inter", weights: [400, 500, 600] }
  brew_ratio_badges_frame_counter_slide_over_code_drawer: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "全出血 100vw x 100dvh 哑光石板黑板（#1B211E）舞台，零滚动、零常驻顶栏/侧栏/底栏。1440x900 桌面端手绘花环框定约 88% 宽 × 84% 高黑板，上半区标题与滤杯热气、下半区三栏步骤卡；9:16 与 390x844 竖屏移动端重构为竖版黑板菜单（约 92% 宽 × 80% 高，胶囊上方预留 >= 72px 安全净空）。右下角唯一折叠胶囊距边缘 16px（高度 <= 40px）。"
radius: "三张步骤卡采用 14px 手绘双粉笔线圆角；右下角悬浮操作胶囊采用 999px 全胶囊圆角；控制/导出弹层采用 14px 圆角；输入框、预设与色板芯片采用 8px 圆角。"
---

# 黑板手绘食谱步骤片头 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **哑光石板黑板** `#1B211E` — 全出血 100dvh 经典墨绿石板教室与咖啡馆黑板底色，带细腻擦拭粉尘肌理
- **深黑板暗角边缘** `#121715` — 柔和外缘景深暗角与步骤卡片内凹底色对比
- **粉笔尘白** `#F4F2EA` — 主手写标题、手绘步骤卡框线、手冲滤杯涂鸦与袅袅热气线条
- **鹅黄粉彩** `#FDE68A` — 温暖鹅黄粉笔高光、当前激活步骤柔光、植物浆果圆点与做法徽章
- **珊瑚粉彩** `#FCA5A5` — 灵动珊瑚粉笔动态勾选、步骤编号（01、02、03）与手绘丝带点缀
- **鼠尾草叶粉绿** `#A7C4B5` — 框定黑板四角的手绘植物花环叶片与弯曲连接步骤箭头
- **柔和石板粉灰** `#94A39C` — 克重比例微说明、黑板擦粉雾薄晕与细腻粉笔辅助虚点
- **薄荷粉笔确认绿** `#34D399` — 激活胶囊状态高亮与代码抽屉复制确认色

## 字体排版
- **表现力手写粉笔主标题与步骤卡标题（DAILY CRAFT · POUR OVER）** — Caveat（OFL），字重 500/600/700。请自托管字体文件。
- **清晰步骤副说明、控制弹层与胶囊标签** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **冲煮比例徽章、帧数计与右侧滑出代码抽屉** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：全出血 100vw x 100dvh 哑光石板黑板（#1B211E）舞台，零滚动、零常驻顶栏/侧栏/底栏。1440x900 桌面端手绘花环框定约 88% 宽 × 84% 高黑板，上半区标题与滤杯热气、下半区三栏步骤卡；9:16 与 390x844 竖屏移动端重构为竖版黑板菜单（约 92% 宽 × 80% 高，胶囊上方预留 >= 72px 安全净空）。右下角唯一折叠胶囊距边缘 16px（高度 <= 40px）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化高 DPI HTML5 Canvas 2D 哑光石板黑板（#1B211E）配真实干粉笔擦拭粉尘肌理、手绘植物花环、手冲滤杯与热气涂鸦、三张步骤卡配粉彩勾选与弯箭头及 Caveat 手写排版。零外部照片或商标。

## 形状与圆角
- 圆角规范：三张步骤卡采用 14px 手绘双粉笔线圆角；右下角悬浮操作胶囊采用 999px 全胶囊圆角；控制/导出弹层采用 14px 圆角；输入框、预设与色板芯片采用 8px 圆角。（规范档位：`full`）

## 动效语言
- 严格由流逝秒数 t 驱动的确定性 60fps 8.0 秒无缝循环（480 帧，支持 0.5x–2.0x 变速），经由 renderChalkboardFrame(ctx, w, h, t, config) 纯函数计算并对外暴露 window.__vfSeek(t)，保证首尾一致。
- 关键第 0 帧即刻温暖呈现（0.00s–1.20s）：手绘植物花环、DAILY CRAFT · POUR OVER 粉笔主标题、袅袅热气以及 3 张步骤卡（Grind、Bloom、Pour）与弯箭头在 t = 0.00s 即清晰可见。
- 三步顺序粉笔勾选与曲线箭头流转（0.40s–6.40s）：三张步骤卡依次以鹅黄高亮并手绘珊瑚粉笔勾选（#FCA5A5），弯曲虚线箭头在卡片间跃动传导并在最终步绽放粉笔星芒。
- 持续上升咖啡热气与花环轻摆（0.00s–8.00s）：三缕干粉笔热气按周期正弦谐波自手冲壶缓缓升腾，同时四角花环叶片轻柔呼吸。
- 三步齐亮定格与无缝复位（6.40s–8.00s）：三步齐亮停留后柔和复位回 t = 0.00s 第 1 步激活态；遵循 prefers-reduced-motion: reduce 时确定性定格于 t = 5.60s。

## 品牌语气
温暖手作精品咖啡馆氛围——哑光石板黑板粉尘、柔和鹅黄与珊瑚粉笔笔触、灵动手绘植物涂鸦与清晰教学节奏。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/chalkboard-recipe-step-intro · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
