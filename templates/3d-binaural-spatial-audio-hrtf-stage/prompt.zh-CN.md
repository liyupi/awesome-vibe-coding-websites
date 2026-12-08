> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 3D 双耳空间音频 HRTF 舞台

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个可触控的 360° 俯视双耳空间音频声场（[BRAND]，默认 '[SCENE_DEFAULT]'、'[ENGINE_BADGE]'、'[HEADPHONE_TIP]'）。通过真正的 Web Audio `PannerNode`（`panningModel = 'HRTF'`）节点路由 4 条原生合成的声学音轨，因此拖动听者头部周围的任意光球时，声音会可听地绕你的耳朵环绕，同时在 60fps 的极坐标 Canvas 上动画呈现清晰的声波波前。

- 受众：声音设计师、游戏音频工程师、氛围音乐人、空间计算创作者和 Web Audio 开发者。
- 目标：打造一个令人难忘、零下载的空间音频乐器，在雷达头周围移动发光光球时，声音立即左右、远近、脑后穿行。
- 基调：精密消声学录音棚——平静的深色黑曜石腔室、清晰的极坐标度数标线、温暖发光的声学光球，以及即时的触觉愉悦。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/inter（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 构建一个真正的 Web Audio 3D 空间引擎（`src/lib/spatialAudioEngine.ts`），连接 4 个连续的音乐/环境合成器（Warm Cello Fifth Drone、Filtered Rain & Wind Chimes、Plucked Pentatonic Harp Arpeggio、Soft Analog Sub Pulse），每个合成器都通过自己的 `PannerNode`（`panningModel = 'HRTF'`、`distanceModel = 'inverse'`、`refDistance = 1`、`rolloffFactor = 1.4`）接入共享的算法立体声房间混响发送 + 左/右 `ChannelSplitterNode` -> 双 `AnalyserNode` 耳部电平表。
  - 将 2D 极坐标 Canvas 指针拖拽 `(x, y)` 坐标 + Elevation 滑块清晰地映射到 3D `positionX / positionY / positionZ` 和 Listener Yaw Rotation（`forwardX / forwardZ`），使用 `setTargetAtTime` 实现丝滑无爆音的空间运动。

## 变量
- [BRAND] — 空间音频舞台品牌（默认：“AuraField”）。虚构的双耳音频工作室
- [BRAND_SLUG] — 小写域名标识（默认：“aurafield”）。用于导出的场景 JSON 文件名
- [SCENE_DEFAULT] — 初始空间预设标签（默认：“Nocturne Chamber · 4 Acoustic Stems”）。加载的空间混音预设
- [ENGINE_BADGE] — 音频 DSP 规格徽章（默认：“Web Audio HRTF 3D · Inverse Distance”）。顶部栏技术徽章
- [HEADPHONE_TIP] — 细微的耳机聆听提示（默认：“Headphones Recommended for 360° Binaural Cues”）。温和的工作室横幅提示
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/3d-binaural-spatial-audio-hrtf-stage（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/3d-binaural-spatial-audio-hrtf-stage?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
