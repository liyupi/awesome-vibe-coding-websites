> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 定制电动帆船游艇建造器

请严格按照以下规范构建该网站。将所有 [VARIABLES] 替换为你自己的内容；其余布局、视觉与交互保持原样。

## 简介
为位于 [SHIPYARD_CITY] 的北欧洁净航海定制船厂 [BRAND] 打造博物馆级 Three.js 3D 太阳能电动沿海帆船配置网站，呈现旗舰型号 [YACHT_MODEL]。页面首屏即刻展开全幅晴朗沿海海景，以自定义 GLSL Gerstner 海浪着色器驱动实时波面，访客可自由环绕浏览程序化建模游艇、定制船体漆面、甲板木纹、帆布材质、光伏硬顶遮阳棚与电池容量，一键切换动态 3D 船舱剖视模式以检视北欧木作沙龙与舱底锂电池组，下潜检视水下水电再生吊舱推进器，运行实时太阳能与水动力回收航程计算器，并离线导出可打印的建造规格表。

- 目标受众：沿海航海爱好者、定制游艇委托船东、可持续海洋精品酒店运营商及配置零排放船艇的洁净动力玩家。
- 核心目标：提供兼具触感与工程透明度的实时 3D 船舶定制体验与电驱续航推演，引导潜在船东完成船艇配置并导出完整的船厂建造规格单。
- 视觉与文案语气：斯堪的纳维亚海事工程美学——宁静、精准、沐光、适航可靠，以真实船舶数据立信，摒弃浮夸奢华套话。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/outfit (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保静态资源在任意相对路径下正确解析。
  - 在 Tailwind CSS 3.4 中配置自定义色板令牌：sea-mist (`#EFF4F7`)、optical-frost (`#FFFFFF`)、fjord-navy (`#0C2233`)、maritime-teal (`#0E7C86`)、solar-amber (`#E08E26`)、driftwood (`#D7E2E8`)、slate-harbor (`#425A6B`)，以及字体族（display: Outfit，sans: Inter，mono: JetBrains Mono）。
  - 在 `src/main.tsx` 中引入自托管字体 `@fontsource/outfit`（400、500、600、700）、`@fontsource/inter`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500、600）。
  - 使用 `{ antialias: true, alpha: false, powerPreference: 'default', preserveDrawingBuffer: true }` 初始化 Three.js WebGLRenderer（严禁传入 `failIfMajorPerformanceCaveat: true`），启用 `ACESFilmicToneMapping` 与 `PCFSoftShadowMap`，通过 `PMREMGenerator` + `RoomEnvironment` 生成程序化海岸日光环境反射（零外部 HDRI 下载），并将 `devicePixelRatio` 上限设为 `Math.min(window.devicePixelRatio, 2)`。
  - 编写自定义程序化 GLSL 海洋 `ShaderMaterial`，实现多向 Gerstner 海浪位移、菲涅尔天空反射着色、日光镜面高光、半透波峰水色及船尾轻柔白色尾迹泡沫，并使船体浮力纵摇与横摇同海浪相位自然同步。
  - 将全部船艇文案、定制选项、计价公式、电池/光伏/水动回收工程常数、船舶蓝图数据与常见问题集中维护在 `src/content.ts`，并在 `src/index.css` 中添加整洁的 `@media print` 打印样式以支持离线打印建造规格表。

## 变量
- [BRAND] — 定制船厂名称（默认：「斯卡恩海工船厂」）。虚构的电动帆船游艇建造厂名。
- [YACHT_MODEL] — 旗舰电动帆船型号（默认：「斯卡恩 E-42 沿海级」）。虚构的 42 英尺太阳能电动帆船代号。
- [SHIPYARD_CITY] — 船厂沿海城市（默认：「奥胡斯，丹麦」）。用于船厂产地铭牌与页脚地址的港口城市。
- [STUDIO_EMAIL] — 船厂委托邮箱（默认：`commissions@skagenmarine.example`）。用于试航预约抽屉与建造规格表的虚构联系邮箱。
- [PRIMARY_CTA] — 核心规格导出按钮文案（默认：「导出建造规格表」）。用于顶部导航栏与实时配置汇总栏的主按钮。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/bespoke-electric-sailboat-yacht-builder（默认：保留；删除此行即可移除）

以下「页面与区块」中的示例文案均基于默认值撰写。若你修改了变量值，请同步重写每一处标题、段落、标签与素材说明，保持相近篇幅、语气与信息结构；版式、色彩、排版与动效保持规范不变。
请将全部文案、路径与链接按区块键名集中存放在单个内容文件（如 `src/content.ts`）中，便于后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/bespoke-electric-sailboat-yacht-builder?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
