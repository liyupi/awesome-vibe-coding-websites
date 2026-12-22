> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 网页设计工作室网站

请严格按照以下说明构建此网站。仅将 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
一个为虚构小型网页设计与开发工作室打造的官网。首屏展示一叠由代码绘制的浏览器窗口，随访客滚动如扇面般徐徐展开以呈现作品；配有带改造前后对比滑块和示例量化指标的案例研究；明码标价的固定套餐（启航版、成长版、定制版）及交付清单；交互式项目报价计算器（按页面数、CMS、在线商店、多语言与工期实时算出价格区间与周数）；五步合作流程时间线；工作室自研的成品模板小店；常见问题解答；以及需求沟通预约表单。整体采用纸张白、近黑 `#121212`、电光蓝 `#2F5BFF` 与小面积荧光青柠 `#C6FF3D` 点缀。

- 目标受众：需要搭建网站、且希望在发邮件沟通前就先摸清预算范围的小微企业主与独立执业者。
- 核心目标：在第一屏亮出作品实力，让访客轻松预估项目造价，并顺畅预约一次需求沟通通话。
- 语气风格：直白、坦诚、友善，像一位靠谱的实干型承建方：只谈价格、工期和交付明细，拒绝空洞的广告公司黑话。

## 技术栈
- 框架：Vite 6 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：motion (MIT)、lucide-react (ISC)、@fontsource-variable/bricolage-grotesque (OFL-1.1)、@fontsource-variable/instrument-sans (OFL-1.1)、@fontsource-variable/geist-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - `vite.config.ts`：`base: './'`，`build.sourcemap: false`，不将 `src/` 中任何文件复制到 `dist/`。
  - `tailwind.config.js`：扩展色板 `paper` `#FFFFFF`、`black` `#121212`、`grey` `#55565C`、`line` `#E6E6EA`、`blue` `#2F5BFF`、`blueTint` `#EEF2FF`、`lime` `#C6FF3D`；字体 `fontFamily.display` 为 `'Bricolage Grotesque Variable'`、`fontFamily.sans` 为 `'Instrument Sans Variable'`、`fontFamily.mono` 为 `'Geist Mono Variable'`。
  - `src/components/BrowserWindow.tsx` 用代码绘制浏览器窗口外壳（带三个圆点与网址胶囊栏的顶部窗框，以及由 CSS 色块拼搭的正文区）；`src/components/SitePreview.tsx` 利用少量基础块类型（导航栏、主标题、图块、卡片行、页脚）填充具体项目的版式。不使用任何真实截图。
  - 首屏为一个 220vh 高的滚动区块，内部嵌套 `sticky` 视口容器；对该区块使用 Motion `useScroll` 并通过 `useTransform` 驱动四个浏览器窗口的旋转角度、`x` 与 `y` 位移，使扇面展开与滚动进度绑定，而非与时间绑定。
  - `src/lib/estimate.ts` 将报价计算器导出为纯函数 `(pages, cms, shop, languages, fast, launchPrice) → { low, high, weeks }`，确保公式可直接单元测试。
  - 全部文案、作品、案例、套餐、计算器配置、流程步骤、成品模板、FAQ 与表单选项均以强类型对象集中存放在 `src/content.ts` 中；组件内不硬编码任何文案。
  - 报价计算器的输入状态持久化至 `localStorage`，键名为 `[BRAND_SLUG]-estimate`（其中 `[BRAND_SLUG]` 为 `[BRAND]` 转小写并以连字符连接后的标识）。

## 变量
- [BRAND] — 工作室名称（默认：「龙骨造站」）
- [CITY] — 所在城市（默认：「杭州」）
- [LAUNCH_PRICE] — 启航版套餐价格（涵盖最多 5 个页面）（默认：「$3,200」）
- [CREDIT] — 在页脚保留一行小号「Template by VibeFather」链接并指向 https://vibefather.ai/t/web-design-studio-website（默认：yes；删除此行即可移除）

下方「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请按相同的长度、语气和结构重写每一条标题、段落、标签与画面描述；布局、配色、字体与动效保持如下规范不变。
请将所有文案、图片路径与链接集中存放在单一内容文件中（例如 `src/content.ts`），按区块键值组织，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/web-design-studio-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
