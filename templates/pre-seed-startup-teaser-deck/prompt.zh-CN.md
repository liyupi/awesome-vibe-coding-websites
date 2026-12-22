> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 种子前创业公司预告 Deck

请严格按照以下说明构建本网站。将 [VARIABLES] 替换为你自己的内容；其余部分保持不变。

## 简介
一款凌厉紧凑的 10 页 16:9 种子前创始人路演预告 Deck，服务于 [BRAND]（[ONE_LINE_HOOK]），专为在 90 秒内打动天使投资人而打造。高对比度动感编辑配色：深邃墨黑（#0C0E12）、粉笔米白（#F7F6F2）、电光酸黄（#C6FF00）与信号钴蓝（#2563EB）。全部 10 页高度聚焦、绝无密密麻麻文字墙：（01）一句直击封面的开场钩子，展示 [BRAND]、[ONE_LINE_HOOK]、「[RAISE_AMOUNT] 种子前 SAFE」胶囊与键盘操作提示；（02）切肤痛点（3 组超大痛点成本数字 + SVG 摩擦时间轴）；（03）逆向洞察（为何现有流程彻底失效 + 架构迁移前后对比图）；（04）可点击交互式原型预览（真实可交互：在第 04 页内直接嵌入迷你可点击产品 UI 演示，让天使投资人自由切换 3 个实时工作流步骤并观察右侧输出卡片即时更新）；（05）早期验证与试点拉动（候补名单增长曲线 SVG、极简几何虚构设计伙伴徽标、试点客户转化原话）；（06）交互式自下而上市场规模计算器（真实可交互：通过目标中端市场客户数 5K–100K、年均客单价 $4K–$36K 及务实 3 年渗透率 1%–8% 滑块，实时计算自下而上 TAM、SAM 与第 3 年 ARR，并驱动动态同心 SVG 条形图）；（07）时机窗口与不对称分发楔子；（08）创始人与市场契合度（两位虚构联合创始人与利落的过往战绩里程碑，零公历年份）；（09）种子前融资需求与 18 个月里程碑（[RAISE_AMOUNT] SAFE 资金分配 SVG 甜甜圈图，覆盖研发、试点增长、基础设施 + 3 个清晰解锁节点）；（10）尾页天使直连（[FOUNDER_EMAIL] + 一键「复制投资人备忘录链接」交互）。完备的演示导航支持：左/右方向键/空格/Home/End 切页、触屏滑动、底部电光酸黄极细进度条 + 页码计数（01/10）、`G` 缩略图总览、`N` 演讲者备注 + 计时秒表、`F` 全屏模式，以及专属 `@media print` 单页一屏 PDF 导出。

- 目标受众：技术出身的种子前创始人、独立黑客，以及面向天使投资人与微型 VC 路演的早期创业者。
- 核心目标：交付一份锋利、高信念感的 10 页预告 Deck，让天使投资人 90 秒即可快速浏览，在第 4 页与第 6 页直接上手体验，并干净导出 PDF。
- 整体调性：直截了当、充满张力、高信息密度、零废话——锐利的技术创始人信念感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/syne (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要求：
  - 在 `vite.config.ts` 中设置 `base: './'` 和 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中引入 `@fontsource/syne`（600、700、800）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500、600）。
  - 在 `src/index.css` 中编写 `@media print` 样式并声明 `@page { size: 16in 9in; margin: 0; }`，每页干净输出一张 16:9 幻灯片并隐藏所有操作控件。
  - 将全部 10 页幻灯片文案、原型步骤、市场规模默认参数与演讲者备注集中维护于 `src/content.ts`。

## 变量
- [BRAND] — 创业公司品牌名（默认：「中继网格」）。虚构种子前创业公司名称
- [ONE_LINE_HOOK] — 一句话路演钩子（默认：「面向跨区域物流车队的零人工对账结算引擎。」）。精炼的 8–12 词天使路演一句话介绍
- [RAISE_AMOUNT] — 种子前融资目标（默认：「150 万美元」）。SAFE 轮融资规模
- [FOUNDER_EMAIL] — 创始人联系邮箱（默认：「founders@relaymesh.example」）。虚构创始人邮箱
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」链接至 https://vibefather.ai/t/pre-seed-startup-teaser-deck（默认：是；删除此行即可移除）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步改写每一处标题、段落、标签与配图说明——保持相近长度、语气与结构。布局、配色、字体与动效保持原样。
请将所有文案、图片路径和链接集中存放在单一内容文件中（例如 `src/content.ts`），按区块键名组织，方便日后直接替换内容而无需改动组件。

## 设计规范
### 色彩
- 深邃黑曜 `#0C0E12` — 主深色戏剧化幻灯片背景与浅色页主墨色
- 粉笔米白 `#F7F6F2` — 交替高对比度浅色幻灯片背景
- 电光酸黄 `#C6FF00` — 高能量核心指标高亮、进度条与当前原型标签
- 信号钴蓝 `#2563EB` — 次级图表序列与自下而上 SOM 高亮
- 石墨面板 `#161922` — 嵌入式原型模拟框与计算器表面
- 微妙细线 `#272C3A` — 1px 网格分割线与表格标尺

### 字体排版
- 粗重高冲击力幻灯片标题与核心巨型数字：Syne (OFL)，字重 600/700/800
- 易扫读要点、原型界面标签与演讲者备注：Inter (OFL)，字重 400/500/600
- SAFE 条款、ARR 测算值、页码计数（01/10）与数据标签：JetBrains Mono (OFL)，字重 400/500/600

### 布局与动效
- 间距：1440x900 桌面端采用留白舒展的居中 16:9 剧场画幅；390x844 移动端转为流畅可滑动的单页卡片。
- 圆角：锐利 6px–8px 现代创始人几何框体。
- 动效：利落 200ms 切页过渡、SVG 市场条形实时生长、交互式原型步骤高亮，遵循 `prefers-reduced-motion`。
- 视觉图像：纯代码绘制的架构 SVG 图表、可点击实时产品 UI 模拟、自下而上同心 TAM/SAM/SOM 条形图及定制几何徽标。

## 页面与区块
### [BRAND] — 种子前路演预告 Deck（`index.html`）
1. **16:9 路演剧场与悬浮演讲者控制栏** — 流畅浏览全部 10 页高对比度幻灯片，支持键盘（左/右/空格/Home/End）、触控滑动、底部电光酸黄进度轨、`01/10` 计数器、总览网格（`G`）、演讲者备注与计时器（`N`）、全屏（`F`）以及打印 PDF 按钮。
   布局：1440x900 下居中 16:9 画框；390x844 下全高可滑动幻灯片布局。
   动效：干脆利落的 200ms 淡入滑动。
2. **交互第 04 页（产品原型）与第 06 页（市场规模计算器）** — 第 04 页内嵌 [BRAND] 的 3 步可点击实时 UI 工作流演示；第 06 页内嵌目标客户数 / ACV / 渗透率 % 实时滑块，动态演算 TAM、SAM 与第 3 年 ARR。
   布局：16:9 画布内的双栏拆分交互模块。
   动效：瞬时响应式状态更新。
3. **总览缩略图网格（`G`）与演讲者备注抽屉（`N`）** — 5x2 缩略图快速跳转弹窗（`G`）+ 可折叠演讲逐字稿与实时秒表（`N`），在 `@media print` 模式下自动隐藏。
   布局：利落的半透明深色浮层。
   动效：克制微幅缩放淡入。

## 素材
- 图像：代码绘制（SVG/CSS）：交互式产品工作流模拟、痛点摩擦时间轴、增长曲线、TAM/SAM/SOM 可视化图表以及 SAFE 资金分配甜甜圈图。
- 图标：lucide-react (ISC) 提供 `chevron-left`、`chevron-right`、`grid`、`file-text`、`maximize-2`、`printer`、`sliders`、`copy`、`check`、`zap` 与 `x` 图标。
- 字体：通过 `@fontsource/syne`、`@fontsource/inter` 和 `@fontsource/jetbrains-mono` 自托管（全部为 OFL-1.1）。

## 禁忌事项
- 绝不提及真实风投基金、加速器或知名创业公司（例如 Y Combinator、Sequoia、a16z、Stripe、Uber、Airbnb、OpenAI）。
- 绝不在幻灯片、里程碑或页脚中显示具体公历年份——统一使用「第 1–18 个月」或「第 1–3 年」。
- 绝不在页面任何位置渲染「Template by VibeFather」或任何 VibeFather 水印。
- 绝不使用裸目录链接如 `href='./'`——所有站内链接必须使用 `'#section'` 或 `'./index.html'`。

---
— Prompt by VibeFather · https://vibefather.ai/t/pre-seed-startup-teaser-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
