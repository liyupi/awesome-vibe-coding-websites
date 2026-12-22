> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 电影感滚动产品故事

严格按照以下说明构建此网站。仅将 `[VARIABLES]` 替换为你自己的内容，其余细节全部保持不变。

## 简介
为虚构制造商 [BRAND] 旗下的 [PRODUCT_TYPE] [PRODUCT] 打造一个电影短片式的单页发布官网：随着页面滚动，六个满幅电影场景依次钉住并交叉叠化，呈现三层视差纵深、宽银幕黑边与逐字打出的字幕、动态跳升的核心参数、最终多角度实车揭示，以及支持选色与尺码的吸顶预订面板。

- 目标受众：28–50 岁的城市通勤者，正打算用一台两轮座驾替代家中第二辆汽车或漫长的公共交通通勤，既注重工业设计，也希望在支付订金前看到扎实的数据（续航、整备质量、充电时长）。
- 核心目标：先让访客沉浸于骑行氛围，再以硬核参数建立信赖，最终促成转化——在选定涂装与车架尺码后，以可退还的 [DEPOSIT] 订金预订 [PRODUCT]。
- 语气风格：电影质感、克制、笃定。使用电影字幕般的短句陈述与具体的时间、里程数字，不用感叹号，拒绝营销热词。

## 技术栈
- 框架：Vite 5 + 原生 TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：gsap 3（core、ScrollTrigger、MotionPathPlugin）（GSAP Standard 'no charge' license，免费且允许商用）、lenis（MIT）、lucide（ISC）、tailwindcss（MIT）、postcss（MIT）、autoprefixer（MIT）、vite（MIT）、typescript（Apache-2.0）、@fontsource/barlow-condensed（OFL-1.1）、@fontsource-variable/manrope（OFL-1.1）、@fontsource/ibm-plex-mono（OFL-1.1）
- 构建命令：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 使用 `npm create vite@latest` 的 `vanilla-ts` 模板初始化项目。单页入口：项目根目录 `index.html` 内含 `<div id='app'>`，入口文件 `src/main.ts`。
  - `vite.config.ts`：`base: './'`，`build: { outDir: 'dist', sourcemap: false, assetsInlineLimit: 0 }`。切勿将 `src/` 复制到 `dist/`。
  - 通过 PostCSS 接入 Tailwind 3.4，`content: ['./index.html', './src/**/*.ts']`。在 `tailwind.config.ts` 中将「设计规范」的全部颜色加入 `theme.extend.colors`，采用 kebab-case 键名（`night`、`charcoal`、`ash`、`bone`、`haze`、`dusk`、`ember`、`volt`），并配置 `fontFamily`：`display: ['"Barlow Condensed"', 'Arial Narrow', 'sans-serif']`、`sans: ['"Manrope Variable"', 'system-ui', 'sans-serif']`、`mono: ['"IBM Plex Mono"', 'ui-monospace', 'monospace']`。
  - `src/fonts.ts` 导入 `'@fontsource/barlow-condensed/600.css'`、`'@fontsource/barlow-condensed/800.css'`、`'@fontsource-variable/manrope'`、`'@fontsource/ibm-plex-mono/400.css'` 与 `'@fontsource/ibm-plex-mono/500.css'`；`main.ts` 导入 `src/fonts.ts` 和 `src/style.css`（包含 Tailwind 层、字幕光标 keyframes、滚动提示 keyframes 以及 `@media (prefers-reduced-motion: reduce)` 块）。
  - 目录结构：`src/content.ts`（全部文案、场景、字幕、参数、视角、色板、尺码、常见问题、图片路径与固定种子绘制数据）、`src/lib/brand.ts`（`brandSlug`、联系邮箱、本地存储键名）、`src/lib/storage.ts`（带 `try/catch` 的安全 `localStorage` 读写）、`src/render.ts`（根据内容渲染全部 DOM）、`src/scenes/art.ts`（用于霞光、山脊、雨丝、等高线、路线、海拔剖面、光轨与噪点的内联 SVG 生成器）、`src/film.ts`（主时间轴）、`src/typing.ts`、`src/countup.ts`、`src/header.ts`、`src/preorder.ts`、`src/faq.ts`、`src/reduced.ts`。
  - 在 `src/film.ts` 中仅调用一次 `gsap.registerPlugin(ScrollTrigger, MotionPathPlugin)`。仅在未开启减弱动效时创建 Lenis；在 `#film` 中所有图片解码完成（对 `img.decode()` 执行 Promise）后调用 `ScrollTrigger.refresh()`。
  - 首次构建前，使用 `curl -L -o` 按精确文件名将「素材」中列出的全部图片下载至 `public/images/`。构建过程本身不发起任何网络请求。
  - `index.html`：`lang='zh-CN'`（或随内容语言），`<meta name='theme-color' content='#0A0B0D'>`，`<link rel='icon' href='./favicon.svg' type='image/svg+xml'>`，`<title>[BRAND] [PRODUCT] — 立即预订</title>`。`body` 背景设为 `#0A0B0D` 避免首帧白屏闪烁。
  - 按「素材」章节要求在项目根目录生成 `ASSETS.md`。
  - `dist/` 包含 `index.html`、带哈希的 JS/CSS、`woff2` 字体、`favicon.svg` 及六张图片，总大小控制在 8 MB 以内。

## 变量
- [BRAND] — 品牌名称（默认：「科维尔」）。虚构制造商名称，用于字标、眉标、时间码栏、页脚、邮箱（`hello@` + `brandSlug` + `.com`）及 `localStorage` 键名前缀。严禁使用真实自行车或汽车品牌。
- [PRODUCT] — 产品型号（默认：「弧影 7」）。虚构车型名称，超大字号展示于场景 01、终章揭示、预订面板与页面标题中。需简洁短促（1–2 个词）以契合 H1 排版。
- [PRODUCT_TYPE] — 产品品类（默认：「城市电动通勤车」）。用于导语、预订面板说明以及全部参数与字幕改写。保持为自行车品类以便沿用附带的实车图像；若替换为其他品类，请同步替换六张图片。
- [PRICE] — 整车售价（默认：「$2,890」）。含货币符号的完整价格，分期月供由该价格自动计算（除以 24 并向上取整）。
- [DEPOSIT] — 预订订金（默认：「$100」）。可退还的预订金额，显示于 CTA 按钮、预订确认提示与常见问题中。
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/cinematic-scroll-product-story 的小号「Template by VibeFather」署名链接（默认：保留；删除本行即可移除）

「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按新的产品重写所有标题、段落、标签与图片说明——保持相近的长度、语气与结构；布局、配色、字体与动效规范保持不变。
将所有文案、图片路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），按区块键值组织，便于日后替换内容而无需改动组件。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/cinematic-scroll-product-story?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
