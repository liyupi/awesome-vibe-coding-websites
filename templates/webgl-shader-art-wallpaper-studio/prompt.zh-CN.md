> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# WebGL 着色器艺术壁纸工作室

请严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
为 [BRAND]（[EDITION_TAG]、[STUDIO_HANDLE]）打造的浏览器原生 Three.js 自定义 GLSL 片元着色器艺术与壁纸生成工作室。整体包裹在极致纯净的哑光黑曜石界框之中，令流光溢彩的程序化着色器艺术占据约 70% 的视口舞台；用户可在 6 套真正的 GPU 片元着色器引擎之间实时切换（液态铬银涟漪、幻彩极光丝绸、玻璃焦散光影、动态半调矩阵、虹彩皂膜干涉、泰森多边形水晶棱镜），移动指针在着色器力场中激起丝滑涟漪，精细调节湍流强度、色散程度、胶片颗粒、运动速度、缩放比例及 6 套精选四色渐变调色盘（并支持逐个自定义十六进制色标），自由切换输出画幅裁切框（16:9 4K 桌面、4:5 编辑海报、1:1 专辑封面、9:16 手机壁纸），在滑出式代码抽屉中查看并复制当前 GLSL 片元着色器源码，以及离线导出真正的高分辨率 2x/4K PNG 艺术成图。

- 目标受众：品牌设计师、独立创作者、创意编程开发者、音乐人，以及需要定制首屏背景、海报、专辑封面与 4K 壁纸的网页开发者。
- 核心目标：第一帧即呈现令人沉醉、美术馆级别的实时 GPU 着色器视觉之美，同时提供细腻可感的参数微调与真正的离线 4K PNG 导出能力。
- 视觉调性：极简暗色创意编程精密仪器——克制的单色外框让流光溢彩的程序化色彩独享全部焦点。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }，确保相对路径资源在任意子路径下均能正确解析。
  - 在 src/main.tsx 中直接引入 @fontsource/space-grotesk（字重 500、600、700）、@fontsource/inter（字重 400、500、600）与 @fontsource/jetbrains-mono（字重 400、500）。
  - 为 WebGLRenderer 配置 antialias: true、preserveDrawingBuffer: true，并在 WebGL 不可用时提供富表现力的 Canvas2D 程序化渐变回退方案——逐一验证全部 6 套 GLSL 片元着色器均能零 WebGL 警告、零控制台报错干净编译。
  - 在 src/shaders.ts 中编写 6 套风格迥异且丝滑流畅的 GLSL ES 1.00/3.00 兼容片元着色器，统一接收 uniform float uTime、vec2 uResolution、vec2 uMouse、float uTurbulence、float uDispersion、float uGrain、float uScale 与 vec3 uColorA/B/C/D。
  - 将品牌变量、6 套着色器引擎元数据、6 套精选四色渐变调色盘（黑曜石棱镜、烈日朱红、冰川薄荷、钴蓝紫外、天鹅绒琥珀、虹彩珍珠）及输出画幅预设集中维护在 src/content.ts 中。
  - 实现真正的离线高分辨率 PNG 导出：将当前激活的着色器渲染至匹配所选画幅比例的离屏/重设尺寸 WebGL 目标（最高 3840x2160 或 2x 高清画布分辨率）并即时触发 PNG 文件下载。

## 变量
- [BRAND] — 着色器工作室名称（默认值：「棱光工坊」）。虚构的创意编程艺术工作室名
- [EDITION_TAG] — 引擎版本徽章（默认值：「GLSL 工坊 V2」）。紧邻品牌字标的紧凑等宽徽章
- [STUDIO_HANDLE] — 水印 / 元数据署名（默认值：「@lengguang_gl」）。用于导出作品元数据的轻巧署名
- [CREDIT] — 在页脚保留一个轻量的「Template by VibeFather」链接并指向 https://vibefather.ai/t/webgl-shader-art-wallpaper-studio（默认值：yes；删除此行即可移除）

下方「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请按相同篇幅、语气与结构重写每一处标题、段落、标签与视觉内容；布局、配色、字体与动效规范保持不变。
请将所有文案、图片路径与链接集中保存在单一内容文件中（例如 `src/content.ts`）并按区块键名组织，方便后续无需改动组件代码即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/webgl-shader-art-wallpaper-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
