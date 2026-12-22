> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 箱式呼吸与平静节奏 PWA

请严格按照以下规范构建此网站。将其中的 [VARIABLES] 替换为你自己的内容；其余部分保持不变。

## 简介
一款宁静无边框、日间尤加利绿调的移动端 PWA 呼吸节奏引导器（[BRAND]，默认节奏「[DEFAULT_PROTOCOL]」，目标提示「[SESSION_GOAL]」，音效说明「[CHIME_LABEL]」）。通过丝滑 60fps 舒展的有机呼吸环引导 4 套循证呼吸法与自定义节拍，内置可选的 Web Audio 合成藏式颂钵泛音提示、练习后平静度打卡，以及基于 `localStorage` 的 14 天练习热力图。

- 受众：高压忙碌的创业者、需要短暂重启神经系统的开发者、运动员、调节考前压力的学生，以及移动端身心健康 PWA 构建者。
- 目标：打开即直达宁静、零阻力的呼吸光环，让任何人轻点一次即可完成 3 分钟生理节律复位，没有任何杂音或虚假手机边框。
- 调性：静谧北欧水疗极简主义——晨雾亚麻底色、尤加利鼠尾草宁静感、从容不迫的有机呼吸物理动效，以及纯粹的视觉沉静。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要求：
  - 务必在 `vite.config.ts` 中设置 `base: './'` 和 `build.sourcemap: false`，确保 `dist/index.html` 加载相对路径 `./assets/...` 脚本和样式表（绝不使用绝对路径 `/assets/...`）。
  - 在 `src/main.tsx` 中引入 `@fontsource/fraunces`（400、500、600）、`@fontsource/plus-jakarta-sans`（400、500、600、700）和 `@fontsource/jetbrains-mono`（400、500、600）。
  - 严格构建为零边框响应式移动 PWA：在 390x844 移动端呈现全屏贴边的静谧移动壳体，配备 48px+ 宽裕触控热区与底部固定 3 标签栏（`呼吸`、`节拍法`、`日志`）；在 1440x900 桌面端自然延展为居中静谧的日间疗愈空间，严禁套用虚假手机样机边框。
  - 通过 Web Audio API 原生合成温润的藏式颂钵泛音提示声（基频叠加微失谐 2.76x 泛音正弦分音，并配 2.2s 柔和指数衰减），在开启声音后于吸气/屏息/呼气切换节点轻柔触发——零外部音频链接。

## 变量
- [BRAND] — 呼吸练习 PWA 名称（默认：「静息 StillLung」）。虚构的宁静日间移动健康应用
- [BRAND_SLUG] — 小写域名标识（默认：「stilllung」）。用于 localStorage 键名前缀
- [DEFAULT_PROTOCOL] — 默认激活的呼吸节拍（默认：「箱式 4-4-4-4 · 专注平衡」）。初始激活方案标签
- [SESSION_GOAL] — 每日练习目标胶囊（默认：「每日 3–5 分钟复位」）。显示在宁静顶栏中
- [CHIME_LABEL] — 音效提示开关说明（默认：「合成颂钵泛音提示」）。音效开关提示文案
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/box-breathing-calm-pacer-pwa 的小号「Template by VibeFather」链接（默认：保留；删除此行即可移除）

「页面与区块」中的文案均按默认值编写。如果你的变量值不同，请相应重写每处标题、段落、标签和图像说明——保持相同篇幅、调性与结构。布局、配色、字体与动效保持原样。
请将所有文案、图像路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，以便后续替换内容时无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/box-breathing-calm-pacer-pwa?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
