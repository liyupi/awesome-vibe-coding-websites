> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 酸性设计动态锐舞海报工坊

严格按照以下规范构建该网站。将 `[VARIABLES]` 替换为你自己的内容，其余设计、布局与交互保持不变。

## 简介
为位于 [BUNKER_CODE] 的虚构实验性先锋酸性平面设计铸字厂与动态海报工作室 [BRAND] 打造的旗舰标本网站。全站以极致深黑（`#070709`）、高饱和酸性荧光绿（`#CCFF00`）、超维电紫（`#8B5CF6`）、液态铬银（`#E4E4E7`）与原始枪灰细丝线（`#27272A`）构建，融合 60fps 实时 HTML5 Canvas 扭曲透视线框网格、巨幅野兽派无衬线展示字体（Unbounded、Syne、Space Grotesk、Space Mono）、交互式生成酸性海报编排器（内置实时扭曲频率与网格密度滑杆、可点按并持久化至 `localStorage` 的铬银与酸性矢量贴纸印章、四套高冲击配色方案切换以及真正的离线 2x PNG 导出）、动态字体拉伸倾斜实验台、地下版画归档以及干脆利落、需用户手势触发的 Web Audio 模块化合成器点击音效。

- 目标受众：寻求毫不妥协的酸性设计（Acid Graphics）与野兽派动态视觉系统的实验平面设计师、海报艺术家、独立字体工作室、电子音乐厂牌与前端创意工程师。
- 目标：借助响应式 Canvas 线框形变、锐利野兽派对位十字网格、可离线导出 PNG 的触感生成式海报编排以及干脆模块化音效反馈，完整传达动态锐舞海报的高压能量。
- 语气：生猛、高压、手术刀般精准且富有动能——等宽对位坐标、印刷版次编号、赫兹频率读数与零冗余野兽派工程感，严禁出现任何公历年份或日期。

## 技术栈
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS v4
- Libraries: @tailwindcss/vite (MIT), lucide-react (ISC), @fontsource/unbounded (OFL-1.1), @fontsource/syne (OFL-1.1), @fontsource/space-grotesk (OFL-1.1), @fontsource/space-mono (OFL-1.1)
- Build: `npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- Setup:
  - 配置 `vite.config.ts`：`base: './'`、`build: { sourcemap: false }`，并同时启用 `@tailwindcss/vite` 与 `@vitejs/plugin-react`。
  - 在 `src/main.tsx` 中直接引入 `@fontsource/unbounded`（600, 700, 800, 900）、`@fontsource/syne`（700, 800）、`@fontsource/space-grotesk`（400, 500, 700）与 `@fontsource/space-mono`（400, 700），确保所有字体打包至 `dist/`，零外部字体 CDN 请求。
  - 在 `src/index.css` 中定义冷硬野兽派网格线规范（0px–2px 锐利直角、1px `#27272A` 与 2px `#CCFF00` 强调边框）、对位十字准星工具类（`.acid-crosshair`）、铬金金属文字填充（`.acid-chrome-text`）以及锐利反色警示悬停态。
  - 在 `src/lib/modularAudio.ts` 中基于 Web Audio API 合成干脆利落的模块化合成器点击瞬态（短促谐振正弦转三角音高骤降脉冲、滑动扭曲滑杆触发的 303 风格酸性滤波扫频以及 4 组可演奏锐舞短促重音），严格仅在用户手势后初始化，并由顶栏显眼的模块化音效开/关按钮控制。
  - 在 `src/lib/acidPosterExport.ts` 中将当前海报画布的完整构图（所选配色底面、与实时扭曲频率及网格密度同步的数学透视线框网格、超大粗体展示排版、四角对位十字标记以及全部已盖章的铬银/酸性贴纸）无损绘制至离屏 1600×2000 高清 HTML5 Canvas 并直接离线下载 PNG。
  - 将工作室元数据、4 套酸性配色预设、6 枚定制矢量贴纸印章（铬银部落星芒、生化双环印记、线框地球、酸性压扁笑脸、条码规格块、`RAW // 001` 胶囊）、4 套版画档案编号与动态字体预设集中存放在 `src/content.ts`，并将海报编排状态与已贴印章持久化至 `localStorage`。

## 变量
- [BRAND] — 虚构酸性设计铸字厂与海报工作室名称（默认值：「动能酸印社」）。虚构实验印刷厂或先锋平面工作室名。
- [TAGLINE] — 首屏野兽派铸字宣言句（默认值：「实时代码锻造的扭曲透视线框网格、高饱和酸性荧光油墨、液态铬银印章与动态粗体海报。」）。直接、高压的单句工作室宣言。
- [BUNKER_CODE] — 虚构印刷地堡或厂房编号（默认值：「柏林印务地堡 · K4 展厅」）。显示于眉标与尾注中的虚构工业厂区坐标。
- [PRIMARY_CTA] — 顶栏与首屏主按钮文案（默认值：「编排酸性海报」）。平滑滚动至交互式生成酸性海报编排器。
- [PRESS_EMAIL] — 虚构印社联络邮箱（默认值：「press@kinetik-acid.example」）。使用虚构的 `.example` 域名。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/acid-graphics-kinetic-rave-poster（默认：保留；删除本行即可移除）

以下「页面与区块」中的示例文案按默认值编写。如果你的变量值不同，请按相同字数、语气与结构重写每一处标题、段落、标签与画面说明；布局、配色、字体与动效保持不变。
请将所有文案、资源路径与链接集中在单个内容文件（如 `src/content.ts`）中并按区块组织，方便后续替换内容而无需改动组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/acid-graphics-kinetic-rave-poster?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
