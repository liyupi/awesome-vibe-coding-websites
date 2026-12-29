> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 录音棚与母带房声学规划器

请严格按照以下规范构建该网站。将 [VARIABLES] 替换为你的自有内容，其余设计、结构与交互细节全部保持一致。

## 简介
为 [BRAND] 打造交互式 Three.js 3D 音乐制作与母带控制室声学处理模拟器及声学套件官网商店。访客可调节房间长宽高尺寸，并在 3D 控制室内点击或开关 [BASS_TRAP_SERIES] 墙角低频陷阱、侧墙早期反射宽频吸音板、[CLOUD_SERIES] 顶置悬浮云吸音板、[DIFFUSER_SERIES] 实木格栅二次余数扩散板与近场监听音箱等边摆位，同时实时观看模拟 RT60 混响衰减曲线、房间轴向驻波频响曲线、可选 Web Audio API 脉冲听感试听以及分项声学套件清单同步更新。

- 目标受众：音乐制作人、混音与母带工程师、播客录音室搭建者，以及需要高转化交互式声学选配器的声学硬件品牌。
- 核心目标：帮助音频创作者直观诊断房间驻波与混响失衡，在实时 3D 录音棚内配齐经过物理测算的完整声学处理套件，随后一键锁定并预约定制套装方案。
- 语气风格：工业级、精准校准、富有硬件触感且具深度声学专业度——如同精品母带机架与建筑声学实验室的结合体。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出纯静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 初始化配置：
  - 在 Vite 中配置 `base: './'` 与 `build.sourcemap: false`，确保静态产物在任意路径下干净部署且不含 source map。
  - 在 `src/main.tsx` 中引入 `@fontsource/space-grotesk`（500、600、700）、`@fontsource/inter`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500、600），并在 `tailwind.config.js` 中分别映射至 `font-display`、`font-sans` 与 `font-mono`。
  - 将全部品牌文案、各倍频程吸声系数、声学板 SKU、套装定价、木饰面预设、房间预设与常见问题集中维护在 `src/content.ts`；将 Sabine RT60 混响与轴向房间模态计算引擎独立封装在 `src/lib/acoustics.ts`。
  - 将剖面式 Three.js 3D 录音控制室、可点击声学分区、第一反射射线路径、程序化胡桃木/织物 CanvasTextures 与近场监听音箱拆分至 `src/scene/` 下的模块化文件，卸载时完整清理 WebGL 资源，并在 WebGL 不可用时自动切换为可交互等距 SVG 房型降级视图。
  - 在 `src/lib/audioDemo.ts` 中纯粹使用 Web Audio API 噪声脉冲与滤波 Schroeder 混响算法实现可选的“未处理 vs. 已处理”拍手脉冲试听器（严禁外部音频文件，仅在用户主动点击后触发，配清晰的静音/停止状态指示）。
  - 对全部 Hz、dB、RT60 秒数、尺寸与价格读数应用 `tabular-nums`；在 `html`/`body` 上强制 `overflow-x: clip`，并确保在 1440x900 桌面端与 390x844 移动端实现 0px 横向溢出。

## 变量
- [BRAND] — 声学工作室实验室品牌名（默认：「声域声学实验室」）。虚构的声学处理与录音棚工程品牌。
- [BASS_TRAP_SERIES] — 墙角低频陷阱系列名（默认：「潜锚 SubAnchor 180」）。虚构的通顶墙角低频陷阱柱系列。
- [DIFFUSER_SERIES] — 实木格栅 QRD 扩散板系列名（默认：「木律 TimberQRD 7-Well」）。虚构的 CNC 阶梯式实木二次余数扩散阵列名称。
- [CLOUD_SERIES] — 顶置悬浮云吸音板系列名（默认：「云幕 HaloAbsorb C3」）。虚构的吊装矿棉顶置声学云板名称。
- [CONTACT_EMAIL] — 声学顾问咨询邮箱（默认：「acoustics@sonikroom.example」）。展示在结账弹窗与页脚的虚构联系邮箱。
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」并链接至 https://vibefather.ai/t/3d-acoustic-recording-studio-planner（默认保留；删除本行即可移除）

以下「页面与区块」中的示例文案均按默认值编写。若你的变量值不同，请按相同篇幅、语气与信息结构改写所有标题、段落、标签与配图说明；布局、配色、字体与动效保持原规范不变。
请将全部文案、图片路径与链接集中维护在单一内容文件（例如 `src/content.ts`）中并按区块索引，确保后续替换内容时无需改动组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-acoustic-recording-studio-planner?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
