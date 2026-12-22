---
name: "建筑公司网站"
name_en: "Construction Company Website"
colors:
  scaffold_white: "#F7F8F9"
  mist: "#EDF0F2"
  card: "#FFFFFF"
  blueprint: "#1F3A5F"
  blueprint_deep: "#162B47"
  blueprint_mist: "#E4EAF2"
  ink: "#23272C"
  slate: "#5B6670"
  safety: "#F26B21"
  safety_deep: "#D5560E"
  rule: "#D9DEE3"
  good: "#2F855A"
typography:
  display_h1_h2_service_names_project_names_from_prices_the_wordmark_barlow_condensed_sturdy_and_workmanlike: { family: "Barlow Condensed", weights: [500, 600] }
  text_and_ui_body_eyebrows_buttons_forms_captions_tabular_numerals_for_prices_and_spans: { family: "Barlow", weights: [400, 600, 700] }
spacing: "8px 基础单位。容器最大宽度 1200px 居中，左右内边距桌面端 48px、平板 32px、640px 以下 20px。12 列网格，列间距 24px。区块垂直内边距桌面端 100px、1024px 以下 76px、640px 以下 60px。字阶：H1 clamp(44px, 6.6vw, 84px) Barlow Condensed 600 大写、行高 0.98；H2 clamp(30px, 4vw, 50px) Condensed 600 大写；服务名 Condensed 600 22px；起步价 Condensed 600 24px 安全橙等宽数字；导语 Barlow 400 17.5px / 1.65 90% Ink；正文 15.5px / 1.7（max-width 64ch）；眉标 Barlow 700 12px 大写 letter-spacing 0.18em Slate；图注 13px Slate。按钮：高 52px，Barlow 700 14px 大写 letter-spacing 0.06em。主按钮：Blueprint 填充、Card 文字。报价 CTA：Safety 填充、Card 文字。次按钮：1px Ink 描边。输入框：高 50px、1px Rule 边框、Card 填充、聚焦 Blueprint 边框。全局焦点环：2px Blueprint 轮廓外扩 3px 偏移。"
radius: "卡片、按钮、输入框、标签与照片均为 4px——图纸般的利落转角。仅胶囊标签与筛选芯片使用 999px。"
---

# 建筑公司网站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **脚手架白** `#F7F8F9` — 全局页面背景色。
- **浅灰雾** `#EDF0F2` — 交替区块背景（服务、流程）、芯片底色、悬停填充。
- **卡片白** `#FFFFFF` — 项目卡片、报价面板、已提交状态面板。
- **蓝图深蓝** `#1F3A5F` — 主色调：标题文字、主按钮、已选芯片、步骤编号、焦点轮廓环。
- **深蓝图** `#162B47` — 悬停与按下态、页脚背景色。
- **蓝图雾** `#E4EAF2` — 已选芯片浅底、图标底托、尺寸刻度。
- **墨灰** `#23272C` — 正文文字、图标颜色。
- **岩灰** `#5B6670` — 次要文字、说明文字、眉标、不可用状态。
- **安全橙** `#F26B21` — 唯一强调色：报价 CTA、起步价、激活态筛选、尺寸数字、聚焦视觉点缀。
- **深安全橙** `#D5560E` — CTA 悬停与按下态。
- **标尺线** `#D9DEE3` — 1px 细线、卡片边框、输入框边框、蓝图网格线。
- **达标绿** `#2F855A` — 资质对勾、已提交对勾、质保说明。

## 字体排版
- **展示体：H1、H2、服务名、项目名、起步价、文字标识 — Barlow Condensed，扎实利落的工程气质** — Barlow Condensed（OFL），字重 500/600。请自托管字体文件。
- **正文与界面：正文、眉标、按钮、表单、说明文字；价格与工期使用等宽数字** — Barlow（OFL），字重 400/600/700。请自托管字体文件。

## 间距与圆角
- 间距：8px 基础单位。容器最大宽度 1200px 居中，左右内边距桌面端 48px、平板 32px、640px 以下 20px。12 列网格，列间距 24px。区块垂直内边距桌面端 100px、1024px 以下 76px、640px 以下 60px。字阶：H1 clamp(44px, 6.6vw, 84px) Barlow Condensed 600 大写、行高 0.98；H2 clamp(30px, 4vw, 50px) Condensed 600 大写；服务名 Condensed 600 22px；起步价 Condensed 600 24px 安全橙等宽数字；导语 Barlow 400 17.5px / 1.65 90% Ink；正文 15.5px / 1.7（max-width 64ch）；眉标 Barlow 700 12px 大写 letter-spacing 0.18em Slate；图注 13px Slate。按钮：高 52px，Barlow 700 14px 大写 letter-spacing 0.06em。主按钮：Blueprint 填充、Card 文字。报价 CTA：Safety 填充、Card 文字。次按钮：1px Ink 描边。输入框：高 50px、1px Rule 边框、Card 填充、聚焦 Blueprint 边框。全局焦点环：2px Blueprint 轮廓外扩 3px 偏移。
- 圆角：卡片、按钮、输入框、标签与照片均为 4px——图纸般的利落转角。仅胶囊标签与筛选芯片使用 999px。

## 动效语言
- 缓动曲线：--ease-out cubic-bezier(0.22, 0.61, 0.36, 1) 用于显现与画廊重排；--ease-io cubic-bezier(0.65, 0, 0.35, 1) 用于表单切换。沉稳利落、绝不拖泥带水。
- 显现：由 <Reveal> 包裹的模块起始为 opacity 0、translateY(12px)，进入视口 12% 时以 650ms --ease-out 落定（Motion whileInView，viewport once）。同级元素错峰 65ms。
- 首屏：项目照片在 2000ms 内由 1.03→1.0 缩放；H1 上浮 14px；眉标下方绘出一条带安全橙刻度数字的尺寸标尺线，仅绘制一次。
- 服务卡片：悬停时一条 2px 蓝图深蓝横线自左向右滑出，同时起步价轻跳上抬 2px。
- 画廊筛选：卡片采用 Motion 布局 popLayout（200ms 退出 / 380ms 滑移）；实时计数交叉淡变；空状态显示「该分类暂无项目——作品集每周都在更新。」
- 项目卡片：悬停上浮 3px，分类芯片填充为蓝图深蓝。
- 施工流程：连接线随区块滚动自上而下绘制；步骤编号依序弹跳显现。
- 报价表单：选中芯片时由蓝图雾转为蓝图深蓝填充（150ms）；校验未通过时轻晃 4px 并显示内联提示；提交后以 300ms --ease-io 切换为 Sent 视图——代码绘制的安全橙「已排单」工单印章以 -6deg→-2deg 旋转落印，展示「收到，[NAME]。」「我们将在两个工作日内致电，预约上门踏勘。」，回显所选类型/预算，并附预填原内容的「修改需求」按钮。状态持久化至 localStorage。
- 链接：.link-draw 在悬停与 focus-visible 时于 250ms 内绘出 1px currentColor 下划线。
- prefers-reduced-motion: reduce — 关闭缩放、绘线、重排与落印；所有元素静态就位；保留颜色与边框悬停状态。在 index.css 中使用 CSS @media，并在组件中结合 Motion 的 useReducedMotion。

## 视觉与图像风格
六张实景摄影均为本模板同风格定制：清澈日光、考究完工工艺与诚实的施工细节——仅呈现无品牌的通用工具与建材，无任何 Logo。工地主管肖像为 AI 生成的虚构人物（腋下夹安全帽、手持图纸）——供真实公司日后替换自家主管照片。照片中无可读文字或标牌。每张照片均采用 object-fit: cover 搭配「素材」给定的 object-position，4px 圆角，无阴影。图注为 Barlow 13px Slate。代码绘制元素：favicon、尺寸标尺分隔线、工单印章、芯片与筛选圆点。图标仅使用 lucide-react，描边宽度 2。

## 品牌语气
地道施工方口吻：句式简短、数字确凿、自信而不浮夸，再带一句关于工地灰尘的冷幽默。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/construction-company-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
