> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 液态涟漪悬停折射着色器

请严格按照以下规范构建本页面。将 [VARIABLES] 替换为你自己的值；其余设计、布局与动效细节保持不变。

## 简介
一个纯净工作室舞台级 WebGL2 交互液态涟漪与色散折射着色器，在均匀暖雪花石膏画布上居中呈现一块程序化绘制的博物馆级编辑艺术画板，完整集成鼠标实时水波尾迹、确定性 60fps window.__vfRenderAt(t) 时间轴回放、本地离线 60fps WebM 与 2x PNG 导出，以及可直接复制的 Web、HyperFrames 与 Remotion 源码。

- 目标受众：设计工程师、创意前端开发者、品牌工作室与动效设计师，适用于在官网首屏构建触感液态画幅或在视频时间线中渲染锐利 60fps 标题视觉。
- 目标：交付一款极其锐利、开箱即用的交互流体折射动效模块——在 t=0 首帧即呈现极具辨识度的立体水光，悬停与拖拽反馈物理自然，且可轻松导出为网页组件或视频成片。
- 气质：建筑感、触感细腻、克制沉静、光学通透、高端时尚画册级精密度。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL)、@fontsource/plus-jakarta-sans (OFL)、@fontsource/jetbrains-mono (OFL)
- 构建命令：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 初始化配置：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }，确保任意子路径静态托管正常且不输出 source maps。
  - 直接在 src/main.tsx 中引入自托管字体 @fontsource/cormorant-garamond (400, 500, 600)、@fontsource/plus-jakarta-sans (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 将默认品牌文案、画板预设、色彩令牌与物理默认参数集中存放于 src/content.ts，替换变量后即可自动更新程序化艺术贴图与代码抽屉中的示例源码。
  - 基于 WebGL2 实现着色器（并在 WebGL 不可用时提供干净的 WebGL1 与 Canvas 2D 水波位移降级方案），通过 uniform 传入解析式多发射源环形缓冲水波数组而非浮点 FBO 扩展，确保 100% 确定性渲染并在各类 GPU 与软光栅环境中表现一致。
  - 挂载 window.__vfRenderAt = (t: number) => void，将 6.0s 无缝确定性循环精准步进至任意时间戳 t（单位：秒）并同步重绘画布，便于无头视频录制与逐帧检视。
  - 基于已渲染 WebGL 画布（开启 preserveDrawingBuffer: true）实现纯本地浏览器导出：通过离屏超采或原生高分画布调用 canvas.toBlob('image/png') 下载清晰 2x PNG 静帧，通过 canvas.captureStream(60) + MediaRecorder 确定性完整步进一个周期导出无水印 60fps WebM 视频。

## 变量
- [BRAND] — 艺术画板内展示的工作室或品牌标识（默认值：「曜光工坊」）。清晰优雅地印于画板左上角的简短标识名。
- [PLATE_TITLE] — 艺术画板上的编辑主标题（默认值：「色散均衡」）。以高对比展示衬线体呈现于画板上的精练雕塑感标题。
- [PLATE_SUBTITLE] — 画板边角的精微技术规格说明（默认值：「第四辑 · 液态光学」）。简短凝练的等宽规格注记。
- [ACCENT_HEX] — 画板内部的主光学强调色（默认值：「#295BFF」）。在水波峰脊间产生鲜明色散折射的饱和钴蓝或宝石色。
- [SECONDARY_HEX] — 辅助暖调建筑高光色（默认值：「#D95D39」）。与主强调色形成强对比纵深的赤陶暖橘或珊瑚色。
- [CREDIT] — 在页脚或抽屉底部保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/liquid-ripple-image-hover-shader（默认值：yes；删除本行即可移除）

以下「页面与区块」中的示例文案均基于默认值撰写。若你的变量值不同，请按相同字数、语气和结构重写每一处标题、段落、标签与画面文案，同时保持布局、配色、字体与动效不变。
将所有文案、资源路径与链接集中存放于单一内容文件（例如 `src/content.ts`）中并按区块索引，方便后续无需改动组件代码即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/liquid-ripple-image-hover-shader?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
