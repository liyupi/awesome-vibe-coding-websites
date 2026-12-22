> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 即将上线页

严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的值，其余部分保持不变。

## 简介
为 [BRAND] 打造的单屏即将上线预告页，宣告其即将兑现的承诺：[PROMISE]。包含缓缓漂移的极光背景、指向 [DATE] 的实时倒计时、纯前端邮箱登记、三项特性预告以及极简页脚。全站仅一个页面 `index.html`，所有逻辑均在浏览器端运行。

- 受众：通过一条链接点进来的好奇访客，只愿意给你八秒钟：他们想知道即将推出什么、何时上线，以及留下邮箱是否毫无负担（确实如此）。
- 目标：收集通知邮箱。五秒内让访客看清产品承诺与倒计时；二十秒内让他们填下邮箱或干脆关掉标签页。
- 调性：沉静笃定：一个清晰承诺，不用感叹号，绝不出现「颠覆性」「革命性」之类的浮夸辞藻。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT)、react-dom (MIT)、motion（motion.dev，从 `'motion/react'` 导入）(MIT)、lucide-react (ISC)、tailwindcss (MIT)、postcss (MIT)、autoprefixer (MIT)、vite (MIT)、@vitejs/plugin-react (MIT)、typescript (Apache-2.0)、@fontsource-variable/sora (OFL-1.1)、@fontsource-variable/inter (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 生成静态文件。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 使用 `npm create vite@latest` 的 `react-ts` 模板初始化项目（若最新模板升级了主版本则锁定对应版本），仅保留一个真实 HTML 页面：`index.html`（入口为 `src/main.tsx`）。
  - `vite.config.ts`：`base: './'`，`plugins: [react()]`，`build: { outDir: 'dist', sourcemap: false, assetsInlineLimit: 0 }`。切勿将 `src/` 复制到 `dist/`。
  - 通过 PostCSS 配置 Tailwind 3.4，`content: ['./index.html', './src/**/*.{ts,tsx}']`。在 `tailwind.config.ts` 的 `theme.extend.colors` 中以 kebab-case 键名注册「设计规范」下的全部色彩（`night`、`panel`、`line`、`bone`、`mist`、`apricot`、`apricot-deep`、`apricot-mist`、`slateink`、`good`），并配置 `fontFamily`：`display: ['Sora Variable', 'system-ui', 'sans-serif']`，`sans: ['Inter Variable', 'system-ui', 'sans-serif']`。将 `borderRadius.DEFAULT` 设为 `10px`，并添加 `maxWidth: { shell: '720px' }`。
  - 在 `src/fonts.ts` 中导入 `'@fontsource-variable/sora'` 和 `'@fontsource-variable/inter'`；在入口文件中引入 `src/fonts.ts` 和 `src/index.css`。
  - 极光背景完全用 CSS 实现（`index.css`）：三个绝对定位的径向渐变层（雾杏红、深靛蓝 `#1B2547` 与紫罗兰 `#2A2350` 色调），不透明度 40%–60%，各自以不同周期在 26–40s 间执行 `alternate-infinite` 的位移与缩放动画；再叠加一层 SVG 噪点颗粒层（在 `index.css` 中仅定义一次内联 data-URI `feTurbulence`，不透明度 4%）。在 `prefers-reduced-motion` 下暂停关键帧（`animation-play-state: paused`）——渐变仍静态渲染。
  - 文件结构：`src/content.ts`（品牌名、承诺语、三项特性、倒计时标签等全部带类型文案）、`src/lib/brand.ts`（`brandSlug` 为将 [BRAND] 转为小写且连续非字母数字字符替换为 `'-'` 的标识，若为中文品牌可附带英文或拼音 slug；`emailDomain` 为去掉连字符的 `brandSlug + '.com'`）、`src/lib/storage.ts`（以 `try/catch` 封装的安全 `localStorage` 读写，键名为 `brandSlug + ':waitlist'`）、`src/lib/countdown.ts`（用 `new Date` 解析 [DATE]；`timeLeft(target)` 返回 `{ days, hours, minutes, seconds, done }`）。
  - 状态管理：`src/store/waitlist.ts` 是一个轻量外部状态库（`useSyncExternalStore`），保存持久化到 `localStorage` 的 `{ email, saved }`；另有一个每秒触发的时钟 Hook（倒计时跳动属于信息更新——在减少动态效果模式下仍继续走时，只是取消附加动画）。
  - `src/components/` 下的组件：`Aurora.tsx`（三层 CSS 极光 + 噪点）、`BrandMark.tsx`（绘制图标 + 字标）、`Countdown.tsx`（`CountCell.tsx`）、`EmailCapture.tsx`（内联表单校验状态）、`FeatureRow.tsx`（`FeatureChip.tsx`）、`MicroFooter.tsx`（`SocialChip.tsx`）、`Toast.tsx`。由 `src/pages/Soon.tsx` 组合拼装。
  - 倒计时：四个 `CountCell`（天 / 时 / 分 / 秒），使用 Sora 700 等宽数字 40px 搭配下方 11px 大写/细标雾银标签；数字直接切换不做跳动动画（靠 tabular figures 锁定宽度）；当归零后，整行淡入淡出切换为「我们已正式上线——请先查收你的收件箱。」
  - 邮箱登记：单个输入框（高度 52px，深夜底色填充，1px 界线边框，聚焦显示杏橙光环）+ 主按钮「上线时通知我」；采用内联校验（输入无效时在框下方以雾银字提示「这个邮箱看起来还没写完整」，不使用刺眼的红色警报）；提交成功后表单组合平滑淡入淡出切换为翠绿提示语「已保存在当前浏览器——演示页面不会发送邮件。正式上线通知将来自 `hello@` + emailDomain。」
  - 按「素材」章节要求编写 `public/favicon.svg`。`index.html`：设置 `<meta name='theme-color' content='#0B1023'>`、`<link rel='icon' href='./favicon.svg' type='image/svg+xml'>`、`<title>[BRAND] — 即将上线</title>`。
  - 按「素材」章节说明在项目根目录编写 `ASSETS.md`。
  - `dist/` 包含 `index.html`、带哈希的 JS/CSS、woff2 字体文件与 `favicon.svg`。总大小控制在 2 MB 以内。

## 变量
- [BRAND] — 品牌名称（默认：「渡轮记」）。虚构的产品名称，简洁单词或短词。用于标识、页面标题、页脚与联系邮箱（`hello@` + 去除连字符的 `brandSlug` + `.com`）。切勿使用真实产品名。
- [PROMISE] — 核心承诺语（默认：「在你推进发版时自动写好的交接笔记」）。一句克制具体的短语，点明即将发布的内容。用于改写 H1 第二行与特性标签，切忌浮夸吹嘘。
- [DATE] — 上线日期（默认：「January 14, 2027」）。倒计时指向的完整未来日期（保持 `new Date` 可直接解析的格式，如 `'January 14, 2027'`），确保演示时处于倒计时状态；该日期本身绝不直接印在页面上。
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」并链接至 https://vibefather.ai/t/coming-soon-page（默认：yes；删除此行即可移除）

以下「页面与区块」中的文案基于默认值撰写。如果你的变量值不同，请按相应主题重写所有标题、段落、标签与图片说明——保持相同篇幅、调性与结构。布局、配色、字体与动效严格维持如下规范。
请将所有文案、图片路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），按区块键值组织，便于日后无需改动组件即可替换内容。

## 设计规范
### 色彩
- 深夜靛蓝 `#0B1023` — 页面主底色——深邃靛蓝。
- 暗夜面板 `#131A36` — 输入框底色、标签胶囊底色、提示条底色。
- 星夜界线 `#28305A` — 1px 细边框：输入框、特性胶囊、分割线。
- 骨瓷浅白 `#EFF1F6` — 主正文、倒计时数字、品牌字标。
- 雾银浅灰 `#98A0BC` — 标签、提示语、校验说明、极简页脚。
- 暖杏橙 `#E8A26B` — 唯一的暖色强调：主按钮、聚焦光环、品牌徽标亮点、极光暖色层、选中态。
- 深杏焦糖 `#C9844F` — 主按钮悬停与按压态。
- 雾杏暗红 `#3A2E33` — 极光暖色层基底、标签轻染色。
- 焦墨深褐 `#1A1006` — 暖杏橙按钮上的深色文字。
- 静谧翠绿 `#69C08C` — 已保存状态文案、完成态勾选图标。

### 字体排版
- 展示体：H1、倒计时数字、品牌字标 — Sora：Sora (OFL)，字重 600/700
- 正文与界面：核心承诺、特性标签、页脚 — Inter；倒计时启用等宽数字（tabular numerals）：Inter (OFL)，字重 400/500

### 布局与动效
- 间距：8px 基准单位。单列居中布局，最大宽度 720px，左右内边距 24px；整屏为单一 `100dvh` 纵向 flex 容器：顶部 `12vh` 处放置品牌标识，居中区域放置承诺语 + 倒计时 + 邮箱登记，底部放置特性预告与极简页脚。字号体系：H1 `clamp(34px, 5vw, 56px)` Sora 700 行高 1.08；承诺语 17px Inter 400 / 行高 1.6 雾银色 92% 不透明度、最大宽度 46ch；倒计时数字 40px Sora 700 等宽数字搭配 11px 标签；特性胶囊 14px Inter 500；页脚 12.5px。按钮：高度 52px，Inter 600 14px；主按钮采用暖杏橙填充配焦墨深褐文字。输入框：高度 52px，深夜靛蓝→暗夜面板填充，聚焦显示暖杏橙边框 + 2px 偏移光环。全局聚焦态：2px 暖杏橙外轮廓、3px 偏移。
- 圆角：输入框、按钮与提示条 10px；特性胶囊与社交胶囊 999px。
- 动效：缓动函数：`--ease-out cubic-bezier(0.22, 0.61, 0.36, 1)`。沉稳夜航节奏：除悬停态外无低于 500ms 的动效。
- 动效：极光：三层光晕按 26–40s `alternate-infinite` 关键帧缓缓漂移（位移 ±4%，缩放 `1→1.06`），错峰周期永不同步；颗粒噪点层保持静止。
- 动效：入场：标识淡入 400ms；承诺语上浮 10px 历时 600ms；倒计时延迟 150ms 后淡入 600ms；特性标签错峰 80ms；页脚最后淡入。
- 动效：倒计时：数字即时切换（信息优先）；每分钟整点秒数格标签微脉冲 4% 不透明度——在减少动态效果模式下完全移除。
- 动效：邮箱登记：输入框聚焦光环缓动 160ms；已保存状态淡入淡出 260ms；主按钮悬停加深至深杏焦糖 160ms。
- 动效：倒计时归零态：倒计时归零后，整行在 300ms 内淡入淡出切换为上线提示语，极光暖色层同步提亮一阶（通过类名切换，历时 600ms）。
- 动效：`prefers-reduced-motion: reduce` — 极光暂停（静态渐变）、无入场动画（内容即刻静止呈现）、无脉冲效果；倒计时保持走时；颜色悬停反馈保留。结合 `index.css` 中的 CSS `@media` 与 Motion 的 `useReducedMotion` 实现。
- 视觉图像：不使用任何照片与外部图片：极光为多层 CSS 渐变叠加内联 SVG 噪点颗粒；品牌徽标、特性胶囊与 favicon 均由代码绘制。社交胶囊使用通用 lucide 图标（`AtSign`、`Globe`、`Mail`）——绝不使用平台商标。图标仅限 `lucide-react`，描边宽度 1.75。

## 页面与区块
### 即将上线（`index.html`）
1. **内容文件与文案规范** — 下述全部文案基于默认值撰写（[BRAND] = 渡轮记，[PROMISE] = 在你推进发版时自动写好的交接笔记，[DATE] = January 14, 2027）。将全部字符串集中放在 `src/content.ts` 并由此渲染。若任意变量不同，请重写承诺语、三个特性胶囊与页脚标语使其契合该产品，同时保持数量不变（3 项特性、3 个社交胶囊）。特性胶囊：「边写边记」（`PenLine`）——「决策发生即刻记录在案」；「宛如出自你手」（`BookOpen`）——「贴合你的表达习惯，而非生硬模板」；「告别空白页面」（`Sparkles`）——「草稿已预填就绪，只需轻松微调」。页脚语：`hello@` + emailDomain + ` · 静心打磨中`。社交胶囊：`AtSign`「长毛象风动态」、`Globe`「官网示例」、`Mail`「邮件联系」——均为惰性 `'#'` 锚点，带 `title='演示链接（示例）'`。所有数字、链接与声明均保持示例诚实。
   布局：不适用
   动效：不适用
2. **品牌标识与核心承诺** — `BrandMark`：36px 代码绘制徽标（一个由六个圆点组成的摩天轮圆环，其中一枚座舱点亮为暖杏橙——内联 SVG）并排品牌字标 `[BRAND]`（Sora 700 20px）。下方为主标题 H1：「就快好了。」第二行以雾银色呈现承诺语（「[PROMISE]」，字号为 H1 的 60%，Inter 400）。
   布局：居中对齐；标识位于 `12vh`；H1 最大宽度 `20ch`。
3. **倒计时与邮箱登记** — 倒计时行（四个单元格，单元格之间以 2px 界线竖条分隔，不做外框盒子）。下方一行轻声说明：「即将上线——不发周刊，仅一封上线通知，此后保持安静」（12.5px 雾银色）。紧接下方为 `EmailCapture`：输入框占位提示「you@somewhere.com」+ 主按钮「上线时通知我」；输入框下方常驻小字说明「示例表单：仅保存在当前浏览器。」；提交成功后按「配置要点」切换为静谧翠绿确认语。
   布局：居中单列，间距 20px；登记行最大宽度 420px。
4. **特性预告与极简页脚** — `FeatureRow`：三个 `FeatureChip` 横向排成一行（视口窄于 560px 时折行为纵列）：暗夜面板底色图标座 + 特性标题（Inter 500 14px 骨瓷浅白）+ 一行说明（12.5px 雾银色）。`MicroFooter`：顶部 1px 星夜界线细边框，高 20px：左侧为社交胶囊；右侧为「© [BRAND]」与链接至 https://vibefather.ai 的「Built with a VibeFather template」。
   布局：特性行间距 24px；页脚固定贴合底部，内边距 24px。

## 素材
- 图片：完全不含图片：极光背景由 CSS 渐变与 `index.css` 中定义的一层内联 SVG 噪点 data-URI 叠加构成；徽标、标签胶囊与 favicon 均由代码绘制。切勿拉取或外链任何外部资源。
- 图片：在项目根目录编写 `ASSETS.md`，列出代码绘制的素材（极光图层、颗粒噪点、品牌徽标、社交胶囊、favicon——注明「代码原创绘制」）以及 npm 依赖包：`@fontsource-variable/sora` 与 `@fontsource-variable/inter` (OFL-1.1) 和 `lucide-react` (ISC)。
- 图标：仅使用 `lucide-react`：`AtSign`、`BookOpen`、`Globe`、`Mail`、`PenLine`、`Sparkles`。描边宽度 1.75，尺寸 14–18px，继承当前文字色。`public/favicon.svg`：`viewBox="0 0 32 32"`，32x32 圆角矩形填充 `#0B1023`，内绘摩天轮徽标（骨瓷浅白圆环轮廓加六枚圆点，其中一枚为暖杏橙座舱）。不含任何平台或品牌商标。
- 字体：安装 `@fontsource-variable/sora` 与 `@fontsource-variable/inter`，按「配置要点」在 `src/fonts.ts` 中引入。Vite 会将 woff2 字体打包进 `dist/`。

## 禁忌事项
- 无后端、无表单提交、无 API 请求、无统计埋点、无 Cookie：邮箱登记仅存入 `localStorage` 并如实告知；社交胶囊均为惰性演示锚点。
- 所有站内链接均指向当前页面本身（`./index.html`）——绝不指向裸目录；全站严格仅此一页。
- 不得出现真实产品名、平台标志或社交媒体商标；品牌名、徽标与胶囊均为虚构与通用绘制。
- 除倒计时本身外不制造虚假紧迫感或上线日期宣传；[DATE] 为虚构未来默认值且绝不在页面上打印日期；页面任何位置均不出现年份。
- 不使用任何照片、插画或第三方素材；背景纯由 CSS 独立实现。
- 全部资源自托管：字体通过 Fontsource 引入，图标使用 npm 包或内联 SVG。禁止使用 CDN `<script>` 或 `<link>` 标签，禁止加载 Google Fonts。
- 生产构建：代码压缩、无 source maps、不得将 `src/` 复制到 `dist/`，单条命令 `npm run build`，`dist/` 产物体积小于 2 MB。
- 除极简页脚的署名链接外，页面内不得提及 VibeFather。
- 遵循 `prefers-reduced-motion`：暂停极光动画、关闭入场动效与脉冲；倒计时继续走时，邮箱登记保持完全可用。
- 页面必须在 `1440x900` 桌面端与 `390x844` 移动端流畅适配（窄屏自动折列，倒计时格按需 2x2 排布）且零控制台报错；输入框、按钮与胶囊均支持纯键盘操作并具备清晰的聚焦光环。

---
— Prompt by VibeFather · https://vibefather.ai/t/coming-soon-page · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
