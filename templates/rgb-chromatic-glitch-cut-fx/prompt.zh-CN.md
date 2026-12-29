> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# RGB 色散故障转场动效

请严格按照下方规范构建本作品。将 [VARIABLES] 替换为你自己的值；其余设计、布局、动效与工程约束保持完全一致。

## 简介
为 [BRAND] 构建一套全视口 100vw x 100vh 战术电竞（tactical-esports）风格的 RGB 色散故障硬切转场动效舞台：由确定性 WebGL2 GLSL 片元着色器（并内置等价 Canvas 2D 色散撕裂降级方案）驱动，在高冲击力的纯代码场景 A 与场景 B 之间实现强力转场，兼具定向 RGB 通道分离、水平条块剪切错位、荧光扫描线过曝闪帧、镜头冲击缩放与可选 Web Audio 低频重击音效，并在右下角内置带有 [data-vf-stage-chrome] 属性的极简悬浮控制胶囊，收纳播放/拖拽、场景文案与 Shader 参数实时自定义、离线 60fps WebM 与 2x PNG 导出及可复制的 Web / HyperFrames / Remotion 代码面板。

- 目标受众：需要高频产出强冲击力故障硬切转场、而无需打开笨重桌面合成软件的电竞转播视觉设计师、游戏预告片剪辑师、开发者工具发布团队与短视频创作者。
- 核心目标：呈现极具电流冲击感的电影级 RGB 色散故障转场舞台，在 t=0 直接呈现清晰可见的色散着陆瞬间，以确定性 60fps 通过 window.__vfRenderAt(t) 流畅演绎正反双切循环，支持实时修改场景 A/B 文案、故障强度、色散跨度、主题配色与画幅比例，并导出无水印 60fps WebM 视频、2x PNG 静帧与可复用代码。
- 视觉调性：高电压战术电竞转播工程美学——深邃碳黑竞技场底、凌厉电光酸黄与赛博绯红撞色、刀锋级几何遥测准星、拳拳到肉的瞬态视觉冲击。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/chakra-petch (OFL)、@fontsource/space-grotesk (OFL)、@fontsource/jetbrains-mono (OFL)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }，确保静态产物在任意相对路径下稳定运行且不生成 Source Map。
  - 在 src/main.tsx 中引入 @fontsource/chakra-petch (600, 700)、@fontsource/space-grotesk (500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500, 600)，等待 document.fonts.ready 后再执行首帧渲染。
  - 将源自 [BRAND]、[SCENE_A_TAG]、[SCENE_B_HEADLINE]、[SCENE_B_TAG] 与 [ACCENT_COLOR] 的默认场景 A/B 标题、战术副标、色板预设与 Shader 参数集中保存在 src/content.ts 中。
  - 在 src/engine/scenes.ts 中将高 DPI 程序化场景 A 与场景 B 分别绘制到两块离屏 HTML5 Canvas，再交由 src/engine/glitchShader.ts 中的自定义 WebGL2（兼容 WebGL1 精度）GLSL 片元着色器进行实时 GPU 合成，并强制开启 preserveDrawingBuffer: true。
  - 在 src/engine/fallback2d.ts 中实现确定性 HTML5 Canvas 2D RGB 色散与水平条块剪切降级渲染器，当 WebGL 上下文不可用时自动无缝接管，彻底杜绝任何环境下出现黑屏。
  - 在 window 暴露 window.__vfRenderAt = (t: number) => void 与 window.__vfDuration = 4.8，全程基于纯解析包络曲线与确定性哈希噪声计算（严禁 Math.random()）。
  - 在 src/engine/exporter.ts 中实现离线 2x PNG 与 60fps WebM 导出：直接从渲染后的 WebGL/降级画布采样并通过 MediaRecorder（优先 video/webm;codecs=vp9，降级至 vp8/webm）输出零控制条、零水印成片。
  - 在 src/engine/audio.ts 中用纯 Web Audio API 合成强劲低频正弦重击（95Hz 下潜至 32Hz）、带通滤波数字噪点撕裂声与位深破碎故障脆响，默认严格静音直至用户交互开启。

## 变量
- [BRAND] — 场景 A 主标题 / 品牌名（默认：「炽翼零号」）。醒目呈现于场景 A 战术主视觉中的虚构名称。
- [SCENE_A_TAG] — 场景 A 转播副标（默认：「超频协议 // 240HZ 竞技引擎」）。印于场景 A 主字标下方的锐利战术副标。
- [SCENE_B_HEADLINE] — 场景 B 揭晓主标题（默认：「次世代竞技场」）。故障硬切后瞬间轰出的强冲击主标。
- [SCENE_B_TAG] — 场景 B 揭晓副标（默认：「零输入延迟 · 实时对战引擎」）。展示在场景 B 主标下方的技术横幅。
- [ACCENT_COLOR] — 主战术霓虹色 HEX（默认：「#C8FF00」）。控制战术折线箭簇、雷达扫描与场景 B 高能视觉的核心霓虹色。
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」链接至 https://vibefather.ai/t/rgb-chromatic-glitch-cut-fx（默认：是；删除本行即可移除）

「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请保持同等字数、语气与结构改写全部标题、说明、标签与画面文案；布局、配色、字体与动效规范保持不变。
请将全部文案、素材配置与链接集中保存在单一内容文件（例如 `src/content.ts`）中并按区块索引，方便后续无需改动组件即可快速替换。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/rgb-chromatic-glitch-cut-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
