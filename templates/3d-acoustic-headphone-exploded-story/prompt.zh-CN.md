> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 声学耳机爆炸拆解故事

请严格按照以下规范构建该网站。将所有 [VARIABLES] 替换为你自己的内容；其余布局、视觉与交互保持原样。

## 简介
为声学工程品牌 [BRAND] 打造博物馆级滚动驱动 Three.js 产品发布网站，呈现于 [BRAND_CITY] 研发的 100% 原创平板振膜参考监听耳机 [PRODUCT_MODEL]。页面首屏即直接展开清透的磨砂日光 WebGL2 影棚画布，展示独创雕塑感工业造型（六边形开放式喷砂钛金属声学栅格耳罩、双轨碳钛悬浮头梁、倒角铣削双叉云台、胡桃木声学饰环与多边形微麂皮耳垫——绝不模仿任何商用耳机轮廓）。向下滚动或拖动拆解滑块即可沿轴向丝滑展开 7 层精密声学内部组件，阳极氧化饰面色卡可实时更新 PBR 材质，纯 Web Audio API 声学实验室则允许访客在线试听并实时对比 ANC 主动降噪频响衰减曲线。

- 目标受众：母带音频工程师、发烧友、工业设计爱好者及关注高工艺声学硬件的精品收藏玩家。
- 核心目标：通过实时 3D 爆炸拆解叙事与现场合成声学验证，直观展现平板磁体内部工程透明度，并引导访客完成定制饰面机位的线上预订。
- 视觉与文案语气：瑞士精密工业工艺——沉着、严谨、声学专业权威，兼具触感与克制，杜绝夸张营销口吻。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保静态产物在任意子路径下可靠运行。
  - 在 Tailwind CSS 3.4 中配置自定义色板令牌：alabaster (`#F2F5F9`)、frost (`#FFFFFF`)、slate-ink (`#101723`)、cobalt (`#1D5EF2`)、copper (`#C96A34`)、titanium-mist (`#DCE3EE`)、graphite (`#4B586B`)，以及字体族（display: Space Grotesk，sans: Inter，mono: JetBrains Mono）。
  - 在 `src/main.tsx` 中引入自托管字体 `@fontsource/space-grotesk`（500、600、700）、`@fontsource/inter`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500、600）。
  - 使用 `{ antialias: true, alpha: true, powerPreference: 'default', preserveDrawingBuffer: true }` 初始化 Three.js WebGLRenderer（严禁设置 `failIfMajorPerformanceCaveat: true`），开启 `ACESFilmicToneMapping` 与 `PCFSoftShadowMap`，通过 `THREE.PMREMGenerator` + `RoomEnvironment`（来自 `three/examples/jsm/environments/RoomEnvironment.js`，零外部 HDRI 下载）生成程序化影棚柔光箱反射，并将 `devicePixelRatio` 上限设为 `Math.min(window.devicePixelRatio, 2)`。
  - 在 `src/audioEngine.ts` 中构建简洁的程序化 Web Audio 引擎，实时合成环境噪声底（机舱 120Hz 轰鸣、城市交通嗡鸣、棚内粉红参考噪声、谐波扫频），路由至开放式监听、被动隔音与自适应混合 ANC 三组实时 `BiquadFilterNode` 衰减滤波链，并接入 `AnalyserNode` 实时 FFT 频谱缓冲——严格仅在用户显式点击后创建 `AudioContext`。
  - 将全部文案、章节叙事、7 层声学结构标注、饰面材质预设、声学模式、参数规格与预订选项集中维护在 `src/content.ts`。

## 变量
- [BRAND] — 声学品牌名称（默认：「隼鸣声学」）。虚构的声学工程品牌名称。
- [PRODUCT_MODEL] — 旗舰耳机型号名称（默认：「隼鸣 Planar-01」）。虚构的棚级平板耳机型号代号。
- [BRAND_CITY] — 研发工坊所在城市（默认：「苏黎世，瑞士」）。印刻于遥测页眉与页脚的研发工坊所在地。
- [STUDIO_EMAIL] — 工坊联系邮箱（默认：`studio@kestrelacoustics.example`）。虚构的工作室咨询邮箱。
- [PRIMARY_CTA] — 核心预订行动按钮文案（默认：「预订生产席位」）。用于顶部导航栏与饰面配置器的主按钮。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/3d-acoustic-headphone-exploded-story（默认：保留；删除此行即可移除）

以下「页面与区块」中的示例文案均基于默认值撰写。若你修改了变量值，请同步重写每一处标题、段落、标签与素材说明，保持相近篇幅、语气与信息结构；版式、色彩、排版与动效保持规范不变。
请将全部文案、路径与链接按区块键名集中存放在单个内容文件（如 `src/content.ts`）中，便于后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-acoustic-headphone-exploded-story?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
