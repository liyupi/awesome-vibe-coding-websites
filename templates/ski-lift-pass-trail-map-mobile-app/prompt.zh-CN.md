> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 高山雪场缆车通行证与雪道图移动应用

请严格按照以下规范构建本网站。将 `[VARIABLES]` 替换为你自己的内容，其余设计、布局与交互保持一致。

## 简介
构建 `[BRAND]`，一款面向 `[RESORT_NAME]`（峰顶海拔 `[SUMMIT_ELEVATION]`）的移动优先高山滑雪场 NFC 缆车通票卡包、缆车实时排队看板与交互式矢量雪道图应用。在视口宽度 `<=640px` 时以全屏无边框原生移动外壳运行；在桌面端（`>640px`）则呈现锐利的建筑感交互手机展台，并配对同步高山战术遥测控制栏。核心模块包括支持按绿/蓝/红/黑难度筛选且带开放与风控停运标识的交互式 SVG 高山雪道图、缆车排队时长仪表、新雪粉雪深度遥测、支持滑行打卡的当日累计垂直落差追踪器，以及基于 `localStorage` 本地持久化的数字 NFC 缆车通票卡。

- 目标受众：高山滑雪者、单板玩家、雪山向导，以及打造强日照高可读性雪场伴侣应用的数字产品团队。
- 核心目标：让滑雪者按难度筛选矢量雪道、实时掌握吊箱与缆车排队分钟数、记录每趟滑行以累计垂直落差、查看峰顶新雪粉雪厚度，并模拟刷卡过闸或充值 NFC 通票。
- 语气与调性：凌厉精准、战术化仪表感、强雪面反光下极易识读，兼具精密高山仪器般的干练秩序而无暗黑堆砌感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 初始化配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`，确保静态子路径部署时全部资源相对路径正确解析。
  - 在 `src/main.tsx` 中引入 `@fontsource/space-grotesk`（500、600、700）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500、600、700），严禁外部字体链接。
  - 将全部雪场变量、8 条含 SVG 路径坐标的矢量雪道、6 条缆车/吊箱排队数据、粉雪遥测指标、初始已记录滑行趟数及 NFC 通票增值项集中维护在 `src/content.ts`。
  - 将已记录滑行趟数、累计垂直落差、收藏缆车、NFC 闸机刷卡记录与通票余额充值持久化保存在以 `[BRAND]` 派生的 `localStorage` 键名下。
  - 通过 Hash 路由同步 4 大视图（`#/map`、`#/lifts`、`#/stats`、`#/pass`），无 Hash 直接访问时默认渲染 `#/map`。

## 变量
- [BRAND] — 滑雪通票应用品牌（默认：「阿尔卑峰通票」）。显示在顶栏、桌面展台面板与 NFC 电子卡面上的虚构高山通票品牌。
- [RESORT_NAME] — 虚构滑雪度假区名称（默认：「隼脊高山雪场」）。显示在雪道图与缆车状态栏的虚构雪场名。
- [SUMMIT_ELEVATION] — 峰顶最高海拔（默认：「3,180 m」）。展示在顶栏与矢量山脊高程刻度上的最高海拔。
- [PASS_HOLDER] — 持卡滑雪者姓名（默认：「陆泽川」）。印制在数字 NFC 缆车通票卡上的虚构持卡人姓名。
- [BASE_VILLAGE] — 山脚小镇站点标牌（默认：「北谷雪镇 1,640 m」）。标注在矢量山体雪道图底部与缆车列表中的虚构山脚基地。
- [CREDIT] — 在页脚保留小号「Template by VibeFather」链接并指向 https://vibefather.ai/t/ski-lift-pass-trail-map-mobile-app（默认：保留；删除本行即可移除）

以下「页面与区块」中的示例文案按默认值编写。若你修改了变量值，请同步重写所有标题、段落、标签与图示文案，保持相近篇幅、语气与结构；布局、配色、字体与动效则保持不变。
请将全部文案、素材路径与链接集中维护在单一内容文件中（例如 `src/content.ts`），按区块键名组织，方便日后直接替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/ski-lift-pass-trail-map-mobile-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
