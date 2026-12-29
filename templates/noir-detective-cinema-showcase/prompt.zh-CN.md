> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 黑色电影侦探影展与剧本档案馆

严格按照以下规范构建该网站。将 `[VARIABLES]` 替换为你自己的内容，其余设计、布局与交互保持不变。

## 简介
为位于 [ARCHIVE_DISTRICT] 的虚构银盐单色经典黑色电影与剧本档案馆 [BRAND] 打造的极简高反差黑色电影（Film Noir）风格标本网站。全站以深邃丝绒影院黑（`#060607`）、锐利银盐白（`#F4F4F5`）与唯一一抹克制的猩红警示色（`#DC2626`）构建，融合由 HTML5 Canvas 与 CSS 光影层动态渲染的戏剧化斜向百叶窗光束、实时场景聚光灯角度滑杆、银盐胶片颗粒强度切换、基于 Web Audio API 的低沉爵士倍大提琴拨弦音色（附顶栏清晰静音开关）、支持线索标点与涂黑解密的打字机等宽侦探案卷、带导演光影批注的剧本阅览室以及 35mm 胶片排片表。

- 目标受众：寻求极具张力的纯单色银盐明暗对比（Chiaroscuro）氛围的独立电影人、编剧、影像策展人、编辑艺术指导与创意前端开发者。
- 目标：呈现令人过目难忘的银盐胶片暗房张力——让百叶窗光束倾角、胶片颗粒、打字机叙事与低沉爵士贝斯拨弦对每一次访客交互做出真实响应。
- 语气：凌厉、沉郁、凝练且具文学电影感——如雨夜码头、复写纸卷宗与 35mm 硝酸片拷贝，严禁出现任何公历年份或真实经典电影名称。

## 技术栈
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS v4
- Libraries: @tailwindcss/vite (MIT), lucide-react (ISC), @fontsource/oswald (OFL-1.1), @fontsource/courier-prime (OFL-1.1), @fontsource/libre-franklin (OFL-1.1)
- Build: `npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- Setup:
  - 配置 `vite.config.ts`：`base: './'`、`build: { sourcemap: false }`，并同时启用 `@tailwindcss/vite` 与 `@vitejs/plugin-react`。
  - 在 `src/main.tsx` 中直接引入 `@fontsource/oswald`（500, 600, 700）、`@fontsource/courier-prime`（400, 700）与 `@fontsource/libre-franklin`（400, 500, 600），确保所有字体自托管打包进 `dist/`，零外部 CDN 请求。
  - 在 `src/index.css` 中定义黑色电影明暗光影 CSS 工具层：由 CSS 自定义变量（`--beam-angle`）驱动的动态斜向百叶窗阴影光束覆层、35mm 胶片齿孔边框带、细腻的 SVG/CSS 银盐胶片颗粒档位（off、silver-400、heavy-1600），以及利落的涂黑机密行揭示样式。
  - 在 `src/lib/noirBassAudio.ts` 中纯用 Web Audio API（零外部音频文件）合成低沉浑厚的爵士原声倍大提琴拨弦音符（经温暖低通滤波的三角波 + 柔化正弦低频泛音、拨弦瞬态与朦胧爵士厅余韵），并可选配清脆的机械打字机回车声；严格在首次用户手势后启动，并与顶栏的爵士贝斯静音/开启开关精准联动。
  - 将全部侦探案卷、物证平面图、剧本节选、35mm 放映排片表与明暗配色令牌集中在 `src/content.ts`，并将胶片颗粒档位、聚光灯倾角、已解密涂黑行与片单收藏持久化至 `localStorage`。

## 变量
- [BRAND] — 虚构黑色电影档案馆与影展名称（默认值：「影线银盐电影档案馆」）。虚构的单色影像片库或侦探电影放映社名称。
- [TAGLINE] — 首屏黑色电影宣言句（默认值：「高反差银盐胶片拷贝、斜切百叶窗光影与打字机侦探案卷，专为午夜放映留存。」）。置于锐利 Oswald 展示大标题下方的冷峻氛围短句。
- [ARCHIVE_DISTRICT] — 虚构放映室与片库地址（默认值：「梅瑟码头放映室 · B 号胶片库」）。用于眉标与页脚尾注的虚构码头或老城影厅位置。
- [PRIMARY_CTA] — 顶栏与首屏主按钮文案（默认值：「翻阅机密案卷」）。平滑滚动至交互式侦探案卷区块。
- [ARCHIVE_EMAIL] — 虚构电影档案馆联络邮箱（默认值：「vault@shadowline-archive.example」）。使用虚构的 `.example` 域名。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/noir-detective-cinema-showcase（默认：保留；删除本行即可移除）

以下「页面与区块」中的示例文案按默认值编写。如果你的变量值不同，请按相同字数、语气与结构重写每一处标题、段落、标签与画面说明；布局、配色、字体与动效保持不变。
请将所有文案、资源路径与链接集中在单个内容文件（如 `src/content.ts`）中并按区块组织，方便后续替换内容而无需改动组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/noir-detective-cinema-showcase?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
