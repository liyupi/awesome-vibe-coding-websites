> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 太空科技创业公司网站

请严格按照以下说明构建本网站。将 `[VARIABLES]` 替换为你自己的内容，其余部分保持不变。

## 简介
为虚构航天科技公司 [BRAND] 构建单页品牌营销网站，其核心星座项目 [CONSTELLATION] 致力于提供 [SERVICE]。页面底层铺设一块固定于视口之后的双层视差星空 Canvas。首屏以动态轨道示意图为核心视觉锚点：经纬网格行星、三条纤细椭圆轨道、带渐隐信号蓝遥测尾迹的代码绘制卫星，以及定时跳动模拟数值的等宽遥测标签。后续依次展开：配关键数字的任务概览、等宽字体的航天器规格表（标明为模拟设计目标）、带脉冲地面站与轨道弧线的风格化覆盖地球仪、包含六项虚构里程碑与状态标签（不含日期）的纵向发射清单导轨、纯文字虚构投资方矩阵、包含三个在招岗位的招聘条带，以及页脚。纯静态站点，无后端、无表单，行动号召按钮均为 mailto 链接。所有视觉图形均由代码绘制。

- 目标受众：评估偏远地区通信方案的企业运维与物联网团队、航空航天合作伙伴、早期投资人，以及正在选择下一站工作的工程师；同时也适合希望塑造克制深空专业形象的使命驱动型硬件初创公司创始人。
- 核心目标：让读者在一次纵向浏览中感受到该航天任务扎实可信、资金充沛且正在招贤纳士——读懂 [CONSTELLATION] 的价值、认可团队严谨的工程纪律（明确标示设计目标与模拟遥测），并最终落到申请容量或加入团队的行动入口。
- 语气风格：任务控制中心般的冷静克制。简短陈述句、宽字距全大写标签、具体示例数字，不用感叹号，拒绝宇宙陈词滥调。整体文案听起来如同经验丰富的飞行指挥官向客户做任务简报。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT)、react-dom (MIT)、tailwindcss (MIT)、motion (MIT)、vite (MIT)、typescript (Apache-2.0)、@fontsource-variable/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/space-mono (OFL-1.1)
- 构建：`npm run build` → 生成静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 使用 `npm create vite@latest` 的 `react-ts` 模板初始化项目，随后安装 tailwindcss 3.4、motion 与三个 Fontsource 字体包。
  - `vite.config.ts`：`base: './'`，`build: { outDir: 'dist', sourcemap: false, assetsInlineLimit: 0 }`。切勿将 `src/` 复制到 `dist/` 中。
  - `tailwind.config.js`：`content` 覆盖 `index.html` 与 `src/**/*.{ts,tsx}`；`theme.extend.colors` 精确映射：`void` `#05070d`、`panel` `#0b111c`、`panelraise` `#101826`、`star` `#e9eef6`、`dim` `#8a97ab`、`hairline` `'rgba(233,238,246,0.14)'`、`signal` `#4db8ff`、`signalorb` `'rgba(77,184,255,0.28)'`；`theme.extend.fontFamily`：`display` `['Space Grotesk Variable','sans-serif']`、`text` `['Inter','sans-serif']`、`mono` `['Space Mono','monospace']`。
  - 在 `src/main.ts` 中引入字体：`@fontsource-variable/space-grotesk`、`@fontsource/inter/400.css`、`@fontsource/inter/500.css`、`@fontsource/space-mono/400.css`、`@fontsource/space-mono/700.css`。
  - 文件结构：`src/content.ts` 集中存放全部文案（首屏、遥测标签、任务介绍、规格行、覆盖区域、里程碑、投资方、岗位、页脚）；`src/starfield.ts` 实现 Canvas 星空图层；`src/components/` 包含 `Header`、`Hero`、`OrbitDiagram`、`StarField`、`Mission`、`Spacecraft`、`Coverage`、`GlobeMap`、`Manifest`、`Investors`、`Careers`、`Footer`；`src/App.tsx` 负责页面组装；`src/index.css` 包含关键帧动画与减少动态效果覆盖规则。
  - 星空背景：一块固定于页面后方的 Canvas，适配 DPR（上限 2），分 A 层（230 颗星，半径 0.4–1.1，透明度 0.25–0.6，漂移 -1.2 px/s，滚动视差 0.12x）与 B 层（80 颗星，半径 1.2–2.2，透明度 0.5–0.95，漂移 -2.4 px/s，滚动视差 0.3x；其中 12 颗以 2–5s 正弦周期闪烁）。每次加载均由固定种子伪随机数生成器（`seed 20260104`，`mulberry32`）确定性生成同一星图布局，严禁使用 `Math.random`。标签页隐藏时暂停循环。
  - 轨道卫星与遥测通过轻量 `useTick` 钩子共享同一个 `requestAnimationFrame` 时钟；遥测数值每 900ms 跳动更新一次。在 `prefers-reduced-motion` 下仅渲染 `t = 0` 静态一帧并停止循环。
  - 滚动显隐采用 `motion/react` 的 `whileInView`（`once: true`，`viewport: { margin: '-12% 0px' }`）；发射清单导轨绘制采用基于该区块的 `useScroll` 滚动进度驱动。
  - 全部文案存放于 `src/content.ts`。当任意变量偏离默认值时，必须重写其中全部文案以适配新的品牌、星座、服务内容与基地地址，并维持相同篇幅、结构与语气。
  - 按“文档与顶栏”要求手写 `public/favicon.svg`。`<title>[BRAND]</title>`，`lang` 设为 `'zh-CN'`。在项目根目录编写 `ASSETS.md`，列明三个 Fontsource 字体包（OFL-1.1）与原创 favicon，不存在其他第三方文件。

## 变量
- [BRAND] — 公司名称（默认值：「索湾轨道科技」）。用于字标、`<title>`、页脚以及由此生成的 mailto 链接（`capacity@<brand-slug>.example`）。
- [CONSTELLATION] — 项目或星座名称（默认值：「隼阵列」）。简洁有力的星座名称，出现在首屏眉标、任务标题与发射清单中。
- [SERVICE] — 星座交付的核心服务（默认值：「直连站点的遥测回传」）。用于句中的服务短语，例如「在轨推进剂转注与存储」。
- [HQ_LINE] — 基地地址行（默认值：「梅里贝尔港长岸机场 4 号机库」）。展示在页脚中，其末段或核心地点用于招聘卡片地点标注。
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」，链接至 https://vibefather.ai/t/space-tech-startup-website（默认：保留；删除本行即可移除）

以下“页面与区块”中的示例文案均基于默认值撰写。若你修改了变量值，请同步重写所有标题、段落、标签与配图说明——保持同等篇幅、语气与结构；布局、配色、字体与动效保持不变。
请将全部文案、图片路径与链接集中存放在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可整体替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/space-tech-startup-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
