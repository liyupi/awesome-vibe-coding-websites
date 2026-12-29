> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 暗夜星空天文台木屋官网

请严格按照下方规范构建本网站。将文中的 [VARIABLES] 替换为你自己的内容，其余视觉、布局、交互与工程细节保持不变。

## 简介
这是一套博物馆级视觉水准的杂志感野奢酒店官网，专为 [BRAND] 打造——一座坐落于 [LOCATION] 的私密八栋巴塔哥尼亚伯特尔 1 级（Bortle-1）暗夜星空天文台木屋与荒野建筑秘境。网站将四幅风格高度统一的建筑与夜空全出血实景摄影，与真正可用的交互式天文工具融为一体：包含实时 Canvas/SVG 伯特尔 1 级夜空澄澈度与星等极限模拟器、南半球四季天体探秘日历、可交互观星套房建筑平面蓝图、零后端驻留与私人穹顶预约配置器（支持生成并打印 PDF 探秘档案）、天文学家 650nm 红移暗视觉切换模式，以及可选的纯代码合成 Web Audio 夜间泛音铃声，让精品野奢酒店展示升格为沉浸式观测站体验。

- 目标受众：挑剔的暗夜观星旅行者、天文摄影与目视观测爱好者、荒野建筑与野奢酒店收藏家、私人探险策划师，以及寻求定制数字旗舰官网的精品度假村开发者。
- 核心目标：让访客沉浸于 [BRAND] 的荒野静谧与建筑克制之美，通过交互式天文仪器直观展现伯特尔 1 级光学观测价值，并借由流畅的纯前端预约配置器将浏览兴趣转化为个性化的多晚行程档案。
- 品牌语气：建筑专著与野外天文台观测日志的结合——克制、富有感官质感、具备天文科学素养、兼具炉火温情，杜绝浮夸营销腔与陈词滥调的度假村话术。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：@tailwindcss/vite (MIT), lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。零后端、零服务端代码、零外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中设置 `base: './'`、`plugins: [react(), tailwindcss()]` 以及 `build: { sourcemap: false, target: 'es2022' }`，确保在任意子路径静态托管下均可正常运行。
  - 在 `src/main.tsx` 中引入自托管字体字重：`@fontsource/cormorant-garamond/400.css`、`500.css`、`600.css`、`400-italic.css`；`@fontsource/plus-jakarta-sans/400.css`、`500.css`、`600.css`；以及 `@fontsource/jetbrains-mono/400.css`、`500.css`。
  - 在 `src/index.css` 中使用 Tailwind CSS 4 `@theme` 定义全套设计令牌（`--color-obsidian: #090C11`、`--color-slate-surface: #121721`、`--color-basalt-line: #242D3D`、`--color-hearth-amber: #D89B48`、`--color-twilight-cobalt: #2D5E9E`、`--color-plaster-parchment: #EFE9DE`、`--color-glacial-mist: #9AA6B8`、`--color-crimson-night: #B84A39`），并配置字体变量与 `tabular-nums` 等宽数字规则。
  - 通过 `document.documentElement` 上的 `data-night-vision='true'` 属性支持可选的「天文学家暗视觉模式」，柔和地将主强调色与细线高光切换为 650nm 暗视觉深红（`#B84A39`），同时确保全站正文对比度始终高于 WCAG AA 标准。
  - 将代码清晰拆分为 18 个以上职责单一的 TypeScript 模块：`src/types/sanctuary.ts`、`src/content.ts`、`src/lib/audio.ts`（纯 Web Audio API 泛音铃声与机械微触感合成器）、`src/lib/celestial.ts`（伯特尔星等极限、月光干扰、视宁度角秒与南天星表计算引擎）、`src/lib/pricing.ts`（实时驻留报价与预约档案编号生成器）、`src/components/Navbar.tsx`、`src/components/TelemetryStrip.tsx`、`src/components/StarfieldCanvas.tsx`、`src/components/SkySimulator.tsx`、`src/components/HorizonAltitudeChart.tsx`、`src/components/SuiteFloorplanSvg.tsx`、`src/components/DossierModal.tsx`、`src/sections/HeroSection.tsx`、`src/sections/ArchitectureSection.tsx`、`src/sections/ObservatorySection.tsx`、`src/sections/SuitesSection.tsx`、`src/sections/SeasonsSection.tsx`、`src/sections/HearthGastronomySection.tsx`、`src/sections/ConciergeConfiguratorSection.tsx`、`src/sections/CharterFaqFooterSection.tsx`、`src/App.tsx` 与 `src/main.tsx`。
  - 在 `src/index.css` 中编写专属 `@media print` 打印样式，隐藏导航栏、Canvas 画布与交互表单控件，将当前生成的「探秘预约档案」以干净的浅底深墨纸张排版输出，杜绝断页错位。
  - 从下方「素材」章节将全部四张已验证的 WebP 建筑摄影图下载至 `public/images/`（`hero-observatory.webp`、`lounge-dusk.webp`、`telescope-dome.webp`、`suite-morning.webp`），在代码中通过 `./images/<filename>` 相对路径引用，并在项目根目录 `ASSETS.md` 中完整记录来源 URL 与授权信息。

## 变量
- [BRAND] — 天文台木屋品牌名（默认：「南冕奥瑞利亚星空木屋」）。显示于顶部导航字标、页面 `<title>`、探秘档案确认函及页脚。
- [LOCATION] — 地理山脊与经纬度坐标（默认：「巴塔哥尼亚圣克鲁斯·贝尔格拉诺湖脊 · 49°18'S 72°54'W」）。用于抵达交通说明、首屏遥测眉标与页脚坐标。
- [ELEVATION_AND_SKY] — 海拔与伯特尔暗夜评级（默认：「海拔 1,420 米 · 伯特尔 1 级暗夜 · 21.98 mag/arcsec²」）。展示于首屏元信息条与观测站遥测标题栏。
- [PRIMARY_CTA] — 主预约行动号召（默认：「预约你的暗夜观测季」）。用于首屏主按钮及顶部导航预约按钮。
- [CONCIERGE_EMAIL] — 私人礼宾联系邮箱（默认：「concierge@aureliaaustralis.example」）。展示于探秘预约档案与页脚的虚构联系邮箱。
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」链接至 https://vibefather.ai/t/dark-sky-observatory-lodge-website（默认保留；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值撰写。若你替换了上述变量，请按相同字数体量、叙事语气与结构同步改写所有标题、段落、标签与配图说明；布局结构、色彩体系、字体排版与动效规范保持不变。
请将全站文案、图片路径与链接集中维护在单一内容文件中（例如 `src/content.ts`），按区块键名组织，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/dark-sky-observatory-lodge-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
