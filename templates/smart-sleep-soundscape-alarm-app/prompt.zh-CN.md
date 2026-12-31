> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 智能助眠声景与晨光闹钟应用

请严格按照下方规范构建本应用。将文中的 `[VARIABLES]` 替换为你自己的内容，其余设计、交互与工程架构保持一致。

## 简介
构建 [BRAND]，一款采用暗黑磨砂玻璃质感的响应式移动 Web 应用，集成了程序化多轨助眠声景混音、24 小时环形睡眠周期闹钟调度、渐进式日出晨光唤醒屏幕、梦境日志本以及 7 晚睡眠阶段洞察。浏览器视口本身即完整应用，原生适配手机、平板与桌面三端断点——绝不套用假手机边框或设备外壳。所有环境声景与唤醒铃声均通过 Web Audio API 在本地 100% 实时合成，零外部音频文件依赖；所有自定义混音预设、闹钟计划、梦境记录与晨间打卡均持久化存储于 localStorage。

- 目标受众：浅眠人群、远程办公者、高频差旅人士以及注重睡眠仪式感的健康生活用户，需要一款在现代手机与桌面浏览器中离线即用、安静无打扰的夜间声景与温和唤醒伴侣。
- 核心目标：呈现一座打开即鲜活且预填饱满真实数据的夜间声学避风港——访客首次点击即可混音真实程序化环境声，拖动高精度环形就寝/起床弧盘，预览全屏渐进日出晨光，记录梦境并查看交互式 7 晚睡眠结构图。
- 气质基调：宁静、富有触感、深邃夜色、从容不迫且柔和微光——如同暗室床头一台精密打磨、泛着微暖光晕的声学仪器。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT)、react-dom (MIT)、lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/instrument-serif (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API 请求。
- 工程配置：
  - 在 vite.config.ts 中配置 base: './' 与 build.sourcemap: false，确保静态产物可在任意子目录路径下直接托管且不生成 source map。
  - 在 src/main.tsx 中本地引入 @fontsource/plus-jakarta-sans (400, 500, 600, 700)、@fontsource/instrument-serif (400, italic) 与 @fontsource/jetbrains-mono (400, 500, 600)；严禁外链任何字体 CDN。
  - 将全部品牌变量、声景通道配置、精选预设、5 条虚构梦境日志初始数据及 7 晚睡眠阶段数据集集中维护于单一文件 src/content.ts，替换变量即可同步更新全站内容。
  - 在 src/audio/soundEngine.ts 中使用原生 Web Audio API 节点实现完整的零 CDN 6 通道程序化声音合成器、睡眠淡出定时调度器、铃声试听器及可选轻触机械反馈音效。
  - 在专用的 src/storage/sleepStore.ts 模块中将用户保存的混音预设、各通道实时音量、闹钟周期、晨光设置、梦境条目与最新晨间打卡安全持久化至 localStorage，并内置结构校验兜底。
  - 采用基于 hash 的前端路由（#/, #/alarm, #/journal, #/insights）并与 window.location.hash 双向同步，确保静态托管环境下直达路由与浏览器前进后退流畅工作，无 hash 时默认进入声景混音主页。
  - 在 src/index.css 中定义磨砂玻璃实用类、滑块轨道样式、柔和环境光晕关键帧以及 @media (prefers-reduced-motion: reduce) 降级覆盖规则。

## 变量
- [BRAND] — 应用名称（默认值：「眠潮声景」）。展示在顶部导航、左侧栏与浏览器标题中的虚构助眠或专注工作室名称
- [TAGLINE] — 夜间副标题（默认值：「面向深度安眠与温和苏醒的声学避风港」）。展示在主声景舞台上的宁静短句
- [USER_NAME] — 用户昵称（默认值：「林汐」）。用于晚间问候语与个人睡眠概览的称呼
- [DEFAULT_MIX] — 默认激活预设（默认值：「午夜木屋」）。首次访问时预选加载的声景组合名称
- [WAKE_WINDOW] — 晨光渐变时长标签（默认值：「20 分钟金色破晓」）。描述渐进日出唤醒过渡的简短文案
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/smart-sleep-soundscape-alarm-app（默认保留；删除本行即可移除）

以下「页面与区块」中的示例文案均基于默认值撰写。若你修改了变量值，请按相同字数体量、语气与结构重写对应标题、段落、标签与数据；布局、配色、字体与动效保持原样。
请将全部文案、资源路径与链接集中维护在单一内容文件（如 `src/content.ts`）中并按区块索引，便于后续无需改动组件即可快速替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/smart-sleep-soundscape-alarm-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
