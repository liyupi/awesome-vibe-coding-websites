> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 新艺术植物海报官网

严格按照以下规范构建该网站。将 `[VARIABLES]` 替换为你自己的内容，其余设计、布局与交互保持不变。

## 简介
为位于 [ATELIER_ADDRESS] 的虚构美好年代（Belle Epoque）新艺术风格植物调香坊 [BRAND] 打造的博物馆级植物海报展示官网。全站以暖象牙羊皮纸（`#F7F1E3`）为基底，搭配复古鼠尾草绿（`#4D6B59`）、古铜赭金（`#C5963E`）、深梅褐墨色（`#2C1E24`）、压纹亚麻纸面（`#EDE3CE`）与鸢尾紫晶（`#6E4B6B`）点缀；将柔美蜿蜒的定制内联 SVG 鞭梢藤蔓拱门、彩绘玻璃鸢尾花框与 Cinzel Decorative、Cormorant Garamond 展示衬线排版融为一体，内置实时联动彩绘玻璃海报色调并支持离线导出 2x PNG 植物海报的交互式前/中/后调香调金字塔调香台、附带嗅觉品鉴抽屉的精选香氛专志、新艺术装饰语法图鉴，以及克制柔和、需用户手势触发的 Web Audio 竖琴和弦音效开关。

- 目标受众：寻求正宗纯代码工艺新艺术（Art Nouveau）设计系统的独立香氛品牌主理人、植物药房工作室、艺术指导、包装设计师与前端开发者。
- 目标：无需外部摄影图库或沉重素材，将经典新艺术石版画海报拱框、蜿蜒有机线条与通透植物色彩和声转化为富有触感的交互式网页体验。
- 语气：诗意、典雅、富有纸感与从容节律——生动的植物学命名、浸渍配比、镀金药房工艺与阳光温室暖意，严禁出现任何公历年份或日期。

## 技术栈
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS v4
- Libraries: @tailwindcss/vite (MIT), lucide-react (ISC), @fontsource/cinzel-decorative (OFL-1.1), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/lora (OFL-1.1)
- Build: `npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- Setup:
  - 配置 `vite.config.ts`：`base: './'`、`build: { sourcemap: false }`，并同时启用 `@tailwindcss/vite` 与 `@vitejs/plugin-react`。
  - 在 `src/main.tsx` 中直接引入 `@fontsource/cinzel-decorative`（400, 700）、`@fontsource/cormorant-garamond`（400, 500, 600, 700, 400-italic, 600-italic）与 `@fontsource/lora`（400, 500, 600, 400-italic），确保所有字体本地打包至 `dist/`，零外部字体 CDN 请求。
  - 在 `src/index.css` 中定义可复用的羊皮纸纤维 SVG data-URI 纸纹（`.parchment-grain`）、镀金双层花丝拱框卡片样式（`.nouveau-cartouche`）、古铜金细丝分隔线以及蜿蜒角花装饰工具类。
  - 在 `src/lib/harpAudio.ts` 中使用 Web Audio API 合成轻柔拨弦音乐会竖琴琶音与植物轻鸣（三角波 + 正弦谐波叠加柔和指数拨弦包络与温暖低通衰减），严格仅在用户手势后初始化，并由顶栏显眼的竖琴音频开/关按钮控制。
  - 在 `src/lib/posterExport.ts` 中实现离线 2x PNG 植物海报导出，将访客定制的新艺术植物香氛海报（鞭梢藤蔓拱框、随当前香调实时染色的彩绘玻璃鸢尾光环、自定义药房瓶身书法标签以及前/中/后调香调金字塔配方）纯净绘制至离屏 2x HTML5 Canvas 并直接下载 PNG。
  - 将香氛工坊元数据、9 种植物香精（前调 3 种、中调 3 种、后调 3 种）、4 款招牌香氛专志、装饰语法图鉴与矿物颜料令牌集中存放在 `src/content.ts`，并将当前调香配方持久化至 `localStorage`。

## 变量
- [BRAND] — 虚构美好年代植物调香坊名称（默认值：「马鞭草植物香氛屋」）。虚构的法式或欧陆手工植物香氛品牌名。
- [TAGLINE] — 首屏诗意香氛宣言句（默认值：「在镀金鞭梢藤蔓拱门、透光鸢尾彩绘玻璃与慢火紫铜蒸馏之间，调和鲜活植物萃香。」）。置于展示主标题下方的优雅单句导语。
- [ATELIER_ADDRESS] — 虚构温室或沙龙街道地址（默认值：「鸢尾廊道 14 号 · 里昂」）。虚构的欧陆艺廊或拱廊街地址。
- [PRIMARY_CTA] — 顶栏与首屏主按钮文案（默认值：「调配专属香调」）。平滑滚动至交互式香调金字塔调香台。
- [CONCIERGE_EMAIL] — 虚构沙龙垂询邮箱（默认值：「atelier@maison-verveine.example」）。使用虚构的 `.example` 域名。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/art-nouveau-botanical-poster-site（默认：保留；删除本行即可移除）

以下「页面与区块」中的示例文案按默认值编写。如果你的变量值不同，请按相同字数、语气与结构重写每一处标题、段落、标签与画面说明；布局、配色、字体与动效保持不变。
请将所有文案、资源路径与链接集中在单个内容文件（如 `src/content.ts`）中并按区块组织，方便后续替换内容而无需改动组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/art-nouveau-botanical-poster-site?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
