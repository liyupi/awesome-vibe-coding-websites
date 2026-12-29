> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 自助照相馆与四格拍立得预约小程序

请严格按照以下规范构建本网站。将其中的 [VARIABLES] 替换为你自己的值，其余布局、样式与交互保持不变。

## 简介
打造 [BRAND]——位于 [STUDIO_LOFT] 的移动优先无人自助黑白与彩色人像照相馆预约小程序，15 分钟基础拍摄 [SESSION_PRICE] 起，实时显示 [BOOTH_COUNT] 与招牌 [FILM_SIGNATURE] 影棚布光。在 <=640px 移动端视口下以 100% 满屏贴边原生小程序呈现、无任何多余外框；在桌面端（>640px）则以极简编辑部黑白建筑感移动视口展示框搭配同步预约总览侧栏呈现。核心流程涵盖带实时闪光快门测试的交互式 SVG 影棚背景色与黑白/彩色胶片预览器、覆盖相对到店时段的 15/30 分钟无人拍亭预约选择器、支持边框配色/贴纸印章与自定义落款的实时四格照片条定制器，以及冲印加购结账并生成无人门禁解锁二维码通行证——全部状态持久化至 localStorage，零后端请求且全程零日历日期。

- 目标受众：预约无人自助人像拍亭的好友、情侣与独立创作者、上线移动预约小程序的精品四格照相馆，以及偏好编辑部黑白与趣味交互风格的 UI 开发者。
- 核心目标：让客人在不到一分钟内预览背景纸颜色与黑白/彩色影调、选定 15 或 30 分钟无人拍亭档期、定制专属四格照片边框，并完成冲印加购下单。
- 语气风格：编辑部暗房印样清透秩序融合轻松俏皮的实体色卡触感——高对比黑白墨色与画廊纸底色，以明快影棚点缀色激活趣味氛围。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/playfair-display (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build: { sourcemap: false }`，确保相对静态资源路径正确解析且不生成 source maps。
  - 在 `src/main.tsx` 中引入 `@fontsource/playfair-display`（600、700）、`@fontsource/plus-jakarta-sans`（400、500、600、700）与 `@fontsource/jetbrains-mono`（500、600、700），并在 `tailwind.config.ts` 中分别映射为 serif、sans 与 mono。
  - 在 `src/content.ts` 中集中维护全部品牌变量（[BRAND]、[STUDIO_LOFT]、[SESSION_PRICE]、[BOOTH_COUNT]、[FILM_SIGNATURE]）、6 款影棚无缝背景纸预设、3 间无人自助拍亭、2 档拍摄时长（15 分钟与 30 分钟）、6 个相对到店预约时段、6 款四格照片条边框配色、3 种版式布局、5 套趣味矢量贴纸印章与 4 项冲印/电子底片加购项。
  - 将所选背景纸色值、胶片模式（银盐黑白对比彩色波普）、人物构图预设（单人对比双人）、快门测试计数、拍摄时长档位、选定拍亭与相对到店时段、四格相纸边框颜色/版式/印章/自定义落款、冲印加购清单及已确认无人门禁解锁通行证按 [BRAND] 为键持久化至 localStorage。
  - 通过哈希路由（`#/studio`、`#/slots`、`#/strip`、`#/pass`）同步 4 个核心视图，无哈希打开时默认平滑进入 `#/studio`。

## 变量
- [BRAND] — 自助照相馆品牌名（默认：「快门盒子」）。展示于顶栏、四格照片条与门禁解锁通行证上的虚构无人自助人像影棚名称。
- [STUDIO_LOFT] — 影棚门店空间标识（默认：「墨舍画廊街 · 2B 室」）。显示在吸顶顶栏与拍亭入场通行证上的简短虚构门店位置标签。
- [SESSION_PRICE] — 15 分钟自助拍摄基准价（默认：「¥138」）。用于时段选择器与冲印结账总计的 15 分钟无人影棚起步价。
- [BOOTH_COUNT] — 拍亭实时可用状态徽章（默认：「3 间拍亭空闲」）。显示在吸顶顶栏与桌面影棚侧栏上的紧凑就绪胶囊。
- [FILM_SIGNATURE] — 招牌黑白胶片影调标（默认：「银盐 400 黑白」）。展示于背景预览器上的标志性影棚布光与黑白影调标签。
- [CREDIT] — 在页脚保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/self-photo-booth-studio-mini-app（默认：保留；删除此行可移除）

以下「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、语气和结构改写每一处标题、段落、标签与图示；布局、配色、字体与动效严格保持不变。
请将全部文案、素材路径与链接集中存放在单个内容文件（如 `src/content.ts`）并按区块键名组织，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/self-photo-booth-studio-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
