> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 双耳空间音频 HRTF 舞台

请严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的值；其余所有内容均保持不变。

## 简介
一座富有触感的 360° 俯视双耳空间音频声场舞台（[BRAND]，默认场景「[SCENE_DEFAULT]」、「[ENGINE_BADGE]」、「[HEADPHONE_TIP]」）。将 4 组原生合成的原声分轨接入真正的 Web Audio `PannerNode`（`panningModel = 'HRTF'`）节点，在听者头部四周拖动任意发光声源球时，声音会真实环绕双耳移动，同时在 60fps 极坐标 Canvas 上激起清晰的声学波前涟漪。

- 目标受众：声音设计师、游戏音频工程师、氛围音乐人、空间计算创作者与 Web Audio 开发者。
- 核心目标：打造一款零下载、令人过耳难忘的空间音频乐器——在雷达听者头像周围拨动发光声球，声音立刻在耳畔实现左、右、贴近、远去乃至脑后环绕的空间穿梭。
- 视觉调性：精密消声室声学工作室——沉静的曜石暗室、锐利的极坐标角度标线、温润发光的声源光球，以及即拖即响的直观愉悦感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 务必在 vite.config.ts 中设置 base: './' 与 build.sourcemap: false，以确保 dist/index.html 通过相对路径 ./assets/... 加载脚本与样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/inter (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500, 600)。
  - 构建真正的 Web Audio 3D 空间音频引擎（`src/lib/spatialAudioEngine.ts`），将 4 组持续演奏的音乐 / 氛围合成器（温润大提琴五度持续音、滤波雨声与风铃、拨弦五声竖琴琶音、柔和模拟低频脉冲）分别接入独立的 `PannerNode`（`panningModel = 'HRTF'`、`distanceModel = 'inverse'`、`refDistance = 1`、`rolloffFactor = 1.4`），汇入共享算法立体声房间混响发送，再经左右声道 `ChannelSplitterNode` -> 双路 `AnalyserNode` 输出双耳实时电平表。
  - 将 2D 极坐标 Canvas 指针拖拽 `(x, y)` 坐标与仰角滑块精准映射至 3D `positionX / positionY / positionZ` 及听者头部偏航角旋转（`forwardX / forwardZ`），全程使用 `setTargetAtTime` 确保丝滑无爆音的空间运动。

## 变量
- [BRAND] — 空间音频舞台品牌（默认值：「声境场」）。虚构的双耳空间音频工作室
- [BRAND_SLUG] — 小写域名标识（默认值：「aurafield」）。用于导出的场景 JSON 文件名
- [SCENE_DEFAULT] — 初始空间预设标签（默认值：「夜曲声室 · 4 组原声分轨」）。启动加载的空间混音预设
- [ENGINE_BADGE] — 音频 DSP 规格徽章（默认值：「Web Audio HRTF 3D · 距离反比衰减」）。顶部控制栏技术徽章
- [HEADPHONE_TIP] — 柔和的耳机聆听提示（默认值：「建议佩戴耳机以体验 360° 双耳空间定位」）。顶部精巧提示横幅
- [CREDIT] — 在页脚保留一个小巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/3d-binaural-spatial-audio-hrtf-stage（默认值：yes；删除此行即可移除）

「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请按相同的长度、语气和结构重写每一处标题、段落、标签和图像描述。布局、色彩、字体与动效保持不变。
请将所有文案、图像路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-binaural-spatial-audio-hrtf-stage?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
