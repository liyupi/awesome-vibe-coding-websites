> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 产品更新日志页

请严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [PRODUCT]（[SUMMARY]）打造一份单页产品更新日志：极细时间轴上串联九条带版本号的更新记录、带实时计数的类型筛选器、可一键复制的版本锚点、纯客户端本地订阅面板以及一个示意 RSS 订阅胶囊。整站仅此一页 `index.html`，全部功能在浏览器内运行。

- 目标受众：看到更新红点后想迅速扫一眼“改了什么”的老用户，以及将发版节奏视为信任信号的评估者。两者都需要具体扎实的说明，而非空洞营销。
- 目标：在十五秒内回答“有哪些新变化”并赢得订阅。滚动一屏内访客已读完三条更新标题；滚动两屏内已尝试筛选“修复”或复制一条版本链接。
- 语气风格：地道更新日志口吻：具体、克制，聊到 Bug 时偶带一丝幽默。每条记录都用一句话说清改了什么以及为何重要。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT)、react-dom (MIT)、motion（motion.dev，从 `'motion/react'` 导入）(MIT)、lucide-react (ISC)、tailwindcss (MIT)、postcss (MIT)、autoprefixer (MIT)、vite (MIT)、@vitejs/plugin-react (MIT)、typescript (Apache-2.0)、@fontsource/dm-serif-display (OFL-1.1)、@fontsource-variable/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 配置说明：
  - 使用 `npm create vite@latest` 的 `react-ts` 模板初始化项目（如最新模板升级了主版本则锁定对应版本），只保留一个真实 HTML 页面：`index.html`（入口为 `src/main.tsx`）。
  - `vite.config.ts`：`base: './'`，`plugins: [react()]`，`build: { outDir: 'dist', sourcemap: false, assetsInlineLimit: 0 }`。切勿将 `src/` 复制到 `dist/` 中。
  - 通过 PostCSS 接入 Tailwind 3.4，`content: ['./index.html', './src/**/*.{ts,tsx}']`。在 `tailwind.config.ts` 的 `theme.extend.colors` 中以 kebab-case 键名注册「设计规范」中的全部颜色（`warmwhite`、`panel`、`line`、`ink`、`softink`、`violet`、`violet-deep`、`violet-mist`、`feature`、`fix`、`breaking`、`improvement`、`good`），配置 `fontFamily`：`display: ['DM Serif Display', 'Georgia', 'serif']`、`sans: ['Inter Variable', 'system-ui', 'sans-serif']`、`mono: ['JetBrains Mono', 'ui-monospace', 'monospace']`。将 `borderRadius.DEFAULT` 设为 `8px`，并添加 `maxWidth: { read: '760px' }`。
  - 在 `src/fonts.ts` 中导入 `'@fontsource/dm-serif-display/400.css'`、`'@fontsource-variable/inter'` 以及 `'@fontsource/jetbrains-mono/400.css'` 与 `'500.css'`；在入口文件中引入 `src/fonts.ts` 与 `src/index.css`。
  - 文件结构：`src/content.ts`（产品名、简介、九条更新记录——`{ version, title, types: ('feature'|'improvement'|'fix'|'breaking')[], standfirst, changes: string[], note?: string }`、订阅文案及全部字符串，完整类型定义）、`src/lib/brand.ts`（`productSlug` 为 `[PRODUCT]` 转小写并将连续非字母数字字符替换为 `'-'`，`emailDomain = productSlug 去除连字符 + '.com'`，`feedUrl = './feed.xml'`（演示路径，绝不真实请求））、`src/lib/storage.ts`（使用 `try/catch` 包裹的安全 `localStorage` 读写，键名为 `productSlug + ':sub'`）、`src/lib/anchors.ts`（`versionToAnchor('2.4.1') → 'v2-4-1'`）。
  - 状态管理：`src/store/filter.ts` 是基于 `useSyncExternalStore` 的轻量外部 store，保存当前激活的类型筛选集合（空集表示全部）；`src/store/sub.ts` 保存持久化至 `localStorage` 的 `{ email, saved }`。
  - `src/components/` 中的组件：`SlimHeader.tsx`（`Wordmark.tsx`、`NewChip.tsx`）、`FilterBar.tsx`（带计数的 `TypeChip.tsx`）、`Timeline.tsx`（`EntryBlock.tsx`：`VersionChip.tsx`、`EntryTitle.tsx`、`TagRow.tsx`、`ChangeList.tsx`、`AnchorLink.tsx`、`NoteLine.tsx`）、`SubscribePanel.tsx`、`FeedChip.tsx`、`Footer.tsx`。由 `src/pages/Changelog.tsx` 统一组合。
  - `AnchorLink`：悬停或聚焦更新条目时在标题行浮现的 `Link2` 图标；点击后将完整锚点路径（兼容 `location.origin`：`./index.html#v2-4-1`）复制至剪贴板并切换为 `Check` 对勾保持 1.2s；每条记录携带 `id={anchor}` 并设置适配粘性页眉的 `scroll-margin-top`。
  - 筛选行为：类型与激活集合相交的记录保持满不透明度，其余记录在 180ms 内淡出至 22% 不透明度并微沉 2px——保持原位不重排；计数行同步由「当前显示 9 / 9 条」变为「当前显示 3 / 9 条」；有激活筛选时出现「清除」胶囊。各 `TypeChip` 上的数字始终显示真实总数（而非筛选后数量）。
  - 按「素材」要求创建 `public/favicon.svg`。`index.html`：设置 `lang="zh-CN"`（英文版 `lang="en"`），`<meta name='theme-color' content='#FBFAF7'>`，`<link rel='icon' href='./favicon.svg' type='image/svg+xml'>`，`<title>[PRODUCT] — 更新日志</title>`。
  - 按「素材」要求在项目根目录编写 `ASSETS.md`。
  - `dist/` 仅包含 `index.html`、带哈希的 JS/CSS、woff2 字体文件与 `favicon.svg`，总大小控制在 3 MB 以内。

## 变量
- [PRODUCT] — 产品名称（默认：「轻托盘」）。虚构的产品名称，简洁易记。用于顶部字标、页面标题、页脚与联系邮箱（`notes@` + 去除连字符的 `productSlug` + `.com`）。绝不使用真实产品名。
- [SUMMARY] — 产品一句话定位（默认：「一款专为手速太快总误关标签页的人设计的托盘式任务应用」）。简短具体的定位短语，用于重写页眉副标题、各条更新记录及订阅文案，使整份日志贴合该产品。
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」链接至 https://vibefather.ai/t/product-changelog-page（默认：保留；删除此行即可移除）

下方「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请相应重写所有标题、段落、标签与画面内容——保持相近的篇幅、语气与结构。布局、配色、字体与动效保持原样不变。
将所有文案、图片路径与链接集中保存在一个内容文件（例如 `src/content.ts`）中并按区块索引，以便日后无需改动组件即可替换内容。

## 设计规范
### 配色
- 暖纸白 `#FBFAF7` — 全站页面背景。
- 面板纯白 `#FFFFFF` — 订阅面板、胶囊悬停底色。
- 细线灰米 `#E5E1D8` — 1px 极细线：时间轴轨道、卡片边框、分隔线。
- 墨黑 `#1F211C` — 标题、正文与图标。
- 柔墨灰 `#5F6258` — 导语、计数、图注与附注。
- 鸢尾紫 `#6D5BD0` — 唯一主强调色：版本胶囊边框与文字、锚点、链接、主按钮、焦点环与激活筛选填充。
- 深鸢尾紫 `#54469F` — 悬停与按下状态。
- 浅紫雾 `#EDEAF9` — 激活胶囊底色、标签底色与条目悬停微光。
- 新功能绿 `#2F7D5B` — 「新功能（feature）」标签色。
- 优化蓝 `#3E6B9E` — 「优化（improvement）」标签色。
- 修复琥珀 `#B0812A` — 「修复（fix）」标签色。
- 破坏性变更红 `#B4443C` — 「破坏性变更（breaking）」标签色——克制使用且绝不单靠颜色表意（标签须带文字）。
- 翠绿 `#3E7A52` — 订阅成功提示与复制成功对勾。

### 字体排印
- 展示标题：页面大标题、各条更新标题——富有个性的衬线体 DM Serif Display：DM Serif Display (OFL)，字重 400
- 正文与界面：导语、变更项、标签、按钮——Inter：Inter (OFL)，字重 400/500/600
- 等宽字体：版本胶囊、锚点 ID、订阅源胶囊与快捷键附注：JetBrains Mono (OFL)，字重 400/500

### 布局与动效
- 间距：8px 基准单位。阅读单栏最大宽度 760px 居中，左右内边距 32px（视口小于 640px 时为 20px）。时间轴：左侧 12px 处绘制 1px 细线轨道并嵌条目圆点；各条更新间距 56px；所有条目均开放排布（不套卡片框），仅以极细线勾勒秩序。字号层级：页面标题 34px DM Serif；条目标题 22px DM Serif；导语 15.5px Inter 400 / 行高 1.6 柔墨灰；变更列表 15px / 行高 1.65 墨黑无序列表（项距 6px）；版本胶囊等宽 13px，1px 鸢尾紫边框配纯白底；类型标签 11px 大写 600 字距 0.08em，置于对应色 12% 浅底上；计数 13px 等宽柔墨灰。按钮高 44px，Inter 600 13.5px，主按钮鸢尾紫底配白字。输入框高 44px，纯白底、1px 细线边框，聚焦时鸢尾紫边框加 2px 外扩焦点环。全局焦点态：2px 鸢尾紫轮廓，偏移 3px。
- 圆角：标签、按钮、输入框与面板 8px；版本胶囊与订阅源胶囊 999px。
- 动效：缓动曲线 `--ease-out: cubic-bezier(0.22, 0.61, 0.36, 1)`。如纸页般静谧：除条目的初次显现外，一切过渡均不超过 240ms。
- 动效：条目显现：每条记录进入视口时在 400ms 内上浮 8px（Motion `whileInView`，`once`）；时间轴轨道在初次可见时自上而下绘出（`scaleY 0→1`，600ms）。
- 动效：筛选过滤：按规范在 180ms 内淡化下沉；`TypeChip` 底色 140ms 交叉淡变；计数行 160ms 交叉淡变。
- 动效：`AnchorLink`：悬停或聚焦条目时图标 140ms 淡入；复制切换为对勾时 120ms 轻弹缩放。
- 动效：含破坏性变更（Breaking）标签的条目：首次显现时轨道圆点轻搏一次 4px 脉冲（减少动态效果下关闭）。
- 动效：订阅交互：240ms 交叉淡变至翠绿成功提示；校验提示 160ms 淡入。
- 动效：链接：`.link-draw` 在悬停与 `focus-visible` 时于 240ms 内延展出 1px `currentColor` 下划线。
- 动效：`prefers-reduced-motion: reduce` 模式下：关闭显现动画、轨道绘制与脉冲效果；筛选仅通过不透明度即时淡化；页面静止且完整可用。在 `index.css` 中结合 CSS `@media` 与 Motion 的 `useReducedMotion` 实现。
- 图像风格：不使用任何照片或插画：整页纯粹依靠排版、胶囊与极细线构建美感；圆点、标签与 favicon 均以代码绘制。图标仅使用 `lucide-react`，统一描边宽度 1.75。

## 页面与区块
### 更新日志（`index.html`）
1. **内容文件与文案规则** — 下方所有文案均基于默认值编写（`[PRODUCT]` = 轻托盘，`[SUMMARY]` = 一款专为手速太快总误关标签页的人设计的托盘式任务应用）。将全部字符串与九条更新记录写入 `src/content.ts` 并由此渲染。若变量发生变化，请重写顶部简介、全部更新条目与订阅提示，使日志贴合对应产品，同时保持数量与结构不变（9 条更新；涵盖 `feature`/`improvement`/`fix`/`breaking` 四类；至少一条破坏性变更附带迁移说明）。九条记录明细（版本 · 标题 · 类型 · 导语 · 变更点 · 附注）：`2.4.1`「托盘不再闪烁」`[fix]`「一个只在周三现身的重绘 Bug（开玩笑的——其实是刷新时触发）」— 变更：「修复了拖拽途中关闭标签页导致的托盘闪烁问题」；「移除了不小心发上线的 console.log（它之前一直在默默打招呼）」。`2.4.0`「托盘套托盘」`[feature]`「献给收纳狂热者的嵌套子托盘」—「新增：支持在一个托盘内嵌套另一个托盘（最多三层）」；「长按托盘标题栏即可一键折叠」；附注：「快捷键：拖拽放置时按住 Shift 可自动嵌套」。`2.3.2`「更快的冷启动」`[improvement]`「赶在你的咖啡泡好之前打开」—「冷启动耗时由 1.2s 降至 380ms（示例数值）」；「精简了两个几乎只剩 README 的冗余依赖」。`2.3.0`「搜遍一切」`[feature, improvement]`「一个搜索框，贯通所有托盘」—「新增：Ctrl+K 全局搜索标题、笔记与已关闭托盘」；「搜索结果直接预览所在托盘路径」。`2.2.4`「彻底靠谱的撤销」`[fix]`「现在撤销真的能稳稳撤销了」—「修复了极少数情况下撤销会跳过拖拽操作的问题」；「撤销历史步数翻倍」。`2.2.0`「真正的深色模式」`[feature]`「不是简单反色，而是逐色精调」—「全新主题自动跟随系统外观」；「我们测遍的每一处对比度均已达标」。`2.1.3`「告别同步冲突」`[fix]`「两台设备，一个托盘，零丢失标签」—「同步冲突改为智能合并，不再粗暴覆盖」；附注：「如果你在此版本前遇到过冲突，上方日志条目附有恢复指引」。`2.1.0`「分享整个托盘」`[feature]`「发出去的是清爽托盘，不是一团乱麻」—「支持生成只读托盘分享链接」；「接收方可实时查看后续更新」。`2.0.0`「焕新底层架构」`[breaking]`「你们呼声最高的 2.0 来了」—「以“托盘”取代“列表”成为核心对象」；「重新映射了键盘快捷键（详见指南）」；附注：「迁移说明：应用内向导将引导旧列表无痛迁移，全程约一分钟」。订阅引导语：「每次发版直达收件箱——每个版本仅一封邮件，绝无多余打扰。」
   布局：不适用
   动效：不适用
2. **纤薄页眉** — 左侧：字标「[PRODUCT]」（DM Serif 22px），下方一行「更新日志 · [SUMMARY]」（10.5px 柔墨灰，单行截断）。右侧：`NewChip`——展示最新版本号的等宽鸢尾紫边框胶囊 `v2.4.1`，旁配紧凑主按钮「订阅更新」→ `#subscribe`。
   布局：顶部粘性定位，高 60px，暖纸白 95% 不透明度配背景模糊，底部 1px 细线边框。
3. **导语与筛选栏** — 页眉下方展示页面标题「[PRODUCT] 的最新动态」（34px DM Serif）与单行导语「九个版本，最新在前——只列版本号，不假装编造日期。」下方为 `FilterBar`：四枚多选切换 `TypeChip`（新功能 4 · 优化 3 · 修复 3 · 破坏性变更 1——计数为等宽 12px）、实时计数「当前显示 9 / 9 条」，以及有激活条件时出现的「清除」胶囊。
   布局：置于阅读单栏内，距导语下方 24px，不吸顶。
4. **时间轴条目** — 九条 `EntryBlock` 沿左侧细线轨道排布：轨道圆点（最新版本填鸢尾紫；破坏性变更条目圆点用破坏性变更红），首行为 `VersionChip` + 类型标签行 + `AnchorLink`，其下依次为条目标题、导语、`ChangeList`（项目符号列表，项距 6px）及左侧带 1px 鸢尾紫竖线的可选 `NoteLine`（等宽提示读来如提交脚注）。条目绝不展示日期，严格按版本号降序排列。
   布局：轨道位于左侧 12px；条目缩进 32px；条目间距 56px。
5. **订阅面板、订阅源与页脚** — 区块 `id='subscribe'`：`SubscribePanel`（纯白面板、细线边框、顶部 1px 鸢尾紫细条）：标题「每个版本一封邮件」；诚实说明「示例表单——本演示仅将你的邮箱保存在当前浏览器；真实更新日志将由 `notes@` + `emailDomain` 发送」；邮箱输入框与主按钮「订阅」；提交成功后切换为翠绿提示「已订阅（仅存于当前浏览器）。在 2.5.0 发布前保持静默。」旁侧为 `FeedChip`：线描 `Rss` 图标 + `feed.xml` 等宽标签，作为静态示意链接（`title` 为「演示订阅源链接（示例）」）。页脚：左侧字标 + `notes@` + `emailDomain`；右侧「© [PRODUCT]. 示例更新日志；以上版本号均属虚构。」及「Built with a VibeFather template」链接至 https://vibefather.ai。
   布局：订阅面板与订阅源胶囊同行排布（面板自适应伸展，胶囊居其侧；视口小于 640px 时纵向堆叠）；页脚高 72px，顶部 1px 细线。

## 素材
- 图像：全站零图片：圆点、胶囊、标签与 favicon 均以代码绘制。严禁抓取或外链任何图片资源。
- 图像：在项目根目录编写 `ASSETS.md`，列出所有代码绘制资源（时间轴轨道、圆点、版本/类型胶囊、订阅源胶囊、favicon——注明「代码原创绘制」）以及 npm 依赖包：`@fontsource/dm-serif-display`、`@fontsource-variable/inter`、`@fontsource/jetbrains-mono`（OFL-1.1）与 `lucide-react`（ISC）。
- 图标：仅使用 `lucide-react`：`Check`、`Link2`、`Rss`、`Sparkles`、`Wrench`（未用亦无妨）、`Zap`。描边宽度 1.75，尺寸 14–18px，颜色继承上下文。`public/favicon.svg`：`viewBox="0 0 32 32"`，填充 `#1F211C` 的 32x32 圆角方块，内置 `#6D5BD0` 等宽风格 `'v'` 字形加一枚小圆点（呼应版本胶囊）。不使用任何品牌标志。
- 字体：安装 `@fontsource/dm-serif-display`、`@fontsource-variable/inter` 与 `@fontsource/jetbrains-mono`，并按「技术栈」配置在 `src/fonts.ts` 中导入。Vite 会将 woff2 字体直接打包进 `dist/`。

## 禁忌事项
- 无后端、无表单远端提交、无 API 请求：订阅仅写入 `localStorage` 并须在文案中如实说明；订阅源胶囊为静态示意链接，绝不生成或请求 `feed.xml`。
- 每个内部链接均须指向当前页面或锚点（`./index.html`、`#subscribe`、`./index.html#v2-4-0`）——严禁裸目录链接；全站严格仅此一页。
- 严禁出现真实产品、真实版本历史或抄袭来的发版说明；产品、版本号与变更细节均为自然具体的虚构示例内容。
- 任何位置严禁出现日期或时间戳：条目仅按版本号排序；不写“昨天发布”或任何年份——保留导语中“不编造日期”的小幽默。
- 禁止任何图片、照片或品牌 Logo；一切视觉元素皆由代码绘制。
- 全部资源自托管：字体经由 Fontsource，图标使用 npm 包或内联 SVG。禁用任何 CDN `<script>` 或 `<link>` 标签、Google Fonts 与第三方统计代码。
- 生产构建需压缩混淆，不含 source map，不将 `src/` 复制到 `dist/`，统一使用 `npm run build` 构建，输出目录 `dist/` 小于 3 MB。
- 除页脚署名链接外，页面内绝不提及 VibeFather；所有文案均为自然原创内容（英文原版为美式英语）。
- 遵循 `prefers-reduced-motion`：关闭显现动画与圆点脉冲，筛选仅通过不透明度淡化。
- 页面需在 1440x900 桌面端与 390x844 移动端（轨道缩进优雅收窄、标签整齐折行）流畅呈现且零控制台报错；筛选器、锚点、复制按钮、订阅表单与胶囊均支持纯键盘操作并呈现清晰焦点环。
- 无障碍访问：被筛选淡化的条目不可残留可聚焦链接——须为其设置 `aria-hidden` 与 `inert`，使键盘 Tab 顺序与视觉呈现完全一致；标签颜色始终搭配文字标签，绝不单靠颜色传递语义。

---
— 提示词由 VibeFather 提供 · https://vibefather.ai/t/product-changelog-page · CC BY-NC 4.0（非商业使用；商业用途需 VibeFather Pro 许可） · 申请移除：https://vibefather.ai/takedown
