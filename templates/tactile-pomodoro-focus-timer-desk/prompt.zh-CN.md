> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 触感番茄钟专注计时器桌面版

严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一款触感细腻、精密雕琢的浏览器桌面仪器，名为 [BRAND]（[SERIAL_CODE]），融合可拖拽旋钮倒计时表盘（默认 [DEFAULT_FOCUS_MIN] 分钟专注周期）、纯 Web Audio API 机械触感音效与程序化环境音调音台，以及内置的深度工作任务队列与本地持久化每日 [DAILY_GOAL_MIN] 分钟专注圆环。

- 受众：钟爱实体工业设计人体工学、渴望宁静免登录专注工具的开发者、写作者、设计师与学生。
- 目标：让开启每一段深度工作冲刺都具备实体仪式感——旋动哑光铝合金表盘、聆听清脆机械棘轮声、调配柔和布朗噪音并勾销任务。
- 气质：沉静、克制、富有触感、经典德系工业明晰美学——每枚开关都具备清晰的物理操作隐喻，零数字冗余。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build.sourcemap: false，确保 dist/index.html 始终输出相对路径 ./assets/...
  - 在 src/main.tsx 中引入 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600）与 @fontsource/jetbrains-mono（400、500、600、700）
  - 将纯 Web Audio API 合成引擎（机械棘轮刻度声、按键咔哒声、结束和弦马林巴提示音，以及布朗噪音、细雨声与暖室低鸣的程序化滤波噪音发生器）隔离在 src/audioEngine.ts 中——仅在首次用户交互后初始化，零外部 .mp3/.wav 音频资源
  - 将起始任务、计时预设与界面标签存放在 src/content.ts 中，以 [BRAND]、[SERIAL_CODE]、[DEFAULT_FOCUS_MIN]、[DAILY_GOAL_MIN] 与 [STARTER_TASK] 为键，并在 src/storage.ts 中实现 localStorage 持久化

## 变量
- [BRAND] — 仪器品牌名称（默认值：「默刻仪」）。原创硬件风格专注计时品牌
- [SERIAL_CODE] — 机身铭刻编号（默认值：「MODEL CM-25 · 精密桌面仪」）。面板微刻铭文
- [DEFAULT_FOCUS_MIN] — 默认专注冲刺分钟数（默认值：「25」）。默认时长数值（5-60）
- [DAILY_GOAL_MIN] — 每日专注目标分钟数（默认值：「120」）。每日进度圆环目标值
- [STARTER_TASK] — 首个预置活跃任务（默认值：「重构遥测解析器并补全单元测试」）。首次加载时的当前专注任务
- [CREDIT] — 在页脚保留一小行「Template by VibeFather」链接，指向 https://vibefather.ai/t/tactile-pomodoro-focus-timer-desk（默认：保留；删除此行即可移除）

下方「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请按相同的篇幅、语气与结构重写每一条标题、段落、标签和图像描述；布局、色彩、字体与动效保持不变。
请将所有文案、图片路径与链接集中保存在同一个内容文件（例如 `src/content.ts`）中并按区块索引，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/tactile-pomodoro-focus-timer-desk?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
