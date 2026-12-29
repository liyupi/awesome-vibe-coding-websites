> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 赛博朋克霓虹 HUD 轨道遥测站

严格按照以下规范构建该网站。将 `[VARIABLES]` 替换为你自己的内容，其余设计、布局与交互保持不变。

## 简介
为监测 [ORBIT_SECTOR] 的虚构夜间赛博轨道 HUD 与安全作战系统 [BRAND] 打造的凌厉高对比设计风格标本网站。全站建立在深碳黑曜底色（`#07080D`）之上，以电光青（`#00F0FF`）、高能信号洋红（`#FF2A85`）与警示琥珀黄（`#FACC15`）构筑纪律严明的战术三色遥测体系，融合精准 45° 倒角切边边框、棱角锐利的 Chakra Petch 与 JetBrains Mono 排版、支持点击目标锁定的实时 HTML5 Canvas 轨道雷达与扇区扫描仪、支持模拟入侵修补与 `localStorage` 状态持久化的双栏安全权限终端与 12 节点神经防火墙矩阵，以及由顶栏显眼静音开关控制的清脆 Web Audio HUD 合成提示音。

- 目标受众：钻研锐利高对比 Cyberpunk HUD 工业工艺的安全运维团队、航天遥测工程师、未来感开发者工具团队与 UI 设计师。
- 目标：通过实时交互 Canvas 雷达扫描、精密 45° 倒角面板、可实际操作的终端与防火墙联动，以及清脆声学 HUD 反馈，呈现极具辨识度的夜间赛博遥测质感。
- 语气：锐利、战术化、夜间静谧且克制严谨——精确的轨道公里数、毫秒级数据包延迟、节点状态码与清晰的三色信号层级，严禁出现任何公历年份或老套科幻年份。

## 技术栈
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS v4
- Libraries: @tailwindcss/vite (MIT), lucide-react (ISC), @fontsource/chakra-petch (OFL-1.1), @fontsource/space-grotesk (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- Setup:
  - 配置 `vite.config.ts`：`base: './'`、`build: { sourcemap: false }`，并同时启用 `@tailwindcss/vite` 与 `@vitejs/plugin-react`。
  - 在 `src/main.tsx` 中直接引入 `@fontsource/chakra-petch`（500, 600, 700）、`@fontsource/space-grotesk`（400, 500, 600）与 `@fontsource/jetbrains-mono`（400, 500, 600, 700），确保所有字体本地打包至 `dist/`，零外部 CDN 请求。
  - 在 `src/index.css` 中定义精密 45° 倒角 `clip-path` 工具类（`.hud-chamfer`、`.hud-chamfer-sm`、`.hud-chamfer-btn`）、SVG 边角 L 型战术支架以及极微弱的扫描线遥测网格底纹（透明度 3%，`pointer-events: none`）。
  - 在 `src/lib/hudAudio.ts` 中基于 Web Audio API 合成干脆利落的赛博遥测提示音——高精度雷达锁定啾鸣、倒角按键微滴答、终端回车短脉冲、洋红告警双短鸣与防火墙修补确认音——严格仅在用户首次手势后初始化，并受顶栏显眼的 HUD 音频开关控制。
  - 将全部轨道卫星档案、扇区扫描参数、防火墙节点拓扑、本地终端命令处理器与 HUD 设计令牌集中存放在 `src/content.ts`，并将防火墙节点修补状态与锁定扇区偏好持久化至 `localStorage`。

## 变量
- [BRAND] — 虚构轨道安全与 HUD 系统名称（默认值：「玄网轨道防御系统」）。虚构的赛博轨道遥测与安全作战系统名称。
- [TAGLINE] — 首屏主标题下方的战术能力摘要（默认值：「夜间轨道雷达扫描、神经防火墙路由与亚毫秒级安全权限遥测，构筑零盲区空天防线。」）。凝练锐利的一句话，概括轨道 HUD 平台核心能力。
- [ORBIT_SECTOR] — 虚构轨道星座扇区编号（默认值：「近地轨道 04 带 · 同步阿尔法环」）。显示在眉标与页脚中的虚构空间扇区标识。
- [PRIMARY_CTA] — 顶栏与首屏倒角主行动按钮（默认值：「接入防火墙矩阵」）。平滑滚动至交互式安全权限终端与神经防火墙矩阵。
- [OPS_EMAIL] — 虚构安全作战中心联络邮箱（默认值：「ops@kuronet-orbital.example」）。使用虚构的 `.example` 域名。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/cyberpunk-neon-hud-telemetry-site（默认：保留；删除本行即可移除）

以下「页面与区块」中的示例文案按默认值编写。如果你的变量值不同，请按相同字数、语气与结构重写每一处标题、段落、标签与画面说明；布局、配色、字体与动效保持不变。
请将所有文案、资源路径与链接集中在单个内容文件（如 `src/content.ts`）中并按区块组织，方便后续替换内容而无需改动组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/cyberpunk-neon-hud-telemetry-site?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
