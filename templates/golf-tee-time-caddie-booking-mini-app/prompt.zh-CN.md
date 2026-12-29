> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 高尔夫开球与球童预约小程序

严格按照以下规范构建本网站。请将 [VARIABLES] 替换为你自己的内容值，其余所有设计、布局与交互细节保持不变。

## 简介
面向位于 [REGION] 的 [BRAND] 打造的移动优先高尔夫球会开球时段预约、球童与球车调度、矢量球洞码数微缩图以及 18 洞四人电子记分卡小程序。在移动端视口（<=640px）下以全屏贴边原生球会小程序形态呈现，零横向溢出；在桌面端（>640px）下以克制典雅的无品牌建筑感移动视口展示框架，并在右侧搭配快捷场景演示控制台。

- 目标受众：高尔夫球会会员、度假球场访客、四人组约球组织者与球场运营方，希望获得清爽的杂志感移动端预约体验与实用的下场码数/记分工具。
- 核心目标：支持球手查看实时风速与果岭速度遥测、预订开球时间并加选球童与电动球车、在交互式 SVG 球洞地形图上测距落点与旗杆深度，并在本地 localStorage 中完整保存四人 18 洞电子记分卡。
- 视觉气质：经典杂志编排、沉静克制、纸面触感分明且利落精准——仿佛将精印亚麻纸球场码数本化作灵动的移动端下场仪。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API 请求。
- 配置要点：
  - 在 vite.config.ts 中设置 `base: './'` 与 `build.sourcemap: false`，确保全部打包资源走相对静态路径且不生成 Source Map。
  - 在 src/main.tsx 中引入 @fontsource/cormorant-garamond (500, 600, 700)、@fontsource/plus-jakarta-sans (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500, 600)。
  - 将全部球会元数据、球场线路、开球时段、18 洞标准杆/码数/差点数据、球洞 SVG 几何路径、默认四人记分数据、球童名录与半场茶亭餐点统一存放在 src/content.ts 中。
  - 将已预订开球时段、球童与球车配置、半场补给预点单以及全部 18 洞四人杆数/推杆记录持久化至以 [BRAND] 标识为命名空间的 localStorage，并在桌面端场景面板提供一键重置。
  - 配备细腻的细线 CSS 过渡与 prefers-reduced-motion 媒体查询，在减弱动态模式下优雅关闭指南针摆动与过渡动画。

## 变量
- [BRAND] — 高尔夫球会名称（默认：「青松球道高尔夫会所」）。虚构私人或度假高尔夫球会名称。
- [REGION] — 球场区域与标准杆（默认：「云岭山谷 · 72 杆」）。显示在会所顶栏的球场地貌与标准杆说明。
- [COURSE_MAIN] — 招牌 18 洞球场名（默认：「北松锦标赛球场」）。主力 18 洞球道名称。
- [COURSE_SHORT] — 次选 9 洞球场名（默认：「高地草甸九洞」）。短场或暮色九洞球道名称。
- [GREEN_SPEED] — 当日果岭速度读数（默认：「Stimp 11.4」）。果岭速仪遥测指标。
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」并链接至 https://vibefather.ai/t/golf-tee-time-caddie-booking-mini-app（默认：开启；删除本行即可移除）

以下「页面与区块」中的示例文案均基于默认值编写。当你替换变量值时，请按相同字数、语气与信息结构改写全部标题、说明、标签与视觉文案；布局、配色、字体与动效保持不变。
请将全部文案、资源路径与链接统一存放在单个内容文件（如 `src/content.ts`）中并按区块分键，方便后续不改组件即可快速换皮。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/golf-tee-time-caddie-booking-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
