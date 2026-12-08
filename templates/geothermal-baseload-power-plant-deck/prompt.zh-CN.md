> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 地热基载发电厂演示文稿

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一份 10 页、16:9 的增强型地热基载电力融资路演幻灯片，面向 [BRAND]（'[ROUND_BADGE]'、'[TECH_THESIS]'、'[HERO_METRIC]'）。将深部地球地质工程图与交互式井深热力探索器（Well-Depth Thermal Explorer）以及实时 AI 数据中心 PPA LCOE 财务模拟器相结合。

- 受众：气候基础设施基金、超大规模数据中心电力采购方、项目融资银行，以及深科技 B 轮投资者。
- 目标：证明下一代定向钻井与二元闭环地热技术，能够在电网受限的 AI 数据中心走廊正下方，以具有竞争力的 LCOE 直接提供稳定、零碳的 24/7 基载电力。
- 基调：工业地球能源专著风格——权威的深色玄武岩工程精度、发光的岩浆-热力焦点，以及可融资的项目融资严谨性。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 使用清晰、确定性的内联 SVG 构建所有地质剖面图、地下井示意图、鸭曲线图和财务条形图（零外部图像或 CDN 依赖）。
  - 在 src/index.css 中包含一个专用的 @media print 样式表，隐藏交互式 HUD/模态框/注释，并以 16:9 横向、break-after: page 干净地打印全部 10 张幻灯片。

## 变量
- [BRAND] — 地热能公司名称（默认：“CalderaCore Energy”）。虚构的深科技地热品牌
- [BRAND_SLUG] — 小写域名标识（默认：“calderacore”）。用于 IR 电子邮件地址
- [ROUND_BADGE] — 融资轮次眉标（默认：“Series B · $125M Baseload Expansion”）。机密演示文稿徽章
- [TECH_THESIS] — 核心钻井与闭环主题（默认：“5.2 km Super-Hot Rock Closed-Loop · 97% Capacity Factor”）。主视觉技术副标题
- [HERO_METRIC] — 主要 LCOE 与已签约 MW（默认：“$44/MWh Levelized Cost · 380 MW Data-Center PPAs”）。主视觉商业证明
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/geothermal-baseload-power-plant-deck（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/geothermal-baseload-power-plant-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
