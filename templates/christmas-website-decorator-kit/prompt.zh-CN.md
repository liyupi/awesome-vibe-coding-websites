> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 圣诞网站装饰工具包

严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值，其余内容保持不变。

## 简介
打造一款极致打磨、工作室级的 **通用「一键给任意网站换上圣诞装」装饰沙盒与即插即用代码工具包**（`[STUDIO_NAME]`），实时预览「[TARGET_BRAND]」（`[SITE_URL]`）并展示节日横幅「[PROMO_COPY]」。整体采用旗舰开发者工艺工作台视觉风格（`#090D16` 黑曜石深蓝工作台、`#131B2B` 精密控制面板、`#E11D48` 冬青浆果绯红、`#F5B942` 暖钨丝彩灯金、`#10B981` 云杉松针翠绿、`#E8F1FF` 积雪冰霜白）衬托充满生机的实时浏览器舞台，并架构 22 个以上高度模块化的 TypeScript 文件体系：（1）**实时交互式多站点浏览器舞台与前后对比分屏拉帘**——逼真浏览器外框显示 `[SITE_URL]`，可在 4 个内容丰满的可交互模拟网站（`SaaS 数据分析仪表盘`、`开发者文档`、`精品线上商店`、`创作者作品集`）之间无缝切换，支持实时编辑 `[TARGET_BRAND]`、目标站点浅色/深色模式切换、桌面/移动端预览宽度切换，以及丝滑可拖拽的 **装饰前 / 装饰后节日分屏拉帘**；（2）**8 套实时可组合圣诞叠加引擎**——（a）物理飘雪引擎（3 层视差景深、风速控制、雪花形态：经典冰晶 / 柔和光斑 / 像素雪花，以及轻柔的鼠标漩涡排斥），（b）顶部闪烁彩灯花环与松枝冬青转角垂饰（带暖光辉映灯泡的 SVG 悬链线灯串，4 种追光模式：常亮暖光 / 闪烁 / 波浪 / 糖果交替），（c）冰霜雪盖 CSS 皮肤（在卡片、页头与主 CTA 按钮顶部自然堆叠的有机积雪层与精致悬挂冰凌），（d）鼠标星尘闪烁拖尾与随时触发的 **圣诞老人驯鹿雪橇飞越视口** 动画，（e）节日公告丝带横幅（支持实时编辑 `[PROMO_COPY]` 与关闭），（f）交互式悬浮爆竹彩球挂件按钮（点击迸发节日金红微彩屑并播放清脆铃音），（g）4 套精选节日调色预设（`经典冬青`、`北欧霜雪`、`香槟流金`、`拐杖糖果`），以及（h）可选 Web Audio 铃铛与温馨雪橇铃声效；（3）**真实动态代码与技能合成器**——点击 `获取即插代码` 打开功能丰富的多标签代码工作室，实时生成可复制、可下载且完全映射每一个当前开关与滑块参数的真实代码：标签 1 **单行零依赖 `<script>` IIFE**（真正自包含的原生 JS，可在任意网站注入飘雪画布 + 彩灯花环 + 积雪帽！），标签 2 **纯 CSS 节日主题与雪盖样式表**，标签 3 **带类型定义的 React `<ChristmasDecorator />` 组件**，标签 4 **AI 编程提示词 / 技能规范**；（4）**一键氛围预设与可分享 `#gift=` / `#kit=` 状态**——一键预设胶囊（`克制商务微霜`、`温馨全景圣诞`、`趣味电商促销`、`冬夜极简`）及可复制的实时配置链接；（5）**2 倍高清前后对比展示图 PNG 与 15 秒站点焕新宣传片 `.webm` 导出器**（以 60fps 录制动态分屏揭晓与圣诞雪橇飞越！）。

- 受众：希望为任意线上网站或应用增添高雅、零臃肿圣诞魔法的创始人、前端开发者、独立创客、电商团队与设计师。
- 目标：让访客瞬间产生「今晚我就想把它装到自己网站上！」的冲动——将即时的触觉视觉愉悦与真正实用、复制即用的生产级代码片段完美结合。
- 语气：利落克制的开发者工艺美学邂逅温暖冬日魔法：精致的深色石板灰工具边框托起欢快闪耀的节日蜕变，拒绝俗套堆砌。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置与结构：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中本地打包纯拉丁字体 `@fontsource/fraunces`（600、700）、`@fontsource/plus-jakarta-sans`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500）。
  - 架构 22 个以上模块化 TypeScript 文件，分布在：`src/types/`（`decoratorConfig.ts`）、`src/presets/`（`holidayPresets.ts` 4 套精选调色板 + 4 套站点氛围预设）、`src/overlays/`（`SnowfallCanvas.tsx` 带鼠标漩涡的多层物理飘雪、`StringLightsGarland.tsx` SVG 悬链线灯泡与松枝转角垂饰、`CursorSparkleAndSleigh.tsx` 圣诞老人飞越雪橇与星尘拖尾、`SnowCapStyles.ts` 动态 CSS 积雪/冰凌生成器、`PopBaubleWidget.tsx` 交互式彩屑彩球、`HolidayRibbon.tsx`）、`src/mockSites/`（`MockSaasSite.tsx`、`MockDocsSite.tsx`、`MockShopSite.tsx`、`MockPortfolioSite.tsx`——每个站点均内容丰满，配有真实按钮、卡片、定价/指标与雪盖挂载钩子）、`src/generators/`（`generateScriptSnippet.ts` 真正自包含的原生 JS、`generateCssSnippet.ts`、`generateReactSnippet.ts`、`generateAiPrompt.ts`）、`src/audio/`（`festiveAudio.ts` Web Audio 雪橇铃声、彩球爆裂声、开关轻响与微光环境音）、`src/exporters/`（`exportDecoratorMedia.ts` 2x 前后对比展示 PNG 与 15s 焕新动画 WebM）、`src/store/`（`decoratorStore.ts` 支持 `#gift=` 哈希持久化），以及 `src/components/`（`StudioHeader.tsx`、`BrowserPreviewStage.tsx` 含前后分屏拉帘、`ControlsRail.tsx`、`CodeExportModal.tsx`、`MediaExportModal.tsx`）。
  - 页面打开即默认在「SaaS 数据分析仪表盘」预览（`[TARGET_BRAND]`）上启用「温馨全景圣诞」预设，浏览器顶缘闪烁着柔和温暖的彩灯，轻盈的分层雪花缓缓飘落，主 CTA 按钮顶覆细腻白雪，并配有低调优雅的 `触发雪橇飞越` 与 `获取即插代码` 操作栏。
  - 在 Playwright 中于 1440x900、1920x1080、390x844 移动端及 `prefers-reduced-motion` 下进行全面验证：切换全部 4 个模拟网站、开关全部 8 个叠加模块、拖动前后对比分屏滑块、触发圣诞老人雪橇飞越、打开代码导出弹窗切换全部 4 个标签页并验证代码实时动态更新、测试 PNG/WebM 导出弹窗，且控制台零报错。

## 变量
- [STUDIO_NAME] — 装饰工作室名称（默认：「冬青工坊」）。虚构的节日网站装饰工作室品牌名
- [TARGET_BRAND] — 预览网站品牌名（默认：「北光云枢」）。显示在实时预览模拟网站内的品牌名称
- [PROMO_COPY] — 节日丝带横幅文案（默认：「节日快乐 · 享冬日全场免邮礼遇」）。可自定义的节日公告栏文案
- [SITE_URL] — 预览域名地址栏（默认：「northbeam.example」）。显示在实时浏览器外框中的模拟网址
- [CREDIT] — 在页脚保留一个低调的「Template by VibeFather」链接，指向 https://vibefather.ai/t/christmas-website-decorator-kit（默认：保留；删除此行即可移除）

「页面与区块」中的文案均按默认值编写。如果你的变量值不同，请按相同长度、语气与结构重写每一处标题、段落、标签与画面文案。布局、色彩、字体与动效保持原样。
将所有文案、图片路径与链接集中存放在同一个内容文件（例如 `src/content.ts`）中并按区块索引，以便后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/christmas-website-decorator-kit?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
