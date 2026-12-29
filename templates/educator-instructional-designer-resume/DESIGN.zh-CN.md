---
name: "教育者与教学设计师履历"
name_en: "Educator Instructional Designer Resume"
rounded: "none"
colors:
  sunlit_linen: "#F7F2E8"
  atelier_cream: "#FFFDF8"
  deep_forest_teal: "#114B47"
  terracotta_clay: "#B84A2C"
  sunlit_ochre: "#E2AA49"
  espresso_ink: "#1C2522"
  sage_graphite: "#4D5E59"
  linen_rule: "#DDD3C0"
typography:
  sunlit_editorial_display_serif: { family: "Newsreader", weights: [400, 500, 600, 700] }
  humanist_ui_curriculum_body_sans: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  syllabus_codes_mastery_telemetry_catalog_indices: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "在 max-w-[1180px] 居中编辑容器内建立均衡的出版物节奏，移动端 20px / 桌面端 44px 水平留白，各区块间距 72px–96px 并由等宽编号眉标与 1px #DDD3C0 结构细线衔接，卡片内部保持 24px–32px 舒展内边距。"
radius: "克制温润的纸面几何圆角：画册卡片、蓝图容器与按钮采用 4px–6px 圆角；制图铭牌与等宽目录标签采用 2px 利落边角；999px 全胶囊圆角仅保留给紧凑的轨道切换与筛选标签。"
---

# 教育者与教学设计师履历 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖阳亚麻** `#F7F2E8` — 网站主体暖阳亚麻纸面编辑画布底色
- **工作室奶白** `#FFFDF8` — 悬浮课程卡片、大纲面板、教学法卡片、咨询弹窗与 A4 纸面容器底色
- **深林青绿** `#114B47` — 核心主色表面，用于首屏建筑课程蓝图铭牌底色、大纲轨道选中胶囊、主按钮及 SVG 完课率柱状图
- **窑烧陶土** `#B84A2C` — 温暖辅助强调色，用于首屏眉标装饰线、掌握度提升数值标牌、导航当前项下划线、SVG 能力跃升折线及工作坊预约触发按钮
- **暖光赭黄** `#E2AA49` — 明亮制图点缀色，用于深青铭牌上的角标定位刻度、罗盘环线、认证徽记及 SVG 辅助遥测圆弧
- **浓缩墨咖** `#1C2522` — 高对比度主标题衬线文字、正文段落及清晰深色印刷墨色
- **鼠尾草灰墨** `#4D5E59` — 课程副标题、合作院校元数据、任期标注及图表注释文字
- **亚麻细线** `#DDD3C0` — 1px 结构分隔线、案例账本细线、表格横线与轻微制图纸框线

## 字体排版
- **暖阳编辑展示衬线体** — Newsreader（OFL），字重 400/500/600/700。请自托管字体文件。
- **人文界面与课程正文无衬线体** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **课程编号、掌握度数据与目录索引等宽体** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：在 max-w-[1180px] 居中编辑容器内建立均衡的出版物节奏，移动端 20px / 桌面端 44px 水平留白，各区块间距 72px–96px 并由等宽编号眉标与 1px #DDD3C0 结构细线衔接，卡片内部保持 24px–32px 舒展内边距。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的出版制图与教学架构 SVG 矢量工艺：深林青绿 HeroBlueprintPlate 课程脚手架罗盘与交互遥测圆环、随轨道与单元联动的 MasteryImpactChartSvg 完课率与掌握度对比图表、教学法框架卡片内的四幅极简几何示意图、顶栏翻开书册与圆规几何徽章，以及利落的 Lucide 图标——零图库照片、零外部图片 URL。

## 形状与圆角
- 圆角规范：克制温润的纸面几何圆角：画册卡片、蓝图容器与按钮采用 4px–6px 圆角；制图铭牌与等宽目录标签采用 2px 利落边角；999px 全胶囊圆角仅保留给紧凑的轨道切换与筛选标签。（规范档位：`none`）

## 动效语言
- 所有区块加载即默认可见，绝不使用 opacity:0 或 clip-path 滚动显隐陷阱；大纲轨道切换、SVG 掌握度柱形与折线形变、课程详情侧滑抽屉以及工作坊大纲手风琴均采用利落的 180ms–240ms cubic-bezier(0.22, 1, 0.36, 1) 缓动。
- 首屏深林青绿课程蓝图铭牌在点击学段透镜时平滑驱动径向罗盘遥测圆弧动画，悬停时轻微旋转外圈制图刻度线（在 prefers-reduced-motion 下优雅禁用）。
- 可选的 Web Audio API 轻柔纸张滴答声与温润木琴确认和声默认静音，仅在用户主动点击顶栏音效开关后触发。

## 品牌语气
温润明朗、严谨学术、条理清晰且扎根教学一线——在学术深度与亲和的工作室编辑质感之间取得平衡。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/educator-instructional-designer-resume · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
