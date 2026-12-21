> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 圣诞网站装饰套件

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
构建一个极致打磨、工作室级别的**通用“一键圣诞化任意网站”装饰沙盒与即插即用代码套件**（'[STUDIO_NAME]'），预览 '[TARGET_BRAND]'（`[SITE_URL]`）并配以节日横幅 '[PROMO_COPY]'。整体风格仿照旗舰级开发者手作工作站（`#090D16` 黑曜石板工作台、`#131B2B` 精密控制面板、`#E11D48` 冬青浆果绯红、`#F5B942` 暖钨丝灯串金、`#10B981` 松杉翡翠绿、`#E8F1FF` 雪顶霜白），环绕一个鲜活的实时浏览器舞台，并工程化出一个高度模块化的 22+ TypeScript 文件系统：(1) **实时交互式多站点浏览器舞台与前后对比分幕帘** —— 逼真的浏览器外框显示 `[SITE_URL]`，可在 4 个内容丰富的交互式模拟网站（`SaaS Analytics Dashboard`、`Developer Documentation`、`Boutique Online Store`、`Creator Portfolio`）之间无缝切换，支持可编辑的 `[TARGET_BRAND]`、目标站点浅色/深色切换、桌面/移动预览宽度切换器，以及一个平滑可拖拽的**前 / 后节日分幕帘**；(2) **8 个实时可组合圣诞叠加引擎** —— (a) 物理雪花引擎（3 个视差深度层、风速、雪花形状：Classic Crystal / Soft Bokeh / Pixel Flakes、轻柔的鼠标旋涡排斥），(b) 头顶闪烁灯串花环与松枝/冬青角饰（SVG 悬链线缆配暖光辉光灯泡，4 种追逐模式：Steady Warm / Twinkle / Wave / Candy），(c) 磨砂雪顶 CSS 皮肤（逼真的有机雪堆静置于卡片、页眉与主 CTA 按钮之上，并带细小悬挂冰柱），(d) 光标星尘闪光拖尾与按需触发的**飞行圣诞雪橇掠过**动画横穿视口，(e) 节日公告丝带（可编辑 `[PROMO_COPY]` + 可关闭），(f) 交互式浮动弹出圆球挂饰按钮（点击迸发节日金/绯红微型纸屑与铃声），(g) 4 套精选节日调色板预设（`Classic Holly`、`Nordic Frost`、`Champagne Gold`、`Candy Cane`），以及 (h) 可选的 Web Audio 铃声与温馨雪橇铃音效；(3) **真实动态代码与技能合成器** —— 点击 `Get Drop-In Code` 打开一个内容丰富的分标签代码工作室，生成真实、可复制、可下载的代码，反映每一个激活的开关与滑块：标签 1 **1 行零依赖 `<script>` IIFE**（实际上是自包含 JS，可在任意网站上注入雪花画布 + 花环 + 雪顶！），标签 2 **纯 CSS 节日主题与雪顶样式表**，标签 3 **带类型的 React `<ChristmasDecorator />` 组件**，标签 4 **AI 编码提示词 / 技能规范**；(4) **快捷氛围预设与可分享的 `#gift=` / `#kit=` 状态** —— 一键预设胶囊（`Subtle Executive Frost`、`Full Cozy Holiday`、`Playful E-Commerce Promo`、`Winter Night Minimal`）、可复制的实时配置 URL，以及 (5) **2x 前后对比展示 PNG 与 15s 网站变身宣传 `.webm` 导出器**（以 60fps 捕获动画分幕揭示与雪橇掠过！）。

- 受众：创始人、前端开发者、独立创作者、电商团队，以及希望为任意在线网站或应用添加有品位、零冗余圣诞魔力的设计师。
- 目标：让访客心想“我今晚就想把这个放到我自己的网站上！”——将即时的触觉视觉愉悦与真正实用、可直接复制的生产级代码片段相结合。
- 基调：利落的开发者手作感遇上温暖的冬日魔力：精致的深石板工具外框，衬托欢乐、发光的节日变身，零俗气杂乱。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态文件输出到 `dist/`。无后端、无服务端代码、无外部 API。
- 配置：
  - 在 vite.config.ts 中配置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包纯拉丁字符集的 @fontsource/fraunces（600、700）、@fontsource/plus-jakarta-sans（400、500、600、700）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/types/（decoratorConfig.ts）、src/presets/（holidayPresets.ts，4 套精选配色 + 4 套网站氛围预设）、src/overlays/（SnowfallCanvas.tsx 多层物理雪花，带光标旋涡；StringLightsGarland.tsx 悬链线 SVG 灯泡 + 松枝角落花环；CursorSparkleAndSleigh.tsx 飞行圣诞雪橇与拖尾；SnowCapStyles.ts 动态 CSS 霜冻/冰柱生成器；PopBaubleWidget.tsx 交互式彩纸装饰球；HolidayRibbon.tsx）、src/mockSites/（MockSaasSite.tsx、MockDocsSite.tsx、MockShopSite.tsx、MockPortfolioSite.tsx——每个都填充了真实的按钮、卡片、定价/指标数据以及雪帽目标钩子）、src/generators/（generateScriptSnippet.ts 真实自包含的原生 JS、generateCssSnippet.ts、generateReactSnippet.ts、generateAiPrompt.ts）、src/audio/（festiveAudio.ts 使用 Web Audio 实现雪橇铃音、装饰球爆裂声、开关点击声与环境微光音）、src/exporters/（exportDecoratorMedia.ts 导出 2x 前后对比展示 PNG 与 15s 变换 WebM）、src/store/（decoratorStore.ts，带 #gift= 哈希持久化）和 src/components/（StudioHeader.tsx、BrowserPreviewStage.tsx 带前后对比幕帘分割、ControlsRail.tsx、CodeExportModal.tsx、MediaExportModal.tsx）中架构 22+ 个模块化 TypeScript 文件。
  - 打开时立即激活 'Full Cozy Holiday' 预设，预览 'SaaS Analytics Dashboard'（`[TARGET_BRAND]`），浏览器顶部边缘有柔和闪烁的暖色小彩灯，轻柔的分层降雪，清晰的雪帽 CTA 按钮，以及一个不显眼的 'Trigger Sleigh Flyby' 和 'Get Drop-In Code' 操作栏。
  - 在 Playwright 中于 1440x900、1920x1080、390x844 移动端以及 prefers-reduced-motion 下彻底验证：切换全部 4 个模拟网站，切换全部 8 个覆盖层模块，拖动前后对比分割滑块，触发 Santa Sleigh Flyby，打开 Code Export 模态框并遍历全部 4 个标签页，验证实时动态代码更新，并测试 PNG/WebM 导出模态框，确保控制台零错误。

## 变量
- [STUDIO_NAME] — 装饰工作室名称（默认："HollyKit Studio"）。虚构的节日网页装饰工作室品牌
- [TARGET_BRAND] — 预览网站品牌（默认："Northbeam"）。在实时预览网站内显示的品牌名称
- [PROMO_COPY] — 节日丝带横幅（默认："Happy Holidays · Enjoy Complimentary Winter Shipping"）。可自定义的公告横幅文本
- [SITE_URL] — 预览域名栏（默认："northbeam.example"）。在实时浏览器界面中显示的模拟 URL
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/christmas-website-decorator-kit（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/christmas-website-decorator-kit?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
