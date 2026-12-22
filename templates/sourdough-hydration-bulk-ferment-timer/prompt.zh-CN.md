> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 酸种水合与主发酵计时器

请严格按照以下说明构建此网站。仅将 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
一款无边框、离线优先的手工酸种面包水合计算器与主发酵计时器 PWA，品牌名为 [BRAND]（批次标签「[BATCH_TAG]」，初始配方「[DEFAULT_FORMULA]」，厨房室温「[DEFAULT_TEMP]」°C）。可精准计算克重配方、绘制随厨房室温变化的发酵耗时曲线、通过 Web Audio 为每一次拉伸折叠奏响轻柔木铃提醒，并将烘焙日志持久化保存至 `localStorage`。

- 目标受众：需要一款快速、无广告厨房伴侣的家庭酸种烘焙爱好者、周末面包制作者、西点发烧友及微型烘焙坊师傅。
- 核心目标：彻底消除水合比例换算与室温主发酵时长的盲猜——大号清晰的克重读数隔着操作台也能一眼看清，支持轻点勾选称量进度，并配有温和的折叠闹铃。
- 语气风格：温暖的北欧手工烘焙坊质感——本色石磨面粉米白、烘焙栗壳深棕墨色、温润陶土琥珀计时环，以及毫不费力的厨房易读性。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 在 `vite.config.ts` 中始终设置 `base: './'` 与 `build.sourcemap: false`，确保 `dist/index.html` 加载相对路径 `./assets/...` 脚本与样式表（绝不使用绝对路径 `/assets/...`）。
  - 在 `src/main.tsx` 中引入 `@fontsource/cormorant-garamond`（500、600、700）、`@fontsource/plus-jakarta-sans`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500、600）。
  - 在 390×844 移动端与 1440×900 桌面端均渲染真正的贴边响应式 PWA 壳层（绝不套用假 iPhone 边框、刘海或手机样机外框）。
  - 实现精确的烘焙百分比数学公式（计入 100% 水合天然酵种中的面粉/水分拆分，算出真实有效含水量！）、基于环境温度的 Q10 指数发酵曲线估算、Web Audio 合成木铃折叠提示音，以及写入 `localStorage` 的气孔风味日志持久化。

## 变量
- [BRAND] — 酸种烘焙 PWA 名称（默认：「酵时计」）。虚构手工烘焙伴侣名称
- [DEFAULT_FORMULA] — 初始预载面包配方（默认：「乡村圆包 · 75% 含水」）。初始激活的面包预设
- [DEFAULT_TEMP] — 初始面团/厨房温度 °C（默认：「23」）。介于 18 至 30 °C 的环境温度
- [BATCH_TAG] — 烘焙批次徽章（不含日历年份）（默认：「第 14 炉 · 周末乡村欧包」）。克制的批次计数标签
- [CREDIT] — 在页脚保留一行小号「Template by VibeFather」链接并指向 https://vibefather.ai/t/sourdough-hydration-bulk-ferment-timer（默认：yes；删除此行即可移除）

下方「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请按相同的长度、语气和结构重写每一条标题、段落、标签与画面描述；布局、配色、字体与动效保持如下规范不变。
请将所有文案、图片路径与链接集中存放在单一内容文件中（例如 `src/content.ts`），按区块键值组织，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/sourdough-hydration-bulk-ferment-timer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
