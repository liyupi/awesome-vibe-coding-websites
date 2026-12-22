> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 摆波复节奏音频实验室

严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值，其余一切保持不变。

## 简介
一款令人沉醉的 60fps HTML5 Canvas 摆波物理与 Web Audio 生成式打击乐器（[BRAND]，默认「[DEFAULT_SCALE]」「[CYCLE_SPEC]」「[PHYSICS_BADGE]」）。访客可一键按下播放，直接拖动定位至标志性的 `25%` / `33%` / `50%` 双螺旋相位对齐图案，切换 5 种音乐音阶与 3 种原声合成音色（木质马林巴、拇指卡林巴、玻璃钢片琴），单独开关任意摆锤，并将喜爱的声景配置保存至 `localStorage`。

- 受众：音乐人、创意程序员、物理教育者、生成艺术爱好者，以及寻找令人难忘的冥想系浏览器乐器的访客。
- 目标：交付即时的视听魔力——初次按下播放的瞬间，伴随真实单摆数学规律，层层倾泻的谐波浪潮与晶莹复节奏即刻流淌而出。
- 语调：精密钟表天文台般的静谧——深邃黑曜石暗室、温润抛光黄铜摆锤、荧光相位尾迹，以及零冗余装饰的界面。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 输出静态文件。无后端、无服务端代码、无外部 API。
- 配置：
  - 在 `vite.config.ts` 中务必配置 `base: './'` 与 `build.sourcemap: false`，确保 `dist/index.html` 加载相对路径 `./assets/...` 脚本与样式表（绝不使用绝对路径 `/assets/...`）。
  - 在 `src/main.tsx` 中导入 `@fontsource/fraunces`（500、600）、`@fontsource/inter`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500、600）。
  - 精确计算简谐摆角 `theta_i(t) = A * cos(2 * Math.PI * (baseOsc + i) * (t / cycleSec))`，使每次过零点确定性地触发立体声声像分布的 Web Audio 发声单元（木质马林巴：基频 + 4 次谐波快速衰减槌击声；拇指卡林巴：温润正弦波 + 细腻的 2.9 倍金属弹片泛音；玻璃钢片琴：纯净晶莹泛音 + 算法立体声延迟混响），并经由 `DynamicsCompressorNode` 总线安全限制器防削波。
  - 在 60fps HTML5 Canvas 上同时支持侧视摆弧视图（Side-Elevation Arc View）与俯视相位螺旋视图（Top-Down Phase Spiral View），并配备交互式周期相位滑条（`0%–100%`）及快捷图样跳转芯片（`0% 同频齐奏`、`25% 四重波`、`33% 三股编织`、`50% 双螺旋`）。

## 变量
- [BRAND] — 摆波乐器名称（默认：「谐弧仪」）。虚构的精密钟表声学物理互动玩具名称
- [BRAND_SLUG] — 小写域名标识（默认：「xiehuyi」）。用于 `localStorage` 预设存储键前缀
- [DEFAULT_SCALE] — 初始音阶预设（默认：「大调五声音阶 · 15 枚黄铜摆锤」）。启动时加载的调音描述
- [CYCLE_SPEC] — 默认谐波周期说明（默认：「60 秒齐奏周期 · 木质马林巴」）。初始周期摘要
- [PHYSICS_BADGE] — 物理引擎规格徽章（默认：「精确线性谐波相位算法 · Web Audio」）。顶栏技术标签
- [CREDIT] — 在页脚保留一个轻量的「Template by VibeFather」链接，指向 https://vibefather.ai/t/pendulum-wave-polyrhythm-audio-lab（默认：yes；删除本行即可移除）

以下「页面与区块」中的文案基于默认值编写。如果你的变量值不同，请相应重写每一处标题、段落、标签与图片说明——保持相同篇幅、语调与结构。布局、配色、字体与动效保持原样。
请将所有文案、图片路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），按区块键值组织，便于日后无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/pendulum-wave-polyrhythm-audio-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
