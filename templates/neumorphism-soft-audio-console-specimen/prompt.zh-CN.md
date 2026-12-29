> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 新拟态柔光音频控制台标本

严格按照以下规范构建该网站。将 `[VARIABLES]` 替换为你自己的内容，其余设计、布局与交互保持不变。

## 简介
为位于 [STUDIO_LOCATION] 的虚构触感智能家居与声学控制台品牌 [BRAND] 打造的博物馆级 Neumorphism（新拟态 / Soft UI）设计风格标本网站。全站模塑于经过精密校准的冷瓷哑光底面（`#E8ECF2`），通过精准的对向明暗双投影挤出造型（左上角 `#FFFFFF` 镜面高光与右下角 `#C5CDD9` 柔瓷投影）呈现物理浮雕感，包含配有两个凹槽旋钮（声学音量与室内气候）的交互式主控制台、带微凹祖母绿（`#10B981`）与暖琥珀（`#D97706`）LED 指示点的柔凹胶囊开关、实时 Canvas 声学波形示波器、基于 Web Audio API 的多通道房间氛围混音器（程序化环境音景 + 场景预设 + 顶栏显眼静音开关）、实时重算全局 CSS 自定义变量与可复制 `box-shadow` 令牌的 360° 光源角度阴影检视器，以及定制内联 SVG 模块化声学硬件立面图。

- 目标受众：寻求兼具无障碍可读性与博物馆级质感的新拟态设计系统及触感音频界面的产品设计师、工业 UI 工程师、智能家居硬件团队与创意前端开发者。
- 目标：展示如何通过精准的方向高光、雕刻凹槽、微型 LED 状态灯与高对比度深石板排版，在不牺牲可用性与 WCAG 对比度的前提下实现真实的物理柔瓷质感。
- 语气：沉静、富有触感、精密铣削且从容——具体的分贝读数、摄氏温标刻度、光源仰角与克制的工业工程语言，杜绝营销空话与公历年份。

## 技术栈
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS v4
- Libraries: @tailwindcss/vite (MIT), lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- Setup:
  - 配置 `vite.config.ts`：`base: './'`、`build: { sourcemap: false }`，并同时启用 `@tailwindcss/vite` 与 `@vitejs/plugin-react`。
  - 在 `src/main.tsx` 中直接引入 `@fontsource/plus-jakarta-sans`（500, 600, 700）、`@fontsource/dm-sans`（400, 500, 600）与 `@fontsource/jetbrains-mono`（400, 500, 600），确保所有字体自托管打包进 `dist/`，零 CDN 请求。
  - 在 `src/index.css` 的 `:root` 上定义动态 CSS 自定义变量（`--neu-bg: #E8ECF2`、`--neu-x`、`--neu-y`、`--neu-blur`、`--neu-spread`、`--neu-light: #FFFFFF`、`--neu-shadow: #C5CDD9`），驱动可复用样式类（`.neu-raised`、`.neu-raised-sm`、`.neu-concave`、`.neu-pressed`、`.neu-groove`、`.neu-led-emerald`、`.neu-led-amber`），使旋转光源角度阴影检视器时全站浮雕几何实时联动更新。
  - 在 `src/lib/soundscape.ts` 中基于 Web Audio API 合成柔和的物理瓷键/旋钮刻度轻响，以及 4 通道连续环境音景混音器（瓷雨滤波粉红噪声、雪松微风 LFO 低通气流、模拟磁带暖声泛音、壁炉余烬轻柔暖噼啪声）与 3 段主均衡器，严格仅在用户首次手势后初始化，并由顶栏显眼的音频开关统一控制。
  - 将控制台元数据、氛围预设、推子默认值、模块化声学硬件规格与设计令牌集中存放在 `src/content.ts` 中，并将当前场景预设、混音推子、房间开关与光源角度参数持久化至 `localStorage`。

## 变量
- [BRAND] — 触感智能家居与声学工作室名称（默认值：「谧瓷声学居所」）。虚构的声学控制台与静谧生活硬件品牌名称。
- [TAGLINE] — 首屏主标题下方的说明句（默认值：「哑光模塑瓷面控件、微凹声学旋钮与随光影调谐的静谧室内音景。」）。一句沉静具体的文字，阐释触感控制台的设计哲学。
- [STUDIO_LOCATION] — 虚构听音工作室所在城市与街区（默认值：「哥本哈根声学实验室 · 04 号厅」）。显示在眉标与页脚中的虚构建筑工作室地址。
- [PRIMARY_CTA] — 顶栏与首屏主行动按钮文案（默认值：「开启氛围混音器」）。平滑滚动至交互式 Web Audio 房间氛围混音器。
- [CONTACT_EMAIL] — 虚构工作室联络邮箱（默认值：「console@aera-tactile.example」）。使用虚构的 `.example` 邮箱地址。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/neumorphism-soft-audio-console-specimen（默认：保留；删除本行即可移除）

以下「页面与区块」中的示例文案按默认值编写。如果你的变量值不同，请按相同字数、语气与结构重写每一处标题、段落、标签与画面说明；布局、配色、字体与动效保持不变。
请将所有文案、资源路径与链接集中在单个内容文件（如 `src/content.ts`）中并按区块组织，方便后续替换内容而无需改动组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/neumorphism-soft-audio-console-specimen?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
