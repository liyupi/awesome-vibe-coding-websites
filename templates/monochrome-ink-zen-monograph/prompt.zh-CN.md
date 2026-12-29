> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 零色相极简黑白建筑摄影专著社

严格按照以下规范构建该网站。将 `[VARIABLES]` 替换为你自己的内容，其余设计、布局与交互保持不变。

## 简介
为位于 [PRESS_ADDRESS] 的虚构零色相无彩摄影与建筑专著出版机构 [BRAND] 打造的克制纯粹官网。全站严守 100% 纯中性明度阶梯（`#FFFFFF`、`#F4F4F4`、`#EBEBEB`、`#E5E5E5`、`#737373`、`#525252`、`#262626`、`#0A0A0A`），画面任何角落均不含一丝色彩色相；完全依靠瑞士编排网格比例、1px 建筑发丝线、Cormorant Garamond / Inter / IBM Plex Mono 精密字阶对比、程序化生成的纯黑白建筑光影 HTML5 Canvas 图版、核心交互式十阶区域曝光系统影调曲线探索器与印相版本切换台（0–X 区像素明度实时高亮遮罩、曝光档位 EV、相纸反差等级、暗部/高光曲线塑形、银盐颗粒度、实时 SVG 特性曲线与十区直方图、纤维纸基银盐与棉纸无光版画表面对比及 `localStorage` 持久化、离线 PNG 印样导出）、四套建筑单色专著版本、纯灰阶设计语法指南，以及可选的克制机械旁轴快门 Web Audio 音效开关。

- 目标受众：纯艺黑白摄影师、建筑专著出版商、极简美术馆策展人、瑞士网格编排设计师，以及不借色彩拐杖而精研纯明度层级的资深前端工程师。
- 目标：证明严守零色相（从 `#0A0A0A` 至 `#FFFFFF` 100% 纯灰度明度）的网页，仅凭纯代码、字体排版与建筑明暗雕塑感亦可呈现深邃宁静且无庸置疑的博物馆级水准。
- 语气：克制、禅静、光学精确且如美术馆阅览室般沉着——立足暗房感光测定、Zone 0–X 明度刻度、建筑采光几何与瑞士网格静默美感，严禁出现任何公历年份或日期。

## 技术栈
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS v4
- Libraries: @tailwindcss/vite (MIT), lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- Build: `npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- Setup:
  - 配置 `vite.config.ts`：`base: './'`、`build: { sourcemap: false }`，并同时启用 `@tailwindcss/vite` 与 `@vitejs/plugin-react`。
  - 在 `src/main.tsx` 中直接引入 `@fontsource/cormorant-garamond`（400, 500, 600, 400-italic）、`@fontsource/inter`（400, 500, 600, 700）与 `@fontsource/ibm-plex-mono`（400, 500），确保所有字体本地打包至 `dist/`，零外部字体 CDN 请求。
  - 在 `src/index.css` 中强制贯彻严格零色相无彩纪律：所有 CSS 颜色 token、边框、阴影、焦点轮廓、滚动条与滑杆强调色均须为纯中性灰（`R === G === B`；`#FFFFFF`、`#F4F4F4`、`#EBEBEB`、`#E5E5E5`、`#737373`、`#525252`、`#262626`、`#0A0A0A`），杜绝浏览器默认蓝色控件点缀（设置 `accent-color: #0A0A0A` 并定制单色滑杆轨道与滑块）。
  - 在 `src/components/MonochromePlateCanvas.tsx` 中使用 HTML5 Canvas 2D 程序化绘制 4 幅博物馆级纯灰阶建筑光影图版（图版 I · 悬挑混凝土采光井、图版 II · 巨构柱廊韵律、图版 III · 螺旋楼梯明暗雕琢、图版 IV · 禅意障子庭院格栅）。施加真实像素级影调转换管线，由曝光档位（`-2.0` 至 `+2.0 EV`）、相纸反差号数（1 至 5 号 S 曲线伽马）、相纸纸基（纤维基银盐深 D-max 黑 / 棉纸艺术无光轻提 I 区暗部 / 接触印样高调纸基）与确定性单色银盐颗粒实时驱动；直接从渲染后的 `ImageData` 精确统计 11 档 Zone 0–X 明度直方图，并支持可选实时区域明度遮罩（以锐利单色斜线/反相轮廓高亮当前悬停或选定明度区的像素）以及无污染离线 PNG 印样导出。
  - 在 `src/lib/shutterAudio.ts` 中使用 Web Audio API 合成清脆静谧的机械旁轴焦平面快门轻响（短促滤波脉冲叠加微弱金属簧片共振，极尽克制且富触感），严格仅在用户手势后初始化，并由顶栏显眼的快门音效开/关按钮控制。
  - 将专著社文案、4 幅建筑图版几何参数与暗房曝光配方、11 阶区域曝光定义（Zone 0 至 Zone X）、3 套典藏相纸印相参数与单色设计语法集中存放在 `src/content.ts`，并将当前图版、影调参数与相纸版本持久化至 `localStorage`。

## 变量
- [BRAND] — 虚构单色建筑摄影专著出版机构或画廊印房名称（默认值：「素影建筑专著社」）。虚构的建筑摄影或单色专著出版机构名称。
- [TAGLINE] — 首屏编排专著宣言（默认值：「零色相建筑光影习作、十阶区域暗房校准与瑞士网格印相专著，仅以明暗构筑空间秩序。」）。置于主标题下方的克制单句编排陈述。
- [PRESS_ADDRESS] — 虚构专著社阅览室地址（默认值：「北光廊 4B 室 · 苏黎世与京都」）。虚构的建筑出版机构或画廊阅览室地址。
- [PRIMARY_CTA] — 顶栏与首屏主按钮文案（默认值：「开启十区影调台」）。平滑滚动至交互式十阶区域曝光系统影调曲线探索器。
- [CONTACT_EMAIL] — 虚构出版编辑部邮箱（默认值：「press@tonal-form.example」）。使用虚构的 `.example` 域名。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/monochrome-ink-zen-monograph（默认：保留；删除本行即可移除）

以下「页面与区块」中的示例文案按默认值编写。如果你的变量值不同，请按相同字数、语气与结构重写每一处标题、段落、标签与画面说明；布局、配色、字体与动效保持不变。
请将所有文案、资源路径与链接集中在单个内容文件（如 `src/content.ts`）中并按区块组织，方便后续替换内容而无需改动组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/monochrome-ink-zen-monograph?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
