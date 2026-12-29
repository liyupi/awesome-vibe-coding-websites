> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 电影取景器 REC 倒计时动效工作室

严格按照以下规范构建本应用。将文中的 [VARIABLES] 替换为你自己的内容，其余视觉、布局、动效与工程细节保持一致。

## 简介
一个全视口 60fps 电影光学取景器 HUD 与 3-2-1 变焦 REC 倒计时动效工作室，采用确定性 HTML5 Canvas 2D 渲染、程序化 Web Audio 机械快门音效合成、实时参数编辑、离线 60fps WebM 与 2x PNG 导出，以及可一键复制的 Web、HyperFrames 与 Remotion 代码片段。

- 目标受众：需要为产品发布片、作品集短片与片头字幕制作可定制电影取景器倒计时开场的动效设计师、创意开发者、产品营销人员与独立影片创作者。
- 核心目标：首屏加载即呈现占据 85% 以上视口面积、工业级质感的动态电影取景器动效舞台，同时提供确定性时间轴拖拽、实时视觉参数定制、离线 WebM/PNG 导出与开箱即用的多框架代码导出。
- 整体调性：精密工业电影监视器仪器质感：哑光曜石黑、锐利光学十字准线、克制的祖母绿对焦锁定遥测、绯红录制信号灯，零多余营销文案。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT)、react-dom (MIT)、lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)、@fontsource/inter (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API 请求。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build.sourcemap: false`，确保静态产物在任意子路径下正常运行且不输出 source map。
  - 在 `src/main.tsx` 中引入 `@fontsource/space-grotesk`（500、600、700）、`@fontsource/ibm-plex-mono`（400、500、600）与 `@fontsource/inter`（400、500、600），并在首次高 DPI 画布捕获前等待 `document.fonts.ready`，确保 Canvas 文本稳定使用本地打包的自托管字体。
  - 将全部默认品牌名、揭示标题、镜头读数、片段编号、LUT 色彩预设与初始相机参数集中存放在 `src/content.ts`，替换模板变量时同步更新取景器默认值与生成的代码片段。
  - 在 `src/engine/renderViewfinder.ts` 中以纯确定性渲染函数 `renderViewfinderFrame(ctx, width, height, timeSec, config)` 实现整段动画，确保实时 60fps 播放、手动时间轴拖拽、2x PNG 导出与 60fps WebM 录制输出逐帧完全一致。
  - 在 `src/engine/shutterAudio.ts` 中通过 Web Audio API 纯代码合成机械快门声、自动对焦双嘀锁定音与低噪倒计时脉冲，零外部音频文件，严格在用户首次指针或键盘交互后解锁，并配有无障碍静音开关。
  - 在 `src/engine/codeExport.ts` 中实现 Web、HyperFrames 与 Remotion 代码模板生成器，将当前实时自定义参数注入干净、独立、可直接复制的代码中。

## 变量
- [BRAND] — 光学场记品牌名（默认：「隼镜光学」）。显示在取景器场记角标中的简短虚构制片厂或光学工坊名称。
- [TITLE_TEXT] — 揭示主标题（默认：「初光启幕」）。在 3-2-1 倒计时与机械快门触发后定格揭示的醒目主标题。
- [SUBTITLE_TEXT] — 揭示副标题（默认：「卷四 · 导演剪辑版」）。主标题下方的等宽辅助说明行（严禁包含公历日期或年份）。
- [LENS_READOUT] — 镜头遥测读数（默认：「50MM T1.4 变形宽银幕」）。显示在左下角 HUD 的虚构镜头焦段与光圈读数。
- [CLIP_ID] — 胶片片段编号（默认：「A004_C019」）。显示在 REC 录制信号灯旁的简短卷号与场次代码。
- [CREDIT] — 在页脚保留低调的「Template by VibeFather」链接并指向 https://vibefather.ai/t/camera-viewfinder-rec-countdown-fx（默认：保留；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同的长度、语气和结构重写全部标题、文案与标签；布局、配色、字体与动效规范保持不变。
请将所有文案、素材路径与链接按区块键名集中存放在单个内容文件（如 `src/content.ts`）中，便于后续无需修改组件代码即可快速替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/camera-viewfinder-rec-countdown-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
