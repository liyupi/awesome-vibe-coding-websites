> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 移动端语音波形录制浮层

请严格按照下方规范构建本页面。将方括号内的 [VARIABLES] 替换为你自己的内容，其余设计、交互与技术细节保持原样。

## 简介
一个零外围干扰的纯黑曜石极简舞台（`#07090E`），在视口中央仅展示单个原子级移动端语音便签波形录制与左滑取消条组件，服务于 [BRAND]（频道标签「[CHANNEL_LABEL]」、波形主色 `[ACCENT_HEX]`、单条时长上限 `[MAX_DURATION]s`）。视口中央悬浮一枚精致的暗色磨砂玻璃语音录制胶囊，页面加载即直接进入实时录制状态：内置由逼真离线合成人声包络驱动的 60fps 48 柱响应式频率波形（无需请求浏览器麦克风权限）、实时等宽计时器与峰值分贝表、交互式左滑取消红色垃圾桶形变轨道、上滑锁定免手持开关以及可暂停/播放与指针拖拽定位的波形回听预览；右下角严格固定一颗带有 `data-vf-stage-chrome` 标记的折叠「参数与代码」角标胶囊，内含可直接复制的 React / Tailwind / shadcn TSX 源码。

- 目标受众：致力于构建具备流畅手势物理反馈与响应式音频可视化的移动端语音录制浮层的设计工程师、音频界面专家与 React 开发者。
- 核心目标：在纤尘不染的纯黑画廊舞台中央交付一枚展馆级暗色玻璃移动端语音波形录制组件——桌面端体量大气、390px 移动端布局舒展，具备逼真的离线合成语音波形动效、跟手的左滑取消垃圾桶形变、免手持锁定回听拖动以及干净可复制的 TSX 源码。
- 视觉与氛围基调：建筑级暗色玻璃极简主义结合声学仪器精度——烟熏黑曜石半透明质感、发丝级镜面高光边缘、冰川青与光谱靛双色频谱柱、信号绯红取消提示以及行云流水般的手势响应。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置要点：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false, target: 'es2020' }`，确保静态资源在任意子路径下稳定解析且不输出任何 source map。
  - 在 `src/main.tsx` 中引入 `@fontsource/plus-jakarta-sans`（字重 500、600、700）与 `@fontsource/jetbrains-mono`（字重 400、500、600），并在 `tailwind.config.ts` 中映射 `fontFamily.sans` 与 `fontFamily.mono`。
  - 在 `src/content.ts` 中集中维护全部变量默认值（[BRAND]、[CHANNEL_LABEL]、[ACCENT_HEX]、[MAX_DURATION]）、声学配色预设（冰川青 `#38BDF8` -> `#818CF8`；信号珊瑚 `#FB7185` -> `#F59E0B`；薄荷玻璃 `#34D399` -> `#38BDF8`）、语音语调能量档位（沉静 / 对话 / 饱满）以及自包含可复制的 React / Tailwind / shadcn `VoiceWaveformRecorder.tsx` 源码。
  - 在 `src/lib/voiceEnvelope.ts` 中实现逼真的离线合成人声包络发生器，融合叠加音节起落脉冲、自然换气停顿、覆盖 48 个频段的中低频共振峰权重以及单柱弹簧阻尼平滑算法，使 60fps 波形在首帧即呈现自然真实的人声节奏（加载时预置 `12.4` 秒真实采集波形历史），全程零浏览器 `getUserMedia` 调用。
  - 在 `src/components/WaveformVisualizer.tsx` 中构建响应式高 DPI SVG/Canvas 渲染器，在内凹暗色玻璃声学腔体（高 `112px`）内绘制 48 根胶囊圆角对称频谱柱，配极细水平过零基准线；进入暂停/回放预览状态后，无缝呈现水平播放进度对比分割与支持指针拖拽定位的发光播放头。
  - 在 `src/components/VoiceRecorderSheet.tsx` 中实现完整指针与触控手势物理机制：（1）左滑取消手柄连续水平拖拽（向左拖动至 `>= 72%` 时平滑转为发光绯红垃圾桶形变并触发磁吸段落，提前松手则以弹性回弹复位）；（2）上滑/点击免手持「锁定」开关，顺滑过渡至锁定录制与暂停/播放拖拽预览状态，提供 `1x`/`1.5x`/`2x` 倍速切换、丢弃垃圾桶与发送确认。
  - 在 `src/lib/recorderAudio.ts` 中编写零依赖 Web Audio API 触觉提示音合成器（页面初始加载时严格静音且不初始化，仅在用户于「控制」面板手动开启并在真实交互手势内实例化），合成清脆的锁定微嗒声、删除轻扫气流声与发送确认轻弹音。
  - 全面遵循 `prefers-reduced-motion: reduce`：渲染清晰静止的 48 柱校准语音包络快照，同时保持利落的即时拖拽定位与状态切换。

## 变量
- [BRAND] — 虚构语音通讯应用品牌名（默认值：「声屿」）。低调展示于暗色玻璃录制浮层顶栏的短小虚构产品名。
- [CHANNEL_LABEL] — 当前语音便签会话或收件频道标签（默认值：「设计同步」）。展示于实时录制指示灯旁的简洁频道上下文。
- [ACCENT_HEX] — 波形频谱柱主光色 HEX（默认值：`#38BDF8`）。驱动活跃波形频谱柱与发送按钮的主饱和色值。
- [MAX_DURATION] — 单条语音最长录制秒数（默认值：`60`）。录制进度条与拖拽预览时间轴的秒数上限（如 `60`）。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/mobile-voice-waveform-recorder-sheet（默认：保留；删除此行即可移除）

下方「页面与区块」中的示例文案均按默认值编写。如果你替换了变量值，请同步重写所有标题、段落、标签与画面文案，保持相近篇幅、语气与结构；布局、配色、字体与动效规范保持不变。
请将全部文案、资源路径与链接统一存放在单个内容文件（如 `src/content.ts`）并按区块键名组织，方便后续无需改动组件代码即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/mobile-voice-waveform-recorder-sheet?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
