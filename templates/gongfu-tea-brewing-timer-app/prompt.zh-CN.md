> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 功夫茶冲泡计时器应用

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的内容；其余一切保持不变。

## 简介
一款静谧无边框、温润陶釉与和纸质感的移动端 PWA 应用（[BRAND]，默认茶品「[DEFAULT_TEA]」，茶器「[DEFAULT_VESSEL]」）。将富有触感的圆形出汤计时器与渐进式多泡节奏编排、茶水比例计算、Web Audio 铜颂钵余韵提示音，以及离线品茗笔记融为一体。

- 受众：原叶茶饮者、功夫茶习茶人、注重手作仪式感的器物爱好者与崇尚沉静生活方式的应用用户。
- 目标：打造一位安静、不疾不徐、富有触感的移动端茶席伴侣，毫不费力地掌控多泡功夫茶出汤节律，绝不惊扰茶席清净。
- 基调：京都/台北陶艺茶室般的静谧气韵——温润手工和纸底色、素雅青瓷釉色、素烧陶土点缀、充裕留白与平和的编辑风排版。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 生成静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置：
  - 务必在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保 `dist/index.html` 加载相对路径 `./assets/...` 脚本与样式表（绝不使用绝对路径 `/assets/...`）。
  - 在 `src/main.tsx` 中引入 `@fontsource/cormorant-garamond`（500、600、700）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500）（仅限纯拉丁字体包——绝不引入 CJK 字体包！）。
  - 渲染纯粹的无边框移动端 PWA 布局（桌面端在 `#ECE8E0` 暖石色背景上居中呈现 `max-w-[430px] min-h-screen mx-auto`，在 390x844 移动端全屏无边贴合——绝不绘制假 iPhone 边框、刘海、灵动岛或系统状态栏）。
  - 使用 Web Audio API 合成温润逼真的多泛音铜颂钵清音（`src/lib/bowlChime.ts`，在点击「开始冲泡」时优雅解锁），并配套确定性的投茶克重比例计算、`°C`/`°F` 水温单位切换、渐进式多泡时长曲线，以及基于 localStorage 的品茗日志。

## 变量
- [BRAND] — 泡茶仪式应用名称（默认值：「盖碗手记」）。虚构的静谧茶席工具品牌
- [DEFAULT_TEA] — 默认加载茶品（默认值：「武夷岩茶」）。首次打开时预选的茶叶品类
- [DEFAULT_VESSEL] — 默认茶器副标题（默认值：「120 ml 陶泥盖碗」）。展示在当前冲泡顶栏下方
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/gongfu-tea-brewing-timer-app 的小号「Template by VibeFather」链接（默认：保留；删除此行即可移除）

「页面与区块」下的文案均按默认值编写。如果你的变量值不同，请按相同长度、基调与结构重写每一条标题、段落、标签与画面说明。布局、色彩、字体与动效保持原样。
请将所有文案、图片路径与链接集中存放在一个内容文件中（例如 `src/content.ts`），按区块键值索引，以便日后无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/gongfu-tea-brewing-timer-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
