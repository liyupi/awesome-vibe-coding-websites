> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 交互式滚动叙事气候数据纪实档案

请严格按照下方规范构建本网站。将文中的 [VARIABLES] 替换为你自己的数值，其余版式、视觉与交互细节保持不变。

## 简介
为深度调查媒体 [BRAND] 打造的交互式滚动叙事长篇数据新闻与纪实专题网站，用于呈现深度报道 [DOSSIER_TITLE]——围绕全球海洋环流、高山冰川遥测与区域清洁电网转型展开全景式数据调查。整站融合暖调新闻纸大报卷首扉页、六章节粘性矢量地图与同步多层遥测图表舞台、高亮编辑摘录引文、可拖拽基准期与加速偏移期分帘对比滑块、可筛选区域能源结构探索仪、支持本地 CSV 导出的来源方法论侧滑抽屉，以及本地读者简报订阅模块。

- 目标受众：数据新闻记者、政策研究员、气候科学学者、编辑设计总监，以及期待高质量交互式解释性长文的深度读者。
- 核心目标：借助随滚动同步演进的矢量制图、触感前后对照滑块与透明的方法论说明，带领读者顺畅读懂复杂的多变量地球系统数据。
- 语气风格：权威、沉静、博物馆级印刷调查新闻气质——严谨克制、极佳可读、结构严密，完全杜绝煽情夸张。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/newsreader (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`，确保所有静态资源均以相对路径稳定解析且不输出源码映射。
  - 在 `src/main.tsx` 中直接引入 `@fontsource/newsreader`（400、500、600、700、400-italic、500-italic）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500），并在 `tailwind.config.js` 中映射到 `font-serif`、`font-sans` 与 `font-mono`。
  - 严禁对 `html`、`body`、`#root` 或任何包裹 `position: sticky` 容器的祖先元素设置 `overflow: hidden` 或 `overflow-x: hidden`；仅在最外层页面壳体使用 `overflow-x: clip`，并在滚动叙事网格设置 `align-items: start`，确保粘性矢量地图与遥测图表舞台在桌面端与移动端贯穿全部 6 个章节稳定固定。
  - 将全部出版物刊头、6 章节长文、摘录引文、矢量地图图层定义、对比期遥测数组、区域能源指标与方法论说明集中管理在由模板变量驱动的单一强类型模块 `src/content.ts` 中。
  - 使用干净的矢量 SVG 与 Canvas React 组件在本地纯代码绘制全部大洲轮廓、洋流路径、高山冰川等高线、等温线带与多层遥测图表，零远程地图瓦片服务、零 GeoJSON 外部拉取、零外部 API。
  - 全站界面统一使用科学对比阶段标签（如「基准期」「第一至第四阶段」「相对十年 0 至 +4」或相对温差「+1.4°C」），严禁在前端界面任何位置出现公历出版日期或版权年份。
  - 全局尊重 `prefers-reduced-motion`，关闭持续洋流虚线流动动画并将 `viewBox` 镜头过渡切换为利落的即时定位，同时完整保留所有点击、拖拽、筛选与滚动切章功能。

## 变量
- [BRAND] — 出版物刊头名称（默认值：「经纬图志」）。虚构的深度调查编辑部或数据新闻出版机构名称。
- [DOSSIER_TITLE] — 长篇专题主标题（默认值：「大洋热移：洋流、电网与冰原档案」）。展示在大报卷首扉页上的巨型主标题。
- [SUBTITLE] — 编辑导语摘要（默认值：「跨越四个对比遥测阶段，追踪深海温盐环流、高山冰冻圈储量与洲际清洁电网提速进程。」）。位于主标题下方的两行精炼编辑副标题。
- [BYLINE] — 调查记者署名（默认值：「撰文：林晚晴、周砚辞 · 水文与能源调查部」）。虚构的撰稿记者与调查栏目署名。
- [DESK_CITY] — 编辑部分社城市（默认值：「日内瓦与雷克雅未克分社」）。展示在印刷感刊头页脚中的虚构分社城市。
- [CREDIT] — 在页脚保留一行小号「Template by VibeFather」署名链接并指向 https://vibefather.ai/t/scrollytelling-climate-dossier（默认：开启；删除本行即可移除）

下方「页面与区块」中的示例文案按默认值撰写。若你修改了变量值，请同步改写每一处标题、段落、标签与图示说明，保持同等篇幅、语气与信息结构；版式、配色、字体与动效规范维持不变。
请将全部文案、素材路径与链接集中存放在单个内容文件（如 `src/content.ts`）中并按区块索引，便于后续替换内容而无需改动组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/scrollytelling-climate-dossier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
