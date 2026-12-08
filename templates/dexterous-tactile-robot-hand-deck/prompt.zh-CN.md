> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 灵巧触觉机器人手部演示文稿

请完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一份 10 页、16:9 的阳极氧化硬件专题研究报告风格、灵巧型 20 自由度触觉机器人手推介演示文稿，面向 [BRAND]（'[HARDWARE_SPEC]'、'[RAISE_BADGE]'、'[PAYBACK_METRIC]'）。包含一个可交互的 20-DOF 肌腱抓握与指尖触觉压力热力图 SVG、一张前臂线缆驱动蓝图剖视图，以及一个实时多班次工厂自动化回本建模器。

- 受众：深科技机器人基金、汽车与电子装配副总裁、物流自动化负责人，以及具身 AI 研究者。
- 目标：证明为何人类尺度的触觉力反馈能够解锁刚性平行夹爪无法触及的 70% 工厂任务，并以清晰的班次级回本测算作为支撑。
- 基调：瑞士精密医疗/机器人硬件风格——清爽的陶瓷白表面、精确的牛顿/毫秒遥测数据、外科手术般的朱红色力标注，以及零科幻陈词滥调。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/inter（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 将桌面端 1440x900 视口严格锁定为无溢出的 16:9 舞台，支持 Left/Right/Space/Home/End 键、幻灯片概览网格（'G'）、演讲者备注（'N'），以及在 390x844 移动端上的响应式垂直幻灯片堆叠。

## 变量
- [BRAND] — 机器人手公司名称（默认："KinetiGrip"）。虚构的触觉机器人初创公司
- [BRAND_SLUG] — 小写域名标识（默认："kinetigrip"）。用于投资者联系邮箱
- [HARDWARE_SPEC] — 核心自由度与触觉传感器遥测（默认："20 Active DOF · 0.05 N Taxel Sensitivity · 1 kHz"）。涵盖硬件遥测
- [RAISE_BADGE] — 融资徽章（默认："Series A Industrial Brief · $28M"）。页眉胶囊标签，不含年份
- [PAYBACK_METRIC] — 商业部署验证（默认："9.4-Month Two-Shift Payback · 420g Hand Mass"）。关键单位经济性读数
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接指向 https://vibefather.ai/t/dexterous-tactile-robot-hand-deck（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值撰写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/dexterous-tactile-robot-hand-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
