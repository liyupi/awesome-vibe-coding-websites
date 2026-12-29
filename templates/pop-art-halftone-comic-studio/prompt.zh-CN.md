> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 波普网点漫画印刷工作室

严格按照以下规范构建该网站。将 `[VARIABLES]` 替换为你自己的内容，其余设计、布局与交互保持不变。

## 简介
为位于 [STUDIO_ADDRESS] 的虚构波普艺术图像小说与本戴网点（Ben-Day Halftone）丝网印刷社团 [BRAND] 打造的高能波普风官网。全站以 3px 极黑漫画分镜框线（`#111111`）、硬朗偏移油墨投影、复古新闻纸米白（`#FFFDF5`）、金丝雀黄（`#FACC15`）、信号猩红（`#EF4444`）与青色网点（`#06B6D4`）为视觉核心；将 Bangers 漫画展示字体、程序化内联 SVG 本戴网点纹理与交互式漫画分镜及对话气泡海报工坊（支持实时编辑惊叹词与对白、切换网点色系、开关星芒射线、`localStorage` 持久化及离线 2x PNG Canvas 导出）、四款附带分色网版检视器的丝网限量版画、波普艺术设计语法图鉴，以及俏皮且需用户手势触发的漫画啵声 Web Audio 音效开关融为一体。

- 目标受众：探索硬核高饱和波普网点界面的图像小说工作室、独立丝网印刷社团、潮流品牌设计师、独立志出版商与前端开发者。
- 目标：将经典四色漫画丝网印刷工艺——本戴网点、锯齿星芒、粗黑分镜框线与硬偏移投影——转化为响应式、深度交互且支持真正离线 PNG 海报导出的创意网页工坊。
- 语气：干脆利落、机智鲜活、自信张扬并充满版画工匠气——致敬套印准星、丝网目数、半调网点与经典漫画拟声词，严禁出现任何公历年份或日期。

## 技术栈
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS v4
- Libraries: @tailwindcss/vite (MIT), lucide-react (ISC), @fontsource/bangers (OFL-1.1), @fontsource/space-grotesk (OFL-1.1), @fontsource/dm-sans (OFL-1.1)
- Build: `npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- Setup:
  - 配置 `vite.config.ts`：`base: './'`、`build: { sourcemap: false }`，并同时启用 `@tailwindcss/vite` 与 `@vitejs/plugin-react`。
  - 在 `src/main.tsx` 中直接引入 `@fontsource/bangers`（400）、`@fontsource/space-grotesk`（500, 700）与 `@fontsource/dm-sans`（400, 500, 700），确保所有字体本地打包至 `dist/`，零外部字体 CDN 请求。
  - 在 `src/index.css` 中定义可复用的 3px 极黑漫画分镜边框（`.comic-panel`）、硬朗偏移油墨阴影工具类（`6px 6px 0 #111111` 与 `4px 4px 0 #111111`）、按下压陷交互过渡以及程序化 SVG 本戴网点 CSS/SVG 纹理定义。
  - 在 `src/lib/comicAudio.ts` 中使用 Web Audio API 合成俏皮的漫画气泡啵声、轻快变调弹簧音与利落丝网刮刀刷墨声，严格仅在用户手势后初始化，并由顶栏显眼的波普音效开/关按钮控制。
  - 在 `src/lib/comicPosterExport.ts` 中实现离线高清 PNG 导出，将访客定制的波普漫画海报（3px 黑墨边框、程序化本戴网点矩阵、可选锯齿星芒动作爆发、带硬阴影的粗体惊叹词、定制对白气泡与四角套印十字准星）纯净绘制至离屏 1200x1500 HTML5 Canvas 并直接下载 PNG。
  - 将社团文案、4 套网点色系、4 组漫画拟声词预设、4 款附带 CMYK 分色网版的丝网限量版画与波普设计语法集中存放在 `src/content.ts`，并将当前海报工坊状态持久化至 `localStorage`。

## 变量
- [BRAND] — 虚构波普艺术漫画与印刷社团名称（默认值：「咔砰网点印刷社」）。充满活力的虚构丝网印刷或图像小说工作室名称。
- [TAGLINE] — 首屏漫画工作室标语金句（默认值：「高能本戴网点、锐利 3px 极黑分镜框线与手工丝网印制海报，跃然纸上。」）。置于醒目对话气泡内的单句宣言。
- [STUDIO_ADDRESS] — 虚构印刷工坊街道地址（默认值：「压印巷 208 号 · 芝加哥」）。虚构的街道地址与城市。
- [PRIMARY_CTA] — 顶栏与首屏主按钮文案（默认值：「打开海报工坊」）。平滑滚动至交互式漫画分镜与对话气泡海报创作器。
- [CONTACT_EMAIL] — 虚构印刷社团联系邮箱（默认值：「ink@kapow-collective.example」）。使用虚构的 `.example` 域名。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/pop-art-halftone-comic-studio（默认：保留；删除本行即可移除）

以下「页面与区块」中的示例文案按默认值编写。如果你的变量值不同，请按相同字数、语气与结构重写每一处标题、段落、标签与画面说明；布局、配色、字体与动效保持不变。
请将所有文案、资源路径与链接集中在单个内容文件（如 `src/content.ts`）中并按区块组织，方便后续替换内容而无需改动组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/pop-art-halftone-comic-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
