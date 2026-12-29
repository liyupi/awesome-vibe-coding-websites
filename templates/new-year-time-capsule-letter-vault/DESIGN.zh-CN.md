---
name: "新年时间胶囊信件密匣"
name_en: "New Year Time Capsule Letter Vault"
rounded: "full"
colors:
  sunlit_atelier_parchment: "#F2EAE0"
  heirloom_cotton_rag: "#FBF7F0"
  antique_walnut_blotter: "#2A1F19"
  archival_slate_ink: "#5A4B3F"
  burnished_brass: "#B98A3E"
  champagne_specular: "#E7CA8B"
  imperial_vermilion_wax: "#A42828"
  botanical_verdigris: "#2E5848"
  linen_hairline: "#D8C9B6"
typography:
  stationery_crest_titles_letter_salutation_handwritten_feel_italic_letter_prose_ceremonial_headlines: { family: "Cormorant Garamond", weights: [400, 500, 600, 700] }
  studio_navigation_inspector_tabs_promise_editor_controls_modal_settings: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  brass_combination_dial_numerals_dynamic_countdown_digits_vault_serial_numbers_hash_status: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "均衡的书房桌面布局（`max-w-[1320px] mx-auto px-4 sm:px-6 lg:px-8`），顶部配精炼的 60px 黄铜细线主栏，下方为不对称 12 列书桌舞台（7 列承载纯棉信笺折页，5 列承载机械黄铜密码盘与工艺控制台），1440×900 桌面首屏同框呈现，390×844 移动端以 20px 纵向节奏自然堆叠。"
radius: "还原实体文房精度：纯棉信笺 2px 毛边纸缘、胡桃木密匣 16px 倒角机箱、9999px 正圆旋转密码盘与有机熔融火漆廓形，以及 8px 内凹黄铜框表单控件。"
---

# 新年时间胶囊信件密匣 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖阳工坊羊皮纸** `#F2EAE0` — 主书房暖光桌面背景与页面外框画布
- **典藏纯棉毛边纸** `#FBF7F0` — 主交互触感纯棉信笺纸面与可打印书信载体
- **古董胡桃木皮垫** `#2A1F19` — 明线缝制皮革桌垫装饰、密匣外壳倒角与主高对比深墨文字
- **档案石板墨色** `#5A4B3F` — 信纸格线标注、次级书信元信息与控件说明（WCAG AA）
- **锻磨古黄铜** `#B98A3E` — 交互式旋转密码盘圆环、镌刻铭牌、锁芯卡扣与流金火漆基底
- **香槟金属高光** `#E7CA8B` — 放射拉丝黄铜镜面高光、烫金细线边框与刻度盘镌刻刻线
- **朱砂帝王火漆** `#A42828` — 光泽熔融火漆蜡印、丝带点缀与主仪式感封缄行动按钮
- **植物铜绿墨印** `#2E5848` — 年度承诺履约印章、松林火漆预设与解锁就绪指示色
- **亚麻细线** `#D8C9B6` — 细腻纯棉纸边描线、信纸书写横线与精致控件分割细线

## 字体排版
- **信笺徽章标题、书信称呼、斜体手写感正文与仪式大标题** — Cormorant Garamond（OFL），字重 400/500/600/700。请自托管字体文件。
- **工坊导航栏、检视标签、承诺编辑控件与弹窗设置** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **黄铜密码盘数字、动态倒计时数位、密匣编号与分享状态** — IBM Plex Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：均衡的书房桌面布局（`max-w-[1320px] mx-auto px-4 sm:px-6 lg:px-8`），顶部配精炼的 60px 黄铜细线主栏，下方为不对称 12 列书桌舞台（7 列承载纯棉信笺折页，5 列承载机械黄铜密码盘与工艺控制台），1440×900 桌面首屏同框呈现，390×844 移动端以 20px 纵向节奏自然堆叠。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯程序化 SVG 与 HTML5 Canvas 手工质感表面：内联 SVG feTurbulence 纯棉纸纤维肌理、无墨压凹双细线信笺框、36 格刻度放射拉丝黄铜密码盘、5 款矢量浮雕火漆纹章（北极星、月桂环、沙漏、蜡雕玫瑰、航海罗盘）、明线胡桃木皮桌垫纹理与离线 2x Canvas 典藏 PNG 合成引擎。

## 形状与圆角
- 圆角规范：还原实体文房精度：纯棉信笺 2px 毛边纸缘、胡桃木密匣 16px 倒角机箱、9999px 正圆旋转密码盘与有机熔融火漆廓形，以及 8px 内凹黄铜框表单控件。（规范档位：`full`）

## 动效语言
- 交互式旋转黄铜密码盘响应环形指针拖拽、鼠标滚轮与键盘方向键，配备弹簧阻尼惯性与 10 度游标刻度卡位（00 至 35）。
- 封缄时间胶囊执行 680ms 仪式序列：熔融火漆印章压感回弹落下，三枚黄铜锁销滑入槽位，信笺平滑折入档案信封。
- 碎蜡启封沿三条定制裂纹路径裂开 SVG 火漆并伴随金箔微粒，信封斜面盖通过 3D rotateX 透视弹簧物理掀开并展卷信纸。
- 采用 tabular-nums 的实时倒计时每秒清脆跳动并带克制黄铜脉冲，遵循 prefers-reduced-motion 保持沉静。
- 在 prefers-reduced-motion: reduce 模式下，所有弹簧动效、碎蜡粒子与 3D 翻盖折叠自动降级为干脆利落的即时淡入切换。

## 品牌语气
克制优雅的欧式精装书房与古典钟表工坊——暖阳纯棉毛边纸、明线暗胡桃木皮桌垫、放射拉丝黄铜五金、温润熔融火漆，以及真挚从容的书信文风。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/new-year-time-capsule-letter-vault · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
