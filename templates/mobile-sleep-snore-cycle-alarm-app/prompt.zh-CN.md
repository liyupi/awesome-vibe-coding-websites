> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 智能睡眠周期与鼾声闹钟应用

请严格按照下方规范构建本网站。用你的自定义内容替换所有 [VARIABLES]，其余布局、配色、字体、动效与交互细节保持不变。

## 简介
面向 [BRAND] 的移动端优先智能睡眠周期闹钟、日出唤醒窗口、多通道 Web Audio 环境声景混音台与睡眠分期鼾声监测应用。在移动端视口（<=640px）中，界面 100% 满屏贴边呈现静谧的原生移动应用，无外置边框且零横向溢出；在桌面端视口（>640px）中，则以通透暗调玻璃建筑级移动端视口框搭配右侧交互式场景控制台呈现。

- 目标受众：浅眠人群、睡眠健康关注者，以及需要柔和昼夜节律圆弧闹钟、零依赖 Web Audio 助眠混音台与清晰睡眠分期/鼾声声学分析的消费级健康产品团队。
- 核心目标：让用户在 24 小时圆形睡眠圆弧滑块上拖拽设定就寝与起床时间并匹配 90 分钟完整睡眠周期、通过 Web Audio 实时混合合成雨声/布朗噪音/壁炉/风铃声景、查看交互式睡眠分期图与鼾声事件标注，并预览渐亮日出唤醒闹钟，全部状态持久化至 `localStorage`。
- 品牌语气：静谧、深邃、通透、安抚且仪表般精准——如同昏暗卧室床头柔光泛起的玻璃睡眠时计。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保所有静态资源通过相对路径加载且不生成 source map。
  - 在 `src/main.tsx` 中引入 `@fontsource/plus-jakarta-sans`（500、600、700）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500、600）。
  - 将全部品牌文案、周期预设、环境混音通道元数据、三组相对夜间睡眠分期与鼾声分贝数据集及睡前仪式清单按区块集中维护在 `src/content.ts` 中。
  - 编写纯 Web Audio API 合成音频引擎（`src/audioEngine.ts`），实时合成「细雨绵绵」（滤波白/粉噪配慢速 LFO）、「深沉布朗噪音」（低通布朗噪声缓冲）、「壁炉炭火」（温暖低频底噪与细腻轻裂脉冲）、「山谷风铃」（柔和五声正弦泛音）以及渐强日出马林巴预览闹钟——零外部音频文件，严格在用户首次交互后初始化，并配有可见的主静音/开启切换。
  - 在基于 [BRAND] 派生的命名空间下，将就寝/起床分钟数、唤醒窗口时长、所选闹铃旋律、鼾声监测开关、各声道音量、定时淡出时长、所选夜间记录与睡前清单勾选状态持久化至 `localStorage`，并在桌面端提供重置演示状态按钮。
  - 全局遵循 `prefers-reduced-motion`，妥善降级呼吸引导环、Canvas 极光波形与日出地平线光晕动效。

## 变量
- [BRAND] — 睡眠应用品牌名称（默认值：「暮息 DuskRest」）。虚构的智能睡眠周期与环境音闹钟品牌名。
- [DEFAULT_BEDTIME] — 默认目标入睡时间（默认值：「23:15」）。显示在圆形弧度滑块上的 24 小时制默认就寝时刻。
- [DEFAULT_WAKE] — 默认目标起床时间（默认值：「06:45」）。显示在圆形弧度滑块上的 24 小时制默认唤醒时刻。
- [WAKE_WINDOW] — 智能日出唤醒窗口（默认值：「30 分钟柔光唤醒窗」）。展示在圆盘下方的默认轻唤醒区间标签。
- [SIGNATURE_MIX] — 主打助眠声景预设（默认值：「午夜松雨与壁炉」）。在声景混音台中高亮展示的默认混音组合。
- [CREDIT] — 在页脚保留一行小号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/mobile-sleep-snore-cycle-alarm-app（默认值：yes；删除本行即可移除）

下方「页面与区块」中的示例文案按默认值撰写。若你替换了自定义变量值，请同步改写所有标题、段落、标签与文案，保持同等篇幅、语气与结构；布局、色彩、字体与动效保持如下规范不变。
请将全部文案、图标路径与链接集中维护在单一内容文件中（例如 `src/content.ts`），按区块键值索引，方便后续无需改动组件代码即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/mobile-sleep-snore-cycle-alarm-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
