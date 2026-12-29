> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 奢华瑞士世界时机械表盘组件

请严格按照下方规范构建此独立 UI 组件页面。将其中的 [VARIABLES] 替换为你自己的内容；其余架构、视觉与动效细节保持完全一致。

## 简介
面向 [BRAND] 的纯净摄影棚舞台（Pure Studio Stage）独立 UI 组件，居中呈现于均一纯色深邃曜石古铜画布（#0A0908）之上，不带任何常驻顶栏、导航栏、营销宣传文案、侧边栏或页脚。组件呈现一枚博物馆级瑞士 GMT 世界时机械腕表复杂功能微件，包含：（1）多层精密 SVG 腕表表壳，配拉丝香槟金坑纹表圈（#D4AF6A / #F3DCA6 / #8C6A2E）、阶梯式内影刻度圈、径向矶镂雕纹曜石黑表盘（#12100E）、克制的 [BRAND] 与 [CALIBER_LABEL] 盘面铭文、立体香槟金切面条钉夜光时标，以及 [POWER_RESERVE] 微弧铭文（严格不含任何日历视窗或公历年份）；（2）基于 requestAnimationFrame 的丝滑 60fps 机械扫秒针（带泪滴配重尾针），搭配在切换时区时按物理弹簧平滑插值旋转的拉丝太妃时针与分针；（3）可交互 24 城世界时旋转外圈，环绕外圈刻度排布全球 24 座参考城市并重点高亮 6 座可点击核心枢纽（Zurich、Tokyo、New York、London、Singapore、Sydney），既可直接在表圈城市环上点击，也可通过表壳下方精巧的倒角曜石金城市胶囊一键切换；（4）随所选时区精准旋转的内层 24 小时天文昼夜地平盘，清晰划分日照香槟金昼半球（#D4AF6A / #2C2314）与月影午夜蓝夜半球（#141926 / #94A3B8）；（5）表壳正下方的凹陷等宽数字读数胶囊，实时呈现当前城市、UTC 偏移、HH:MM:SS 实时时间与昼夜相位徽标；（6）可选且严格由用户手势触发的 Web Audio 机械擒纵微滴答与表圈棘轮轻响，并将声音静音、Controls 控制浮层与可一键复制的 shadcn/Tailwind + React TypeScript 代码抽屉统一折叠收纳于右下角带有 data-vf-stage-chrome 属性的悬浮胶囊条中。

- 目标受众：打造高端金融科技产品、私人礼宾门户、跨国高管看板与精细触感设计系统的设计工程师、奢华数字工作室与创意前端开发者。
- 核心目标：在均一深邃曜石古铜摄影棚舞台上，以真实可复用的微件尺寸聚焦展示一枚博物馆级瑞士 GMT 世界时机械表盘组件，邀请访客点击全球城市观看指针与昼夜盘丝滑归位、聆听克制的机械擒纵声效并一键复制干净 TSX 代码。
- 视觉调性：克制静谧的高级制表精密美学——拉丝香槟金、深邃曜石古铜、丝绒般机械物理阻尼，以及优雅衬线与等宽数字的精妙平衡。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：react (MIT), react-dom (MIT), lucide-react (ISC), tailwindcss (MIT), @tailwindcss/vite (MIT), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。零后端、零服务端代码、零外部 API 请求。
- 配置要点：
  - 在 vite.config.ts 中配置 base: './'、plugins: [react(), tailwindcss()] 以及 build: { sourcemap: false, minify: 'esbuild' }。
  - 在 src/main.tsx 中本地自托管引入 @fontsource/cormorant-garamond (500, 600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500, 600)，严禁任何外部 CDN 链接。
  - 按清晰模块化结构组织源码：src/content.ts、src/types/horology.ts、src/lib/worldCities.ts、src/lib/horologyAudio.ts、src/lib/codeExport.ts、src/hooks/useReducedMotion.ts、src/components/HorologyClockWidget.tsx、src/components/WatchDialSvg.tsx、src/components/DigitalReadoutPill.tsx、src/components/StageCornerChrome.tsx、src/components/ControlsPopover.tsx、src/components/CodeDrawer.tsx、src/App.tsx、src/main.tsx 与 src/index.css。
  - 将右下角外层悬浮舞台控件容器（包含声音静音/擒纵滴答开关、Controls 按钮与浮层、Code 代码抽屉触发器与滑出抽屉）严格固定于 fixed bottom-4 right-4（距边 16px），并务必在该外层固定包装元素上添加精确的 HTML 属性 data-vf-stage-chrome，确保卡片缩略图与悬停预览视频自动隐藏角落控件，同时实时演示页保持 100% 可交互。
  - 在 src/lib/worldCities.ts 中按每 15 度间隔建立全部 24 座世界时参考城市模型（UTC-11 至 UTC+12），并明确高亮 6 座核心可交互城市，在 SVG 表圈城市环与表壳下方 6 城胶囊条上均可直接点击切换：Zurich（UTC+1，默认激活）、Tokyo（UTC+9）、New York（UTC-5）、London（UTC+0）、Singapore（UTC+8）与 Sydney（UTC+10）。基于 Date.now() 通过纯模运算平滑计算实时 UTC + 偏移后的时分秒（严禁在界面任何位置显示公历日期或年份）。
  - 在 src/components/WatchDialSvg.tsx 中使用多层精密内联 SVG 渲染腕表复杂功能：72 齿拉丝香槟金坑纹外圈并配交替镜面金属线性渐变、细腻内圈金边倒角、将当前城市平滑旋至 12 点位金色基准三角的 24 城旋转刻度环、清晰划分日照暖金（06:00–18:00）与月影午夜蓝（18:00–06:00）弧段并点缀精致日月图标的内层 24 小时昼夜地平盘、径向曜石矶镂机雕纹路、12 枚立体切面金色条钉时标、12 点位克制 [BRAND] 衬线字标与 6 点位 [CALIBER_LABEL] + [POWER_RESERVE] 微铭文、带柔和投射阴影的双切面拉丝太妃时针与分针，以及带镂空泪滴配重尾部的纤细香槟金扫秒针。
  - 在 HorologyClockWidget.tsx 中通过单一 60fps requestAnimationFrame 主循环驱动扫秒针与时区弹簧切换：默认启用丝滑 60fps 高频机械扫秒（可在 Controls 中切换「60fps Smooth」「8Hz High-Beat」「1Hz Quartz」）。点击不同城市（如 Zurich -> Tokyo -> New York）时，采用临界阻尼弹簧插值（约 520ms 落定）沿最短角路径同步平滑旋转时针、24 城世界圈与 24 小时昼夜盘，赋予整枚复杂功能真实制表惯性质感；在 prefers-reduced-motion 下优雅切换为即时落位。
  - 在 src/lib/horologyAudio.ts 中以纯 Web Audio API 构建音效（零外部音频文件，严格在用户直接指针或键盘手势内创建 AudioContext）：合成（1）切换城市时细腻轻脆的金属表冠/表圈棘轮落位轻响，以及（2）可选的极轻柔高频瑞士杠杆擒纵滴答（4.2kHz 与 6.8kHz 柔和带通微脉冲，极低增益约 0.025），仅在用户通过角落静音按钮开启声音或未静音状态下交互城市时启动，静音或隐藏标签页时立即停止。
  - 保持 src/components/HorologyClockWidget.tsx、WatchDialSvg.tsx、DigitalReadoutPill.tsx、worldCities.ts 与 horologyAudio.ts 与 StageCornerChrome 完全解耦，使 Code 抽屉可导出干净、独立、零 CDN 的 shadcn/Tailwind + React TypeScript 组件代码（HorologyWorldClock.tsx）并支持一键复制 TSX。

## 变量
- [BRAND] — 精致镌刻于表盘上方的虚构瑞士高级制表工坊名（默认值：「天穹制表工坊」）。简短虚构奢华制表坊名称，严禁使用真实名表商标。
- [CALIBER_LABEL] — 6 点位上方的紧凑机芯编号铭文（默认值：「CAL. 24 GMT」）。不含年份的简短大写制表机芯标识。
- [HOME_CITY] — 首屏默认选中的世界时基准城市（默认值：「Zurich」）。从六大核心枢纽中选择：Zurich、Tokyo、New York、London、Singapore 或 Sydney。
- [POWER_RESERVE] — 表盘下半部展示的微缩动力储存评级铭文（默认值：「72H CHRONOMETRE」）。不含日期与真实商标的简短制表评级文案。
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/luxury-world-horology-clock-dial 的小号「Template by VibeFather」署名链接（默认：yes；删除此行可移除）

下方「页面与区块」中的示例文案均基于默认值撰写。若你替换了变量值，请同步改写所有标题、段落与标签文案，保持同等篇幅、语气与结构；布局、配色、字体与动效严格遵循设计规范。
将全部文案、城市数据与链接集中在单一内容文件（例如 `src/content.ts`）中按区块组织，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/luxury-world-horology-clock-dial?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
