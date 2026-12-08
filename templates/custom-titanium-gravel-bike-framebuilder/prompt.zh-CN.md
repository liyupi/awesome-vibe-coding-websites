> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 定制钛合金砾石自行车车架制造商

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [CITY] 的 [BRAND] 打造的定制实拍照片级钛合金砾石公路车架制造商展示页（'[TUBE_SPEC]'、'[QUEUE_BADGE]'）。将 4 张航空航天金属工艺工作室与户外实拍照片，与可交互的正交车架几何 CAD SVG、定制涂装/套件重量配置器，以及 localStorage 焊接工位队列预约抽屉相结合。

- 受众：耐力砾石骑行者、超长距离骑行露营者、工业设计收藏者，以及定制车架工作室。
- 目标：将手工焊接钛合金那种原始、防锈的恒久质感，与真实的精密几何 CAD 实验室融为一体，让骑行者在下定焊接工位名额之前，精确调校自己的贴合度、轮胎间隙、涂装以及整车重量。
- 基调：航空航天工业工艺——拉丝哑光钛合金的清晰质感、锐利精准的技术几何表格，以及山地耐力式的浪漫。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不使用绝对路径 /assets/...）。
  - 从 https://media.vibefather.ai/assets/0b493a57-7aca-4f44-a51f-1334a8590a51/ 下载全部 4 张托管真实摄影图版到 public/images/，并通过相对路径 ./images/... 引用。
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 将骑手的自定义车架几何规格、阳极氧化表面处理选择和构建分配干净地持久化到 localStorage 中，零后端调用。

## 变量
- [BRAND] — 钛合金车架制造商名称（默认："Valkyrie Ti Cycles"）。虚构的定制钛合金自行车品牌
- [BRAND_SLUG] — 小写域名标识（默认："valkyrieti"）。用于制造商工作室邮箱
- [CITY] — 车架工坊所在城市（默认："Bend & Portland"）。制造工坊所在地区
- [TUBE_SPEC] — 核心钛合金与焊接认证（默认："Seamless 3Al-2.5V Ti · Dual-Pass Argon TIG"）。主视觉工程副标题
- [QUEUE_BADGE] — 当前焊接工装队列位（默认："Jig Slot #088 · 12-Week Purge-Weld Queue"）。不含年份的稀缺配额徽章
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接至 https://vibefather.ai/t/custom-titanium-gravel-bike-framebuilder（默认：是；删除此行即可移除）

页面与区块下的文案按默认值撰写。若你的取值不同，请为它们重写每个标题、段落、标签和图片——保持相同长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/custom-titanium-gravel-bike-framebuilder?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
