> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 移动端生物识别人脸扫描光环

请严格按照以下规范构建本网站。将其中的 [VARIABLES] 替换为你自己的值，其余布局、样式与交互保持不变。

## 简介
面向 [BRAND] 打造的独立零装饰（zero-chrome）移动端生物识别人脸扫描验证光环 UI 组件，居中陈列于深邃黑曜石工作室画布（#090B10）。在无虚假手机边框与无外层页面装饰的利落深色磨砂玻璃卡片内，集成流体 SVG 同心扫描角框、60 刻度校准光学圆环、原创抽象几何面部轮廓特征网格，以及丝滑旋转的锥形光束，可通过交互状态胶囊与直接点击光环在「就绪」「扫描中」「已验证」（弹性翡翠弹簧勾选与光环爆发）与「重试」（阻尼横向弹簧抖动）四大状态间顺滑切换，并内置可选手势解锁的 Web Audio 和声提示音。

- 目标受众：打造生物识别验证浮层、转账授权弹窗与高信任安全校验光环的移动端产品设计师、金融科技前端工程师与设计系统架构师。
- 核心目标：在纯净 #090B10 工作室画布居中呈现单一博物馆级黑曜石玻璃移动端生物识别扫描验证光环组件，默认即以标志性活跃「扫描中」状态亮相，兼具旋转锥形光束、利落状态切换与一键 TSX/CSS 代码导出。
- 语气风格：精密暗黑 SaaS 工艺、光学黑曜石玻璃质感、沉稳加密安全感，触感克制而考究。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：motion (MIT)、lucide-react (ISC)、@fontsource-variable/plus-jakarta-sans (OFL-1.1)、@fontsource-variable/inter (OFL-1.1)、@fontsource-variable/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 以及 `build: { sourcemap: false, target: 'es2020' }`。
  - 在 `src/main.tsx` 中直接引入 `@fontsource-variable/plus-jakarta-sans`、`@fontsource-variable/inter` 与 `@fontsource-variable/jetbrains-mono`。
  - 在 `src/index.css` 中定义 GPU 合成的平滑锥形光束旋转、细微光学扫描线扫掠以及减弱动效（`prefers-reduced-motion`）回退的 CSS `@keyframes`。
  - 将全部可配置默认值（[BRAND]、[ACTION_TITLE]、[ACTION_DETAIL]、[SECURITY_BADGE]、[ACCENT_HEX]）、四个状态阶段（`ready`、`scanning`、`verified`、`retry`）对应的文案与等宽遥测数据、光学光谱强调色预设、光束转速预设以及可直接复制的 TSX/CSS 代码片段集中维护在 `src/content.ts`。
  - 将程序化 Web Audio API 合成音效（细腻和声扫描微鸣、清脆双音翡翠确认提示音、柔和阻尼双敲重试提示与轻柔胶囊点击声）封装在 `src/lib/sound.ts`，严格在用户手势后初始化且默认静音。
  - 按清晰模块拆分组件：`src/components/BiometricScanCard.tsx`（深色磨砂玻璃卡片容器、微标顶栏、交易上下文条、状态读数、分段状态触发胶囊与主操作按钮）、`src/components/FaceScanReticle.tsx`（多层 216px SVG 同心角框、60 刻度校准外环、旋转锥形光束遮罩、原创抽象几何面部轮廓网格、弹性 SVG 勾选爆发与重试抖动物理动效），以及 `src/components/StageControls.tsx`（严格固定于 `fixed bottom-4 right-4` 且带强制 `data-vf-stage-chrome` 属性的悬浮 Controls & Code 胶囊）。

## 变量
- [BRAND] — 虚构安全应用品牌名（默认：「隼盾金库」）。展示于卡片顶部微标行的虚构金融科技或安全金库应用名。
- [ACTION_TITLE] — 验证操作主标题（默认：「授权金库转账」）。生物识别扫描正在授权的简洁真实业务动作标题。
- [ACTION_DETAIL] — 交易或记录上下文信息（默认：「¥18,600.00 · 星澄清算通道」）。展示金额、收款方或记录编号的简短等宽信息行（绝不含日期）。
- [SECURITY_BADGE] — 无商业商标的安全标识胶囊文案（默认：「密钥安全区」）。位于卡片微标行右侧的简短虚构信任标识（绝不用真实商业商标）。
- [ACCENT_HEX] — 主光学扫描光束强调色 HEX（默认：「#38BDF8」）。用于旋转锥形扫描光束与激活状态胶囊高亮的发光主强调色。
- [CREDIT] — 在页脚（Controls 抽屉底部）保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/mobile-biometric-face-scan-ring（默认：保留；删除此行可移除）

以下「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、语气和结构改写每一处标题、段落、标签与图示；布局、配色、字体与动效严格保持不变。
请将全部文案、素材路径与链接集中存放在单个内容文件（如 `src/content.ts`）并按区块键名组织，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/mobile-biometric-face-scan-ring?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
