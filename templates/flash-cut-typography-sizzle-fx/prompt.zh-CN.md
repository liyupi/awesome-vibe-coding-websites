> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 闪切排版高燃开场动效

请严格按照下方规范构建本作品。将 [VARIABLES] 替换为你自己的值；其余设计、布局、动效与工程约束保持完全一致。

## 简介
为 [BRAND] 构建一套全视口 100vw x 100vh 节拍同步的发布会级闪切动态排版高燃开场动效舞台：采用通透的晨光磨砂（frosted-daylight）视觉美学，结合疾速动态文字砸屏、锐利正负极反转闪帧、电光钴蓝与朱红信号闪切、弹簧缩放冲击、确定性镜头微震动、可选 Web Audio 打击乐合成音效，并在右下角内置带有 [data-vf-stage-chrome] 属性的极简悬浮控制胶囊，收纳播放/拖拽、脚本与配色自定义抽屉、离线 60fps WebM 与 2x PNG 导出及可复制的 Web / HyperFrames / Remotion 代码面板。

- 目标受众：制作产品发布预告片、发布会开场短片与高完播率短视频/YouTube 片头的产品营销人员、创始人、创意总监与短视频创作者。
- 核心目标：打造极具冲击力且一眼可辨的动态排版舞台，在 t=0 直接砸出锐利的晨光磨砂主视觉字标，以确定性 60fps 无缝循环演绎 10 拍节奏编排，支持实时编辑台词与配色，并可离线导出无水印 60fps WebM 视频、2x PNG 静帧及框架代码。
- 视觉调性：锋利克制的瑞士发布会级影像美学——纯粹晨光瓷白与深黑反色撞击、高饱和电光钴蓝与信号朱红瞬切、精密几何对位十字准星、毫不拖泥带水的节拍纪律。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/syne (OFL)、@fontsource/space-grotesk (OFL)、@fontsource/jetbrains-mono (OFL)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }，确保静态构建产物在任意相对路径下流畅运行且不生成 Source Map。
  - 在 src/main.tsx 中引入 @fontsource/syne (700, 800)、@fontsource/space-grotesk (500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500, 600)，等待 document.fonts.ready 就绪后再执行 Canvas 首帧绘制。
  - 将源自 [BRAND]、[HEADLINE_ONE]、[HEADLINE_TWO]、[KEY_METRIC] 与 [FINALE_CTA] 的默认节拍脚本、品牌文案、主题色板与 BPM 参数集中保存于 src/content.ts。
  - 在 src/engine/renderer.ts 中实现纯确定性 HTML5 Canvas 2D 渲染引擎 renderScene(ctx, width, height, t, config)，采用解析弹簧冲击曲线与确定性哈希微震动（严禁 Math.random()），并在 window 暴露 window.__vfRenderAt = (t: number) => void 与 window.__vfDuration = 4.8。
  - 在 src/engine/exporter.ts 中实现离线 2x PNG 与 60fps WebM 导出：借助高 DPI 离屏 Canvas 与 MediaRecorder（优先 video/webm;codecs=vp9，自动降级至 vp8/webm），输出零界面 chrome、零水印的成片。
  - 在 src/engine/audio.ts 中使用纯 Web Audio API 合成可选节拍打击乐（低频底鼓重击、清脆白噪军鼓边击、高潮前高通上升 sweep），默认严格静音直至用户交互开启。

## 变量
- [BRAND] — 品牌或产品名称（默认：「曜光引擎」）。呈现于高潮收尾字标与角落对位印记的虚构产品名。
- [HEADLINE_ONE] — 开场冲击短语（默认：「极速构建」）。在 t=0 瞬间砸屏的粗体短句。
- [HEADLINE_TWO] — 反色闪切短语（默认：「零延迟响应」）。在首帧黑曜石正负极反转闪切中亮相的核心卖点。
- [KEY_METRIC] — 核心指标冲击印章（默认：「60 FPS」）。在电光钴蓝满屏闪帧上震撼呈现的短数值。
- [FINALE_CTA] — 高潮收尾徽章文案（默认：「现已正式发布」）。显示在最终品牌字标下方的精炼胶囊标语。
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」链接至 https://vibefather.ai/t/flash-cut-typography-sizzle-fx（默认：是；删除本行即可移除）

「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请保持同等字数、语气与结构改写全部标题、说明、标签与画面文案；布局、配色、字体与动效规范保持不变。
请将全部文案、素材配置与链接集中保存在单一内容文件（例如 `src/content.ts`）中并按区块索引，方便后续无需改动组件即可快速替换。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/flash-cut-typography-sizzle-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
