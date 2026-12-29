> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 模块化播客录音桌与声学工作室定制

请严格按照以下规范构建该网站。将所有 [VARIABLES] 替换为你自己的内容，其余设计、布局、交互与技术细节保持不变。

## 简介
面向 [BRAND]（虚构的模块化创作者播客桌、悬臂麦克风架、橡木声学格栅墙板与演播室灯光套件制造商）打造的暗黑工业战术风 Three.js 3D 定制工坊与声学硬件官网。访客首屏即可自由环绕检视 3D 播客录音间，实时切换单/双广播悬臂麦、烟熏橡木声学墙板、主灯开尔文色温与桌后 RGB 轮廓背光，试听纯浏览器 Web Audio API 合成的「裸墙回声 vs 声学处理干声」A/B 混响对比，并生成分项模块化整机套件清单。

- 目标受众：规划紧凑型居家或商用录音间的播客主播、视频创作者、直播主理人、音频工程师与独立内容工作室。
- 核心目标：让创作者在下单整套模块化录音桌前，先在 3D 空间内直观推演桌面人体工学、灯光色温与吸音布局，并亲耳听见房间混响衰减对比。
- 语气风格：精确、战术感、演播室级工业工程气质——以实测 RT60/NRC 声学参数、机械公差与直截了当的实用主义为核心。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保静态产物在任意子路径稳定运行。
  - 在 `src/main.tsx` 中本地引入 `@fontsource/space-grotesk`（500、600、700）、`@fontsource/inter`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500、600）。
  - 基于 Three.js 实现演播室三维场景（启用 `PCFSoftShadowMap`、`ACESFilmicToneMapping` 的 `WebGLRenderer`、`OrbitControls`，以及烟熏胡桃/橡木纹、穿孔炭黑吸音毛毡与哑光喷塑钢材的程序化 CanvasTexture），并做好 ResizeObserver 与卸载时的 WebGL 资源释放。
  - 使用 Web Audio API 构建零外部音频文件的「裸房混响 vs 声学处理」A/B 对比引擎：通过程序化立体声脉冲响应驱动 `ConvolverNode`，搭配实时 Canvas 频谱衰减仪；音频仅在用户明确点击后启动，并配备一目了然的静音/停止按钮。
  - 将全部文案、硬件模块报价、房间预设、频段吸音指标与 FAQ 集中存放在 `src/content.ts`。

## 变量
- [BRAND] — 播客桌与声学硬件品牌名称（默认：「回声工造」）。用于顶栏、3D 定制器、套件结算弹窗与页脚的虚构创作者演播室硬件品牌。
- [TAGLINE] — 简短工业演播室定位标语（默认：「模块化播客录音桌与声学房间」）。展示在首屏眉标与可打印设备规格表。
- [WORKSHOP_CITY] — 制造工坊所在城市（默认：「底特律 & 波特兰」）。显示于顶栏状态标签、制造工艺参数与页脚。
- [PRIMARY_CTA] — 主套件结算 / 汇总按钮文案（默认：「检视套件与结算」）。用于顶部导航栏与定制器底栏主操作按钮。
- [SUPPORT_EMAIL] — 演播室工程支持邮箱（默认：「studio@echocraftdesk.example」）。展示于套件结算弹窗与页脚联系区。
- [CREDIT] — 在页脚保留小号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/3d-modular-podcast-desk-mic-studio（默认：开启；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值撰写。若你替换了变量值，请按相同篇幅、语气与信息结构重写所有标题、段落、标签与配图描述；布局、色彩、字体与动效保持不变。
请将全部文案、图片路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），按区块键名组织，便于后续替换内容而无需改动组件。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-modular-podcast-desk-mic-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
