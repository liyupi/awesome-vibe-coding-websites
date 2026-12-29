> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 智能自助洗烘洗衣房小程序

严格按照以下规范构建本网站。将 [VARIABLES] 替换为你自己的内容，其余设计、布局与交互保持不变。

## 简介
面向 [BRAND]（[STATION_NAME]）打造的移动端优先智能自助洗烘洗衣机预约与运转监测小程序。在移动端（`<=640px`）以原生全屏贴边形态运行，在桌面端（`1440x900`）则置于简洁中性的建筑感磨砂玻璃移动展示框中，并配备实时场景控制栏。核心功能包括 8 台设备的实时动态 SVG 旋转滚筒机位图（空闲 / 运转中带实时剩余分钟 / 已完成）、水温与洗涤剂程序配置器、带阶段追踪的实时 SVG 倒计时进度环、洗毕提醒开关，以及持久化至 `localStorage` 的预付洗烘钱包。

- 目标受众：智能自助洗衣房运营商、公寓与校园洗烘站、家电 IoT 团队，以及交付本地生活实用小程序的独立开发者。
- 产品目标：打造清爽宁静、皂白与晴空水蓝磨砂日光质感的洗衣小程序，让查看实时滚筒动态、配置洗烘程序、启动倒计时环与切换洗毕提醒都顺滑直觉，且零外部素材依赖。
- 语气与气质：清新、通透、宁静工作区般的清晰度搭配轻快触感动效——洁净磨砂玻璃、日光水色与一目了然的实时设备反馈。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC), @fontsource/outfit (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 初始化配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build.sourcemap: false`。
  - 在 `src/main.tsx` 中本地引入 `@fontsource/outfit`（500、600、700）、`@fontsource/plus-jakarta-sans`（400、500、600、700）与 `@fontsource/jetbrains-mono`（500、600、700）。
  - 在 `src/content.ts` 中集中管理品牌变量（[BRAND]、[BRAND_SLUG]、[STATION_NAME]、[MEMBER_NAME]、[WALLET_CREDIT]）、8 个智能机位（5 台洗衣机 `W-01`..`W-05` 与 3 台烘干机 `D-01`..`D-03`，混合逼真的空闲/运转/完成状态）、洗烘程序、水温与洗涤剂选项、预置在 `W-03` 的进行中洗涤周期，以及无日期的近期洗烘账单。
  - 创建 `src/components/DrumArt.tsx`，纯代码绘制原创动态 SVG 视觉：泡沫漩涡品牌滚筒徽标、交互式前开滚筒洗衣机与烘干机视窗（内置平滑旋转提升筋、随所选水温变色的半透明晃动皂泡水波与上升气泡——冷洗冰蓝、温洗天蓝、高温除菌琥珀，或暖色旋转烘干气流）、细腻玻璃舱门反光，以及高精度 SVG 倒计时进度环。
  - 创建 `src/utils/audio.ts`，基于 Web Audio API 在用户首次交互后合成轻柔泡沫水滴点击音、利落程序启动轻响与清澈晶莹的洗毕提醒铃声，并配始终可见的静音/开启开关。
  - 将机位运行状态、当前洗涤倒计时与阶段、洗毕提醒开关、烘干机预留倒计时、预付钱包余额及洗烘收据持久化至 `localStorage` 的 `[BRAND_SLUG]_laundry_v1` 键下，并提供一键重置演示操作。

## 变量
- [BRAND] — 自助洗衣房名称（默认：「旋净洗烘站」）。展示在顶栏与数字收据上的虚构智能自助洗衣房品牌名。
- [BRAND_SLUG] — 存储与应用标识（默认：`spinclean-hub`）。用于 `localStorage` 键名的小写标识符。
- [STATION_NAME] — 门店或机房站点（默认：「运河街 04 号洗烘舱」）。虚构社区门店或楼宇洗烘站点名称。
- [MEMBER_NAME] — 会员姓名（默认：「林予安」）。展示在预付洗烘钱包卡上的虚构会员姓名。
- [WALLET_CREDIT] — 初始钱包余额（默认：`¥188.00`）。首屏加载及重置演示时恢复的初始预付余额。
- [CREDIT] — 在页脚保留一处小号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/self-service-laundry-dryer-mini-app（默认：yes；删除本行即可移除）

以下「页面与区块」中的示例文案均基于默认值撰写。若你修改了变量值，请同步改写所有标题、段落、标签与配图描述，保持相同的篇幅、语气与结构；布局、配色、字体与动效规范保持不变。
请将全部文案、素材路径与链接集中在同一份内容文件（例如 `src/content.ts`）中按区块组织，方便后续在不改动组件代码的情况下直接替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/self-service-laundry-dryer-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
