> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 阿尔卑斯单一麦芽威士忌酒厂官网

请严格按照下方规范构建本网站。使用你自己的内容替换方括号中的 [VARIABLES]，其余所有视觉、布局、交互与工程细节保持不变。

## 简介
面向高海拔瑞士阿尔卑斯单一麦芽威士忌酒厂的旗舰级奢华暗色建筑官网。整站融合四幅定制全出血纪实摄影作品，以及交互式四阶段铜壶蒸馏工艺台账、定制 SVG 冰川融水矿物质海拔剖面图、交互式地下石窖酒桶库位浏览器与熟成出酒测算器、精选单一庄园限量装瓶目录及品鉴抽屉、交互式八轴径向风味轮 SVG、多步骤私人品鉴沙龙预约抽屉，以及可选的手势触发 Web Audio 触感音效反馈。

- 目标受众：单一麦芽威士忌藏家、私人原桶买家、高端美食旅行者、烈酒进口商，以及探访高山蒸馏厂并预约品鉴席位的建筑与款待美学访客。
- 核心目标：从开屏暮色高山酒厂建筑画面即确立权威工艺与建筑质感，通过交互式感官与酒窖工具直观印证高海拔熟成风土，最终引导访客预约私人品鉴席位并提交产季配额申请。
- 品牌语气：建筑美学、克制沉静、富有感官层次且具备权威感——宛如瑞士高山建筑设计专著与首席蒸馏师保税酒窖账簿的结合。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API 调用。
- 环境与工程配置：
  - 在 `vite.config.ts` 中配置 `@tailwindcss/vite` (MIT)、`base: './'` 及 `build: { sourcemap: false }`，确保 `dist/index.html` 仅加载相对路径 `./assets/...` 资源且不生成任何 source map。
  - 在 `src/index.css` 中通过 `@import 'tailwindcss';` 与 `@theme` 定义 Tailwind CSS 4 设计令牌，声明 `--font-display`（`Cormorant Garamond`）、`--font-sans`（`Plus Jakarta Sans`）、`--font-mono`（`JetBrains Mono`）以及完整的阿尔卑斯玄武岩与锻烧古铜配色体系。
  - 在 `src/main.tsx` 中本地引入 `@fontsource/cormorant-garamond`（500、600、700）、`@fontsource/plus-jakarta-sans`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500、600）实现字体全自托管。
  - 将四幅托管摄影底片从 https://media.vibefather.ai/assets/f3927f6a-1ade-449e-b525-edb99afae0f6/ 下载至 `public/images/` 并统一使用相对路径 `./images/...` 引用；在项目根目录的 `ASSETS.md` 中完整记录这四个文件及授权署名。
  - 将工程模块化拆分为 22 个以上职责清晰的文件：`src/main.tsx`、`src/App.tsx`、`src/index.css`、`src/content.ts`、`src/types/distillery.ts`、`src/utils/audio.ts`、`src/utils/caskMath.ts`、`src/hooks/useScrollSpy.ts`、`src/components/Navbar.tsx`、`src/components/HeroStillhouse.tsx`、`src/components/CopperCraftSection.tsx`、`src/components/AquiferSection.tsx`、`src/components/ElevationProfileChart.tsx`、`src/components/CellarSection.tsx`、`src/components/CaskCellarExplorer.tsx`、`src/components/CaskMaturationCalculator.tsx`、`src/components/ReleasesSection.tsx`、`src/components/ReleaseDetailDrawer.tsx`、`src/components/SensorySection.tsx`、`src/components/SpiritFlavorWheel.tsx`、`src/components/TastingRoomSection.tsx`、`src/components/TastingBookingDrawer.tsx`、`src/components/CaskInquiryDrawer.tsx`、`src/components/FaqSection.tsx` 与 `src/components/Footer.tsx`（共 25 个模块化文件）。
  - 将全部页面文案、海拔采样点、酒窖库位清单、单一庄园装瓶参数、品鉴酒单、FAQ 条目与图片路径集中存放于 `src/content.ts`，以便无需改动组件逻辑即可一键替换品牌内容。

## 变量
- [BRAND] — 酒厂品牌名称（默认：「瓦尔多恩高山威士忌酒厂」）。虚构的高海拔单一麦芽酒厂名，严禁使用真实烈酒品牌。
- [BRAND_SLUG] — 小写域名标识（默认："valdorn"）。用于礼宾邮箱 `concierge@[BRAND_SLUG].ch`、私人原桶邮箱 `private-casks@[BRAND_SLUG].ch` 与预约确认编号。
- [CRAFT_TAGLINE] — 首屏风土工艺副标题（默认：「冰川融水 · 明火铜壶蒸馏 · 海拔 1,780 m」）。置于首屏主标题下方的建筑风土短句。
- [OFFERING_BADGE] — 产季眉标（默认：「高海拔单一麦芽 · 第四产季」）。采用产季或版次序数，不含任何公历年份。
- [HERO_METRIC] — 核心稀缺与熟成证明（默认：「每产季限量 140 桶 · 1.4% 阿尔卑斯天使份额」）。锚定于首屏建筑数据栏的主指标。
- [ALTITUDE_BAND] — 山地海拔与山谷坐标（默认：「海拔 1,780 m · 上恩加丁花岗岩山脊」）。展示于顶栏海拔标签、冰川水系剖面与访客台账中。
- [CREDIT] — 在页脚保留一行小字 "Template by VibeFather" 并链接至 https://vibefather.ai/t/alpine-single-malt-whisky-website （默认：是；删除本行即可移除）

下方「页面与区块」中的示例文案按默认值编写。如你替换了变量值，请同步重写所有标题、段落、标签与图片说明，保持相近的篇幅、语气与信息结构；布局、色彩、字体与动效规范保持不变。
请将所有文案、图片路径和链接集中在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续直接替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/alpine-single-malt-whisky-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
