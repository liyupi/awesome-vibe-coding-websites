> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 巨石美学建筑事务所网站

请严格按照以下说明构建此网站。仅替换其中的 [VARIABLES] 为你自己的内容，其余部分保持不变。

## 简介
为位于 [CITY] 的 [BRAND] 打造一座沉静、博物馆画册级的建筑事务所专著网站（「[TAGLINE]」，[EMAIL]）。以温润石灰岩奶油色、炭化雪松墨黑、原色铜绿古铜与深林苔绿定调，告别千篇一律的图库摄影，在首屏呈现一幅可交互的程序化 Canvas2D 建筑庭院立面图：访客可拖动太阳方位角从黎明滑向黄昏，实时欣赏锐利投射阴影缓缓掠过悬挑清水混凝土、木质格栅与镜面水池。全局「日光 / 暮色」灯光切换可将全站建筑氛围在 6 幅精选建筑作品图版间优雅转换，点击任一作品均可展开正交 SVG 平面图与剖面图专著抽屉，详述结构跨度、材质色板，并提供定制委托垂询弹窗。

- 受众：建筑事务所、空间设计机构、精品定制地产开发商与文化建筑策展人。
- 目标：在首屏第一帧便以扎实的空间制图功底与富有触感的日光交互，传达沉静永恒的普利兹克级建筑格调。
- 调性：巨石般的沉静、纸质专著级精准度、可触碰的物质性、克制的编辑奢华感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }，确保相对路径资源在任意环境下都能稳定解析。
  - 在 src/main.tsx 中直接引入 @fontsource/cormorant-garamond (400, 500, 600)、@fontsource/plus-jakarta-sans (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 使用高 DPI Canvas2D / SVG 程序化绘制首屏日光庭院建筑立面与全部 6 幅非对称建筑项目立面图版，呈现真实几何透视、木模清水混凝土肌理颗粒、随太阳时刻 / 日光-暮色状态联动的定向投影，以及暮色模式下温暖含蓄的室内窗光。
  - 将品牌变量、6 个虚构建筑委托项目（含经纬坐标、建筑面积 m²、结构体系、材质色板、正交平面图 SVG 路径与纵剖面图）、事务所荣誉及委托阶段集中存放于 src/content.ts。
  - 完整遵循 prefers-reduced-motion，并确保在 1440x900 与 390x844 视口下零控制台报错、零横向溢出。

## 变量
- [BRAND] — 建筑事务所名称（默认：「科瓦建筑事务所」）。虚构建筑事务所名称
- [CITY] — 事务所主城（默认：「苏黎世」）。展示于页头与版权落款的事务所总部城市
- [TAGLINE] — 事务所建筑主张（默认：「以自然之光雕琢巨石形体。」）。简短的首屏建筑宣言
- [EMAIL] — 事务所联络邮箱（默认：「studio@kewajianzu.ch」）。虚构事务所委托垂询邮箱
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/monolithic-architecture-studio-website 的小号「Template by VibeFather」链接（默认：是；删除本行即可移除）

下方「页面与区块」中的文案均针对默认值编写。如果你的变量值不同，请按相同字数、调性与结构改写每一处标题、段落、标签与图像。布局、配色、字体与动效保持不变。
请将所有文案、图片路径与链接集中保存在单个内容文件（例如 `src/content.ts`）中并按区块索引，以便日后无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/monolithic-architecture-studio-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
