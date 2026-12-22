> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 离线航班登机牌行程钱包

严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值；其余部分保持不变。

## 简介
一款为 [BRAND] 打造的零边框移动优先离线登机牌与行程钱包 PWA，预加载了“[TRIP_NAME]”（[TRAVELER_NAME] 的 [PRIMARY_ROUTE] 行程）。融合精致的齿孔撕边电子登机牌、实时转机时间线、交互式 2D 客舱座位图、随身行李清单以及基于 localStorage 的新增航班功能。

- 目标受众：高频国际商旅人士、数字游民以及构建出行伴侣 PWA 的独立开发者。
- 目标：提供一款疾速、一目了然、飞行模式随时可用的出行钱包，在 390x844 移动端呈现备受喜爱的原生应用手感，在 1440x900 桌面端无缝展开为清爽的双栏航旅控制台（绝不困在虚假的手机边框里）。
- 语气与调性：瑞士机场导视系统邂逅精致航空纸品——沉静清晰、高对比度航站楼标识与顺手自然的单指触控体验。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，使 dist/index.html 加载相对路径的 ./assets/... 脚本与样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk (500, 600, 700)、@fontsource/plus-jakarta-sans (400, 500, 600, 700) 和 @fontsource/jetbrains-mono (400, 500, 600)。
  - 将用户新增的登机牌、行李清单勾选进度和选座结果干净地持久化在 localStorage 的 `[BRAND_SLUG]_wallet_v1` 键下，并提供重置演示数据选项。

## 变量
- [BRAND] — 航班钱包应用名称（默认：“登机匣”）。虚构的航旅票夹 PWA 名称
- [BRAND_SLUG] — LocalStorage 存储键前缀（默认：“gatepocket”）。小写存储标识符
- [TRIP_NAME] — 当前多航段行程标题（默认：“京都 -> 哥本哈根 秋季航程”）。预加载行程标题
- [PRIMARY_ROUTE] — 主航段顶部标签（默认：“KIX -> CPH · AX 408 次航班”）。当前激活登机牌航线
- [TRAVELER_NAME] — 登机牌乘机人姓名（默认：“高桥 穹 / SORA TAKAHASHI”）。虚构乘机人姓名
- [CREDIT] — 在页脚保留一个精巧的“Template by VibeFather”链接指向 https://vibefather.ai/t/offline-flight-boarding-pass-trip-wallet（默认：yes；删除此行即可移除）

以下「页面与区块」中的文案均针对默认值编写。如果你的变量值不同，请按相同的长度、调性与结构改写每一处标题、段落、标签与配图。布局、色彩、字体与动效保持原样。
将所有文案、图片路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），按区块键值索引，以便后续替换内容而无需修改组件。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/offline-flight-boarding-pass-trip-wallet?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
