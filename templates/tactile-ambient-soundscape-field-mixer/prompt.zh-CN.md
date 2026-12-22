> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 触感环境声景现场混音器

请严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的内容；其余设计、结构与交互保持不变。

## 简介
一款采用精密机加工现场录音机质感的 Web Audio 环境声景混音器，设备名为 [BRAND]（[CHASSIS_SPEC]，默认场景「[DEFAULT_SCENE]」，状态标「[AUDIO_BADGE]」）。无需任何外部音频文件，完全通过 Web Audio API 实时程序化合成 6 路舒缓大气环境声道，驱动实体质感垂直推子、旋转式主控暖度滤波旋钮、实时双指针模拟 VU 电平表以及渐弱睡眠定时器。

- 目标受众：软件工程师、写作者、设计师、学生以及钟爱触感音频硬件的发烧友。
- 核心目标：在浏览器中提供真正舒缓、零延迟的专注声景控制台，拥有宛如日系精密袖珍现场录音机般的视觉与听觉体验。
- 整体调性：精密便携广播级录音机——拉丝银铝合金机身、温暖背光琥珀色 VU 表盘与令人安心的模拟硬件触感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/ibm-plex-sans (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 务必在 vite.config.ts 中设置 base: './' 与 build.sourcemap: false，确保 dist/index.html 加载相对路径 ./assets/... 脚本与样式表（严禁使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中引入 @fontsource/space-grotesk (500, 600, 700)、@fontsource/ibm-plex-sans (400, 500, 600) 与 @fontsource/ibm-plex-mono (400, 500, 600)。
  - 100% 在客户端使用 Web Audio API 实时合成全部 6 路环境声景（粉红/布朗/白噪声循环 + 带通/低通谐振滤波器 + 慢速有机 LFO 调制 + 细腻黑胶脉冲爆音生成器 + 立体声 40Hz 双耳节拍正弦振荡器），汇入主控低通暖度滤波器与立体声 AnalyserNode，真实驱动动态双指针模拟 VU 表。

## 变量
- [BRAND] — 现场混音器硬件名称（默认值：「声野 F6」）。虚构的便携声景混音设备名
- [BRAND_SLUG] — localStorage 预设键名前缀（默认值：「fielddeck」）。用户自存混音方案的存储前缀
- [CHASSIS_SPEC] — 机身顶部铭刻规格标语（默认值：「FD-06 立体声现场声景混音单元」）。硬件面板铭牌文字
- [DEFAULT_SCENE] — 初始激活场景预设（默认值：「深夜编码细雨」）。页面加载时默认启用的混音方案
- [AUDIO_BADGE] — 音频引擎状态徽章（默认值：「程序化 Web Audio · 离线运行」）。状态提示胶囊
- [CREDIT] — 在页脚保留一个低调的「Template by VibeFather」链接，指向 https://vibefather.ai/t/tactile-ambient-soundscape-field-mixer（默认：保留；删除此行即可移除）

「页面与区块」下的示例文案均基于默认值编写。如果你的变量取值不同，请对应重写每一处标题、段落、标签与配图内容——保持同等字数长度、语调与结构。布局、配色、字体与动效保持原样不变。
将所有文案、图片路径与链接集中管理在一个内容文件中（例如 `src/content.ts`），并按区块分类键值，方便后续在不改动组件代码的情况下直接替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/tactile-ambient-soundscape-field-mixer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
