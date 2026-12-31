> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 瑞士机械八音盒工坊

请严格按照以下规范构建本网站。将 `[VARIABLES]` 替换为你自己的内容；其余设计、布局、机械动效与交互细节保持不变。

## 简介
为位于 `[WORKSHOP_CITY]` 的虚构钟表声学工坊 `[BRAND]` 打造一座博物馆级 Three.js 3D 瑞士圆筒机械八音盒与实时旋律音钉编曲工坊。访客可自由旋转鉴赏带铰链斜角水晶观景盖的传世嵌花硬木琴盒，近距离观看旋转的黄铜钉筒拨动 18 枚独立振动的拉丝弹簧钢音梳齿片，以及同步旋转的调速风叶与蝴蝶形黄铜发条钥匙；在 18×32 音钉滚筒钢琴卷帘上自由编曲或切换内置旋律，并与纯代码合成的 Web Audio 金属音梳钟声 1:1 精准同步；支持实时切换木料与天鹅绒内衬、自定义盒盖黄铜铭牌刻字、离线导出高分辨率 PNG 纪念卡片，以及复制带 `#melody=` 哈希编码的可分享旋律链接。

- 目标受众：探索交互式 3D 工艺与触感 Web Audio 声音玩具的设计师、创意开发者、音乐爱好者与机械收藏家。
- 核心目标：呈现首屏即鲜活运转的博物馆级 3D 钟表机械视觉核心，并搭配在桌面端与移动端都顺手好玩的音筒编曲工作台，全程零外部素材依赖。
- 气质基调：精雅的瑞士制表工艺感、暖调羊皮纸编辑级精密排版与沉静愉悦的感官体验，绝不杂乱或浮夸。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 配置 `vite.config.ts`：`base: './'`、`build.sourcemap: false`、`minify: 'esbuild'`。
  - 将所有可编辑工坊文案、变量默认值、4 首内置 18×32 旋律预设、木料与绒面材质说明、机位预设元数据及铭牌默认刻字集中保存在单一 `src/content.ts` 模块中。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字体字重：`Cormorant Garamond`（500、600、700）、`Plus Jakarta Sans`（400、500、600、700）与 `JetBrains Mono`（400、500、600）。
  - 初始化 Three.js `WebGLRenderer`：`{ antialias: true, alpha: false, preserveDrawingBuffer: true, powerPreference: 'high-performance' }`，DPR 上限为 `Math.min(window.devicePixelRatio, 2)`，启用 `THREE.SRGBColorSpace`、`THREE.ACESFilmicToneMapping`（`exposure 1.15`）及 `THREE.PCFSoftShadowMap`。
  - 关键 WebGL 兼容性红线：严禁使用 `PMREMGenerator`、`HalfFloatType`/`FloatType` 渲染目标、`EffectComposer` 后处理或 `MeshPhysicalMaterial.transmission` 折射通道（在软件 WebGL / SwiftShader 环境下极易黑屏）。严格通过程序化 `CanvasTexture` 反照率/凹凸/粗糙度贴图、多光源影棚布光系统、无环境贴图高光清漆以及干净的半透明物理玻璃来打造博物馆级黄铜、拉丝钢、木纹与斜角水晶质感。
  - 在独立的 `src/audio/musicBoxAudio.ts` 模块中纯代码使用 Web Audio API 合成所有金属音梳音色、音钉拨弦瞬态、胡桃木箱体共鸣、上弦棘轮声与盒盖拟音；仅在首次用户交互后惰性创建或恢复 `AudioContext`，确保页面首屏加载零控制台警告。
  - 将 18×32 布尔音钉矩阵、当前 BPM、所选木料、天鹅绒内衬及盒盖铭文编解码至 URL 哈希（`#melody=<base64url-payload>`），使分享链接打开后可完整复现定制旋律。
  - 组件卸载时完整释放所有 Three.js 几何体、材质、贴图、`ResizeObserver` 与 `requestAnimationFrame` 循环，并严格响应 `prefers-reduced-motion`。

## 变量
- `[BRAND]` — 工坊名称（默认：「钟韵工坊」）。展示于顶栏、盒盖黄铜铭牌刻字与纪念卡导出的虚构八音盒工坊名。
- `[WORKSHOP_CITY]` — 工坊产地（默认：「圣克鲁瓦山谷」）。镌刻于机芯铭牌与副标题中的高山制表山谷地名。
- `[MOVEMENT_NAME]` — 机芯型号（默认：「18 音圆筒机芯」）。不含任何公历年份的机械机芯编号。
- `[DEFAULT_MELODY]` — 首屏默认旋律名（默认：「G 大调夜曲」）。页面加载时预载的第一首经典旋律标题。
- `[PLAQUE_INSCRIPTION]` — 盒盖内铭文（默认：「手工植钉鎏金黄铜滚筒与十八枚精调钢齿」）。镌刻于掀开盒盖内侧黄铜铭牌上的简短工艺铭文。
- `[CREDIT]` — 在页脚保留一行精巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/3d-swiss-mechanical-music-box-atelier（默认保留；删除此行即可移除）。

下方「页面与区块」中的文案均按上述默认值编写。如果你修改了变量，请按相同篇幅、语气与结构重写所有标题、段落、标签与画面铭文，同时完整保留布局、配色、字体与动效。
请将所有文案、资源路径与链接统一保存在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需改动组件即可快速换皮。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-swiss-mechanical-music-box-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
