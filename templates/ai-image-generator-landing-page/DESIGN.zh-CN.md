---
name: "AI 图像生成器落地页"
name_en: "AI Image Generator Landing Page"
colors:
  void: "#0B0B10"
  panel: "#12121A"
  raised: "#1A1A25"
  lifted: "#15141F"
  line: "#FFFFFF14"
  line_strong: "#FFFFFF26"
  text: "#F2F0EC"
  muted: "#A3A1AD"
  faint: "#6B6977"
  violet: "#8E6CFF"
  orchid: "#C86BD8"
  coral: "#FF7A59"
  mint: "#5BD6A0"
  accent_gradient: "linear-gradient(100deg, #8E6CFF 0%, #C86BD8 50%, #FF7A59 100%)"
typography:
  display_h1_clamp_40px_5_4vw_76px_line_height_1_02_letter_spacing_0_035em_weight_650_h2_clamp_34px_4vw_54px_line_height_1_06_letter_spacing_0_03em_weight_600_card_titles_22px_weight_600_big_numbers: { family: "Bricolage Grotesque Variable", weights: [500, 600, 650, 700] }
  text_body_16px_1_6_subheads_17_18px_nav_14px_buttons_14_15px_weight_600: { family: "DM Sans Variable", weights: [400, 500, 600] }
  mono_prompt_text_seeds_section_labels_12px_letter_spacing_0_14em_uppercase_credit_numbers_chips: { family: "JetBrains Mono Variable", weights: [400, 500, 600] }
spacing: "8px 基准网格。主容器最大宽度 1200px，左右内边距 24px（640px 以下为 20px）。区块上下内边距桌面端 112px、移动端 80px。12 列网格，间距 20-48px。区块标题模块下方留白 56px。卡片内边距 24-32px。"
radius: "Bento 磁贴、图像面板、对比滑块框架与定价卡片 24px；步骤卡片与常见问题卡片 20px；提示词框 20px；画廊磁贴 16px；小缩略图 10px；面板内部输入框 14px；所有按钮、标签胶囊、切换标签与开关均采用全胶囊圆角（999px）。"
---

# AI 图像生成器落地页 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **虚空黑（void）** `#0B0B10` — 页面主背景、渐变按钮上的文字色
- **深幕面板（panel）** `#12121A` — 卡片、磁贴、提示词框底层背景、标签胶囊
- **抬升底色（raised）** `#1A1A25` — 输入框、悬停填充、透明棋盘格深色方格
- **突出底色（lifted）** `#15141F` — 高亮推荐的创作者方案背景
- **细分割线（line）** `#FFFFFF14` — 细边框与分隔线（8% 透明度白色）
- **强分割线（line-strong）** `#FFFFFF26` — 玻璃面板边框、图像外框、描边幽灵按钮（15% 透明度白色）
- **主文字（text）** `#F2F0EC` — 主要文字、浅色按钮、对比滑块竖线
- **次文字（muted）** `#A3A1AD` — 正文文案、导航链接、标签
- **弱文字（faint）** `#6B6977` — 图注、脚注、等宽元信息标签
- **紫罗兰（violet）** `#8E6CFF` — 渐变起点、环境光晕、光标追光
- **兰花紫（orchid）** `#C86BD8` — 渐变中段色
- **珊瑚橙（coral）** `#FF7A59` — 渐变终点、区块眉标、错误提示、「渲染中」状态
- **薄荷绿（mint）** `#5BD6A0` — 仅用于成功状态与付费方案勾选图标
- **强调渐变（accent gradient）** `linear-gradient(100deg, #8E6CFF 0%, #C86BD8 50%, #FF7A59 100%)` — 克制使用：主按钮、聚焦外环、输入光标、高亮定价方案边框、H1/H2 强调词组与关键数字的渐变文字

## 字体排版
- **展示字体：H1 clamp(40px, 5.4vw, 76px) 行高 1.02 字距 -0.035em 字重 650；H2 clamp(34px, 4vw, 54px) 行高 1.06 字距 -0.03em 字重 600；卡片标题 22px 字重 600；大数字** — Bricolage Grotesque Variable（OFL），字重 500/600/650/700。请自托管字体文件。
- **正文字体：正文 16px/1.6，副标题 17-18px，导航 14px，按钮 14-15px 字重 600** — DM Sans Variable（OFL），字重 400/500/600。请自托管字体文件。
- **等宽字体：提示词正文、随机种子、区块眉标（12px，字距 0.14em，全大写）、积分数字、标签胶囊** — JetBrains Mono Variable（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：8px 基准网格。主容器最大宽度 1200px，左右内边距 24px（640px 以下为 20px）。区块上下内边距桌面端 112px、移动端 80px。12 列网格，间距 20-48px。区块标题模块下方留白 56px。卡片内边距 24-32px。
- 圆角：Bento 磁贴、图像面板、对比滑块框架与定价卡片 24px；步骤卡片与常见问题卡片 20px；提示词框 20px；画廊磁贴 16px；小缩略图 10px；面板内部输入框 14px；所有按钮、标签胶囊、切换标签与开关均采用全胶囊圆角（999px）。

## 动效语言
- 首屏循环：30ms/字符打字，停留 450ms，1400ms 生成进度条伴随流光，1200ms easeInOutCubic WebGL 噪声溶解变形，2600ms 展示期伴随 1.00 -> 1.04 缓速放大，12ms/字符倒序清除；离开视口或标签页隐藏时暂停。
- 提示词框内的渐变闪烁光标（1s steps）。
- 提示词框上的光标跟随紫罗兰光晕与渐变边框光环；Bento 磁贴上的柔和白色指针聚光灯（仅限支持悬停的设备）。
- 滚动入场：向上淡入 24px，时长 0.6s，缓动 [0.22, 1, 0.36, 1]，仅触发一次，错峰间隔 0.05-0.1s。
- 画廊：悬停时磁贴上浮 4px、图像放大至 1.04，提示词浮层淡入；筛选切换使用 Motion 布局弹簧重排。
- 前后对比滑块：首次进入视口时执行一次性手柄左右轻扫提示；支持指针与键盘拖拽控制。
- 切换计费周期时定价数字滑动切换；常见问题答案支持高度展开动画；底部 CTA 拼贴背景缓慢漂移。
- prefers-reduced-motion：关闭打字、着色器缩放、流光、光晕、提示轻扫、布局动画与背景漂移；首屏直接显示完整提示词并提供手动「下一条提示词」按钮，图像瞬间切换。

## 视觉与图像风格
六张风格统一的生成图像：具摄影写实感的电影级数字渲染，黄昏天光配深紫阴影与暖珊瑚高光，轻柔薄雾与发光实景光源，画面中无人物、无文字。它们同时作为首屏溶解目标、步骤与 Bento 配图、前后对比主体、画廊磁贴与底部模糊 CTA 拼贴素材。另有四张画廊磁贴为同紫罗兰/兰花紫/珊瑚橙色系的代码绘制抽象画布艺术。所有界面示意（提示词框、标签、开关、导出面板、批量表格）均以 HTML/CSS 构建。严禁使用图库照片、真实人脸与品牌 Logo。

## 品牌语气
克制、自信、务实。句子简短、动词平实、数据真实可感（渲染耗时、像素尺寸、积分消耗）。绝不使用「革命性」「释放潜能」「魔法般」等浮夸词汇；让成品图像与实时提示词本身说话。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/ai-image-generator-landing-page · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
