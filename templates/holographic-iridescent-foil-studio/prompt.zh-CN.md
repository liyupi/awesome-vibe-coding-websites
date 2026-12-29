> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 全息虹彩烫金光学工作室

严格按照以下规范构建该网站。将 `[VARIABLES]` 替换为你自己的内容，其余设计、布局与交互保持不变。

## 简介
为位于 [ATELIER_CITY] 的虚构全息光学烫金与衍射包装实验室 [BRAND] 打造的博物馆级全息虹彩风格标本网站。围绕明净的珍珠雪花石膏画廊底色（`#F8F9FC`）与深邃的黑曜石衍射标本板（`#0C0E16`）之间的强烈明暗反差构建，融合随指针实时响应的虹彩光谱焦散烫金光泽、精密几何 SVG 衍射光栅、交互式全息收藏火漆章与烫金包装定制工坊（支持切换棱镜 Prism / 石油虹彩 Oil Slick / 蛋白石 Opal / 色散 Chromatic 四大光学配方、实时光照入射角倾斜、压印文案编辑、持久化样张托盘与本地 2x PNG 导出）、四材质光学箔材标本库以及可点击复制的光谱色板条。

- 目标受众：寻求真正具备光学可信度与高明暗对比度、而非千篇一律暗黑霓虹渐变的全息设计系统的包装艺术指导、特种印艺工作室、数字产品设计师与创意前端工程师。
- 目标：在浏览器中直观呈现具有物理真实感的光学箔膜折射、微光栅几何精度，以及开箱即用的离线收藏封签设计与 2x PNG 导出工作流。
- 语气：精密、通透、画廊感且富有触感——以纳米波长、箔膜微米厚度、光栅线密度与光照入射角精准表达，杜绝空洞营销词，严禁出现任何公历年份。

## 技术栈
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS v4
- Libraries: @tailwindcss/vite (MIT), lucide-react (ISC), @fontsource/syne (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- Setup:
  - 配置 `vite.config.ts`：`base: './'`、`build: { sourcemap: false }`，并同时启用 `@tailwindcss/vite` 与 `@vitejs/plugin-react`。
  - 在 `src/main.tsx` 中直接引入 `@fontsource/syne`（600, 700, 800）、`@fontsource/plus-jakarta-sans`（400, 500, 600, 700）与 `@fontsource/jetbrains-mono`（400, 500, 700），确保所有字体自托管打包进 `dist/`，零外部 CDN 请求。
  - 在 `src/index.css` 中定义光学全息工具类：黑曜石衍射板（`.foil-obsidian-plate`）、由 CSS 自定义变量（`--foil-x`、`--foil-y`、`--foil-angle`）驱动的多段圆锥与线性虹彩焦散光泽层、发丝级棱镜光谱描边，以及利落的 `prefers-reduced-motion` 降级样式。
  - 在 `src/lib/foilRenderer.ts` 中编写专用的 HTML5 Canvas 衍射渲染引擎，供实时交互收藏封签预览与离线 2x PNG 导出器共用，确保导出的 PNG 与屏幕上的全息光泽、光栅网格与压印文字像素级一致，且无跨域污染资源。
  - 将所有品牌文案、全息光学配方（Prism、Oil Slick、Opal、Chromatic）、包装器型、箔材基材参数、默认样张与光谱色彩令牌集中在 `src/content.ts`，并将保存的定制样张持久化至 `localStorage`。

## 变量
- [BRAND] — 虚构全息印艺与光学烫金工坊名称（默认值：「棱镜光箔印艺坊」）。虚构的光学烫金与包装设计工作室名。
- [TAGLINE] — 首屏光学工艺宣言句（默认值：「微米压印衍射箔膜、深邃黑曜石包装标本板与实时光谱光学，为触感印艺而生。」）。置于 Syne 首屏展示大标题下方的凝练单句。
- [ATELIER_CITY] — 虚构工作室区位与印艺车间编号（默认值：「安特卫普光学街 · 03 号压印实验室」）。用于眉标与页脚尾注的虚构街道与车间号。
- [PRIMARY_CTA] — 顶栏与首屏主操作按钮文案（默认值：「定制全息封签」）。平滑滚动至交互式全息封签与包装定制工坊。
- [STUDIO_EMAIL] — 虚构印艺工作室联络邮箱（默认值：「atelier@prismatica-foil.example」）。使用虚构的 `.example` 域名。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/holographic-iridescent-foil-studio（默认：保留；删除本行即可移除）

以下「页面与区块」中的示例文案按默认值编写。如果你的变量值不同，请按相同字数、语气与结构重写每一处标题、段落、标签与画面说明；布局、配色、字体与动效保持不变。
请将所有文案、资源路径与链接集中在单个内容文件（如 `src/content.ts`）中并按区块组织，方便后续替换内容而无需改动组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/holographic-iridescent-foil-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
