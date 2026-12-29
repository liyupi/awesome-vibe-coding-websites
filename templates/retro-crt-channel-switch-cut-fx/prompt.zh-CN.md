> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 复古 CRT 电视换台雪花噪点转场 60fps 动效工坊

请严格按照以下规范构建本网站。将其中的 [VARIABLES] 替换为你自己的值，其余布局、样式与交互保持不变。

## 简介
面向 [BRAND] 打造的纯舞台 60fps 确定性（`renderAt(t)`）模拟 CRT 电视换台雪花静态脉冲、荧光束水平坍缩与绿色 OSD（`[CHANNEL_LABEL]`，默认 `CH 03`）标题切镜转场工坊。真实的程序化 CRT 扫描线、曲面玻璃显像管暗角、RGB 荧光粉微偏色、白噪声雪花脉冲 Web Audio 拟音与瞬时回弹揭幕的可定制广播大字（`[HEADLINE]`）在 `t = 0.4s–0.9s` 即已呈现丰富饱满的完整构图，并配备即时「Cut Now」换台触发、实时参数编辑、60fps WebM 与 2x PNG 本地导出、Web / HyperFrames / Remotion 代码标签页及 1440px 桌面端与 390px 移动端清爽适配。

- 目标受众：制作真实模拟 CRT 换台切镜与复古电视叠加层特效的动效设计师、片头创作者、独立影像导演、广播包装设计师与创意工程师。
- 核心目标：渲染占据 85% 以上视口面积、零外部资源的 60fps 确定性 CRT 换台转场画布，确保曲面 CRT 机身画框、发光绿色 OSD「CH 03」、动态广播大字与扫描线光晕在 `t = 0.4s–0.9s` 即已清晰饱满呈现，同时完整实现荧光束水平坍缩、白噪声脉冲、Web Audio 拟音、60fps WebM 与 2x PNG 导出及 Web / HyperFrames / Remotion 代码导出，流畅适配 1440x900 桌面端与 390x844 移动端。
- 语气风格：深色工业广播硬件精度、利落单色显像管对比、电光祖母绿荧光 OSD 清晰度、触感模拟信号张力与克制工坊极简美学。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL)、@fontsource/inter (OFL)、@fontsource/jetbrains-mono (OFL)
- 构建命令：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build.sourcemap: false`，确保相对静态路径解析稳定且不输出 source maps。
  - 在 `src/main.tsx` 中本地引入 `@fontsource/space-grotesk`（字重 600、700）、`@fontsource/inter`（字重 400、500、600）与 `@fontsource/jetbrains-mono`（字重 400、500、700），并在绘制首帧画布前等待 `document.fonts.ready`。
  - 在 `src/content.ts` 中集中维护默认广播呼号（[BRAND]）、频道 OSD 标号（[CHANNEL_LABEL]）、广播主标题（[HEADLINE]）、技术副标（[SUBLINE]）、切镜前原频道标签（[SCENE_A_LABEL]）、默认荧光色预设键（[PHOSPHOR_PRESET]）、四种精选荧光显像管预设（Broadcast Mono、P31 Green、Amber Tube、Steel Ice）与画幅比例预设。
  - 在 `src/engine/crtNoise.ts` 中实现确定性种子伪随机数引擎、程序化扫描线/荫栅离屏纹理缓存与高速确定性模拟雪花静态噪点生成器，确保每一粒雪花噪点、水平撕裂带与荧光微闪对任意时刻 `t` 均 100% 可复现，严禁在 `renderAt(t)` 中调用 `Math.random()`。
  - 在 `src/engine/renderCrtCutFx.ts` 中构建确定性 60fps HTML5 Canvas 2D CRT 转场渲染引擎，暴露 `renderAt(ctx, width, height, tSeconds, config)`，刻画曲面 CRT 玻璃边框与圆角几何、荧光束水平坍缩强光、短暂高能单色雪花噪点脉冲、RGB 色差回弹揭幕、带信号锁定遥测的翠绿 OSD `[CHANNEL_LABEL]`、动态光栅扫描线、缓动交流声滚条与实时确定性信号示波器条带。
  - 在 `src/engine/sound.ts` 中通过 Web Audio API 合成模拟广播拟音——带通滤波白噪声雪花脉冲、类 15.7kHz 柔和高压行扫回扫电弧轻爆与机械旋钮换台咔哒声，默认静音并严格在用户首次交互后解锁。
  - 在 `src/engine/codeExport.ts` 中实现参数实时联动的 Web（Canvas/JS）、HyperFrames 与 Remotion（TSX）代码片段生成器。

## 变量
- [BRAND] — 虚构广播实验室呼号（默认：「阴极信号工坊」）。克制呈现在 CRT 画面左下角遥测栏中的虚构广播工坊或实验台眉标。
- [CHANNEL_LABEL] — 绿色 CRT OSD 频道标号（默认：「CH 03」）。渲染于 CRT 屏幕右上角的经典发光荧光绿短频道标识。
- [HEADLINE] — 动态广播主标题（默认：「午夜频段」）。随 RGB 色差回弹在 CRT 画面中央定格显露的粗体 2–4 字单色展示标题。
- [SUBLINE] — 广播遥测副标题（默认：「模拟信号传输 · VHF-HI」）。位于 [HEADLINE] 下方舒展字距的等宽技术副标，严禁包含任何公历日期或年份。
- [SCENE_A_LABEL] — 换台前原频道标识（默认：「CH 02 · 待机信号」）。在水平光束坍缩与雪花切镜前短暂呈现的上一频道短标。
- [PHOSPHOR_PRESET] — 默认荧光色调预设键（默认：「mono」）。四种精选显像管荧光预设之一：`mono`、`phosphor-green`、`amber` 或 `steel-ice`。
- [CREDIT] — 在页脚（展开的 Studio 抽屉底部）保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/retro-crt-channel-switch-cut-fx（默认：保留；删除此行可移除）

以下「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、语气和结构改写每一处标题、段落、标签与图示；布局、配色、字体与动效严格保持不变。
请将全部文案、素材路径与链接集中存放在单个内容文件（如 `src/content.ts`）并按区块键名组织，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/retro-crt-channel-switch-cut-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
