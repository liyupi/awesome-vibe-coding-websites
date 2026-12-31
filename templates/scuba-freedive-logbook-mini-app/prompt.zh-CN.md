> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 水肺与自由潜日志应用

请严格按照下方规范构建本网站。只需将 `[VARIABLES]` 替换为你自己的内容，其余设计、布局与交互规范保持不变。

## 简介
`[BRAND]` 是一款精密仪表感、深海电影质感的响应式水肺与自由潜日志、深度曲线遥测工作台及珊瑚礁海洋生物记录移动 Web 应用。它以全视口铺满方式运行于手机、平板与桌面端，严禁包裹任何假手机边框或设备外壳；核心体验将交互式多轴 SVG 潜水剖面遥测滑块（深度、水温与气瓶余压）、SAC/RMV 耗气与配重工程计算器、交互式等深线珊瑚礁潜点地图、插画风矢量海洋生物目击徽章、潜伴认证印章以及基于 `localStorage` 持久化的本地 JSON/CSV 日志导出融为一体。

- 目标受众：休闲水肺潜水员、闭气自由潜爱好者、潜导、海洋自然观察者，以及需要高触感暗色遥测类移动 Web 应用的产品开发者。
- 核心目标：提供开箱即用、预填充真实虚构数据的潜水日志工作台，支持用户拖动查看实时深度-水温-气压联动曲线、记录新的水肺或自由潜潜次、计算安全耗气量与配重方案、在等深线礁区海图上探索潜点、收集海洋生物目击徽章、加盖潜伴核验印章，并离线导出结构化日志。
- 视觉与文案语气：精密航海仪表质感与静谧深海氛围交融——利落的等宽遥测数字、克制细腻的海洋田野笔记、温润触感反馈、杜绝夸张营销话术，且全站不出现任何公历年份或具体日历日期。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`，确保静态资源在任意子路径均可正常加载且 `dist/` 不含 source map。
  - 在 `src/main.tsx` 中本地引入 `@fontsource/space-grotesk`（字重 500、600、700）、`@fontsource/plus-jakarta-sans`（字重 400、500、600、700）和 `@fontsource/jetbrains-mono`（字重 400、500、600），并绑定到 Tailwind 的 `font-display`、`font-sans` 与 `font-mono` 工具类。
  - 将全部初始潜次日志（含完整时间序列遥测数组）、礁区潜点数据、矢量生物图鉴元数据、潜伴名录、默认潜水员档案、装备预设与界面文案集中维护在单一清晰的 `src/content.ts` 模块中，方便替换变量后全局同步更新。
  - 将新增潜次、潜伴核验印章、收藏潜点、已目击生物状态、单位制切换（公制 `m/°C/bar` 与英制 `ft/°F/psi`）及音效静音状态统一持久化至 `localStorage`（键名 `[BRAND_SLUG]-logbook-v1`），内置安全 JSON 解析与一键重置初始演示数据功能。
  - 实现可选的轻量级 Web Audio API 合成模块（`src/lib/hydroAudio.ts`），仅在首次用户交互后初始化，按需播放柔和的水下微触点击、刻度拨动与盖章低频闷响，由顶部导航栏可见的音效开关实时控制静音与开启。
  - 使用 Hash 路由（`#/`、`#/sites`、`#/calculators`、`#/species`、`#/profile`）并兜底回落至日志首页，确保静态托管下刷新或深链永不出现 404。
  - 全局尊重 `prefers-reduced-motion: reduce`，自动收敛或暂停所有 CSS 过渡、SVG 水面焦散光影漂移、滑块动画及潜伴印章弹性旋转动效。

## 变量
- `[BRAND]` — 应用品牌名（默认：「深蓝潜记」）。展示在顶栏、航海徽标与导出文件中的虚构海洋风潜水日志名称。
- `[BRAND_SLUG]` — 小写标识符 slug（默认：`shenlan-log`）。用于 `localStorage` 存储键名及导出的 JSON/CSV 文件名。
- `[DIVER_NAME]` — 潜水员显示姓名（默认：「林汐」）。展示在潜水员凭证卡与日志头部区域的虚构潜水员姓名。
- `[HOME_SEA]` — 常驻潜海区域（默认：「南珊瑚环礁」）。展示在等深线潜点海图与个人档案中的海域名称。
- `[CERT_LEVEL]` — 潜水专长头衔（默认：「深潜与高氧专长」）。通用潜水专长标签（严禁使用任何真实潜水认证机构商标）。
- `[CREDIT]` — 在页脚保留一行克制的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/scuba-freedive-logbook-mini-app（默认开启；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值编写。如果你的变量取值不同，请按相同长度、语气与结构改写全部标题、段落、标签与细节；布局、配色、字体与动效保持原规范不变。
将全部文案、素材路径与链接集中保存在单一内容文件（例如 `src/content.ts`）中并按区块索引，确保后续替换内容时无需改动组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/scuba-freedive-logbook-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
