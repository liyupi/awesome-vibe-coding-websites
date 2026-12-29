> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 猫咖休息室预约门票小程序

请严格按照以下规范构建本网站。将其中的 [VARIABLES] 替换为你自己的值，其余布局、样式与交互保持不变。

## 简介
打造 [BRAND]——坐落于 [NEIGHBORHOOD]、由 [CAT_STEWARD] 主理的移动优先精品猫咖休息室分时预约、驻店猫咪图鉴、手工抹茶与猫咪零食套餐购物车及扫码核销通行证小程序，提供透明 [LOUNGE_RATE] 阳光猫房入场票与招牌 [SIGNATURE_BUNDLE] 搭配。在 <=640px 移动端视口下以 100% 满屏原生小程序呈现、无任何多余外框；在桌面端（>640px）则以极简建筑感移动视口展示框搭配同步猫咖总览侧栏呈现。所有收藏猫咪、分时猫房预约、阳光区座位偏好、抹茶与猫零食购物车数量以及花边二维码入场票均持久化至 localStorage，零外部网络请求。

- 目标受众：探访精品猫咖的爱猫人士、升级移动端预约核销体验的独立猫咖与茶饮主理人，以及注重轻快俏皮质感的餐饮文旅 UX 设计师。
- 核心目标：让访客通过实时精力值与粘人度徽章认识每只驻店猫咪，预约安静的分时阳光猫房席位，随手搭配手工抹茶饮品与猫咪安全零食，并在几秒内生成扫码入场通行证。
- 语气风格：暖纸手作触感、马卡龙柔和粉彩、俏皮温柔的精品待客之道，兼具阳光绘本般的治愈氛围与清晰利落的移动端可读性。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build: { sourcemap: false }`，确保相对静态资源路径正确解析且不生成 source maps。
  - 在 `src/main.tsx` 中引入 `@fontsource/fraunces`（500、600、700）、`@fontsource/plus-jakarta-sans`（400、500、600、700）与 `@fontsource/jetbrains-mono`（500、600、700），并在 `tailwind.config.ts` 中分别映射为 display、sans 与 mono。
  - 在 `src/content.ts` 中集中维护全部品牌变量（[BRAND]、[NEIGHBORHOOD]、[CAT_STEWARD]、[LOUNGE_RATE]、[SIGNATURE_BUNDLE]）、6 只带心情标签与精力/粘人度分值（1–5）、撸猫贴士及最爱零食的虚构驻店猫咪、4 处带 SVG 坐标的交互式阳光猫房座位区、6 个相对分时预约档期，以及 6 款手工抹茶饮品与猫咪安全零食。
  - 将收藏的猫咪、所选猫房座位区、访客人数、入场时长、分时档期、静音区与洁净袜偏好、抹茶与猫零食套餐购物车数量、当前扫码核销通行证及猫爪集章进度按 [BRAND] 为键持久化至 localStorage。
  - 通过哈希路由（`#/cats`、`#/lounge`、`#/treats`、`#/pass`）同步 4 个核心视图，无哈希打开时默认平滑进入 `#/cats`。

## 变量
- [BRAND] — 精品猫咖品牌名（默认：「咕噜茶室」）。展示于顶栏、票根与核销通行证上的虚构精品猫咖与抹茶休息室品牌。
- [NEIGHBORHOOD] — 猫咖街区与楼层标识（默认：「枫巷 · 2F 阳光猫房」）。显示在顶部导航与电子门票上的简短虚构街区位置。
- [CAT_STEWARD] — 驻店猫咪管家姓名（默认：「林栖羽 · 驻店猫管家」）。展示于驻店猫咪图鉴与阳光房欢迎语中的虚构主理照护师。
- [LOUNGE_RATE] — 每小时猫房门票单价（默认：「¥88/小时」）。显示于分时档期卡与票据明细中的透明单人每小时入场票价标签。
- [SIGNATURE_BUNDLE] — 招牌抹茶与猫零食套餐（默认：「手打鲜抹茶 + 冻干三文鱼三重奏」）。高亮展示于零食购物车顶部的双享人猫招牌套餐。
- [CREDIT] — 在页脚保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/cat-cafe-lounge-ticket-mini-app（默认：保留；删除此行可移除）

以下「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、语气和结构改写每一处标题、段落、标签与图示；布局、配色、字体与动效严格保持不变。
请将全部文案、素材路径与链接集中存放在单个内容文件（如 `src/content.ts`）并按区块键名组织，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/cat-cafe-lounge-ticket-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
