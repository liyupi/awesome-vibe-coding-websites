> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 哥特暗调衬线珍本出版社官网

严格按照以下规范构建该网站。将 `[VARIABLES]` 替换为你自己的内容，其余设计、布局与交互保持不变。

## 简介
为坐落于 [PRESS_ADDRESS] 的虚构新哥特珍本凸版出版社与夜间香氛工坊 [BRAND] 打造的暗调建筑感官网。全站奠基于深邃黑曜绒黑（`#09080A`）与抬升修院暗石板（`#131116`），以温润骨纸羊皮墨白（`#EAE4D7`）、深牛血猩红（`#8C1D2C`）、朱砂火漆亮红（`#B82D40`）、铅锡银极细描边（`#3A363D`）与风化石灰岩次级正文色（`#B8B0A4`）构筑戏剧性明暗秩序。页面融合定制内联 SVG 尖顶柳叶拱分隔线与多层大教堂玫瑰窗几何纹饰、庄重高对比展示衬线体（Cinzel 与 Cormorant Garamond）、可切换照明模式的随指针游移烛光晕影、首屏大教堂玫瑰窗柳叶拱展柜、核心交互式手稿对开本与夜间香氛鉴赏台（4 册双页摊开古籍对开本，内置定制 SVG 木刻版画、香调占比环、可展开朱砂旁注、火漆徽章选择器与 `localStorage` 藏家书签）、4 张尖拱香氛与装帧陈列柜展卡、附可复制色票的哥特编排设计语法指南，以及显眼且需用户手势触发的 Web Audio 管风琴和弦钟鸣开关。

- 目标受众：珍本凸版印刷工坊、小众暗调香氛沙龙、独立文学印社、暗黑奢华文化空间，以及探索新哥特编排设计系统的前端匠人。
- 目标：100% 纯代码、零外部图片与 CDN，将尖顶大教堂石雕花窗、牛血红朱砂手抄本与烛光石砌回廊的肃穆威仪转化为富有触感的博物馆级交互网页体验。
- 语气：庄重、诗意、富于建筑秩序与手工触感——浸润于棉絮手工纸装帧、烟熏没药树脂、锻铁花丝与静谧夜间仪式感之中，严禁出现任何公历年份或带日期的活动排期。

## 技术栈
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS v4
- Libraries: @tailwindcss/vite (MIT), lucide-react (ISC), @fontsource/cinzel (OFL-1.1), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/inter (OFL-1.1)
- Build: `npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- Setup:
  - 配置 `vite.config.ts`：`base: './'`、`build: { sourcemap: false }`，并同时启用 `@tailwindcss/vite` 与 `@vitejs/plugin-react`。
  - 在 `src/main.tsx` 中直接引入 `@fontsource/cinzel`（400, 500, 600, 700）、`@fontsource/cormorant-garamond`（400, 500, 600, 400-italic, 600-italic）与 `@fontsource/inter`（400, 500, 600），确保所有字体本地打包至 `dist/`，零外部 CDN 请求。
  - 在 `src/index.css` 中定义黑曜微绒羊皮颗粒叠加层（`.obsidian-vellum-grain`）、随指针平滑插值游移的烛光径向晕影（`.candlelight-vignette`，通过 `requestAnimationFrame` 更新 CSS 变量 `--candle-x` / `--candle-y`，支持 3 档可选照明强度：烛脂暖光、牛血晚祷、银月回廊）、双层铅锡银细框线以及尖顶柳叶拱边框样式工具类。
  - 在 `src/components/RoseWindowSvg.tsx` 中绘制一座嵌于尖顶柳叶拱内的博物馆级定制内联 SVG 哥特大教堂玫瑰窗：同心铅锡银肋骨纹饰、12 片三叶柳叶花瓣配深牛血红（`#8C1D2C`）与骨纸羊皮白（`#EAE4D7`）彩窗透光分区、中心几何四叶花饰，并随当前照明氛围优雅缓旋（在 `prefers-reduced-motion` 下静驻）。
  - 在 `src/components/GothicOrnaments.tsx` 中导出定制内联 SVG 尖顶柳叶拱区块分隔线、对称花卉与罗盘尾注纹饰、4 幅风格各异的手稿木刻版画 SVG（炼金钟楼、夜栖植物蛾、铁艺星盘印刷机、双联回廊提灯）与 3 幅哥特设计语法图解。
  - 在 `src/lib/organAudio.ts` 中使用 Web Audio API 合成柔和悠远的大教堂管风琴钟鸣（8 尺主音管与 4 尺八度泛音正弦/三角波叠层，演奏 D 小调 / A 五度 / Fmaj7 和声，经 1400 Hz 柔和低通滤波与教堂残响包络衰减），严格仅在用户手势后初始化，并由顶栏显眼的管风琴钟鸣开关控制。
  - 将全部文案、4 册手稿对开本与夜间香氛配对档案（书名、拉丁副题、卷次罗马数字、纸材、装帧工艺、香调百分比、朱砂旁注、木刻板画键名、管风琴和弦预设）、4 件香氛陈列柜藏品、火漆徽章与哥特设计语法文章集中存放在 `src/content.ts`，并将当前照明模式、所选火漆印章与藏家对开本书签持久化至 `localStorage`。

## 变量
- [BRAND] — 虚构新哥特珍本出版社与夜间香氛工坊名称（默认值：「夜祷修院印社」）。虚构的哥特凸版印社或夜间香氛馆名称。
- [TAGLINE] — 首屏编排印社与香氛宣言（默认值：「棉絮羊皮纸凸版珍本对开本，配以烛火慢馏的夜间树脂香精。」）。置于高对比哥特展示衬线主标题下方的诗意单句宣言。
- [PRESS_ADDRESS] — 虚构抄经室与香氛工坊街道地址（默认值：「提灯巷 13 号 · 古回廊」）。虚构的富氛围街道地址，不含真实商标地标。
- [PRIMARY_CTA] — 顶栏与首屏主按钮文案（默认值：「开启对开本讲台」）。平滑滚动至交互式手稿对开本与夜间香氛鉴赏台。
- [CONTACT_EMAIL] — 虚构印社档案员联系邮箱（默认值：「scriptorium@nocturne-abbey.example」）。使用虚构的 `.example` 域名。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/gothic-editorial-dark-serif-site（默认：保留；删除本行即可移除）

以下「页面与区块」中的示例文案按默认值编写。如果你的变量值不同，请按相同字数、语气与结构重写每一处标题、段落、标签与画面说明；布局、配色、字体与动效保持不变。
请将所有文案、资源路径与链接集中在单个内容文件（如 `src/content.ts`）中并按区块组织，方便后续替换内容而无需改动组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/gothic-editorial-dark-serif-site?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
