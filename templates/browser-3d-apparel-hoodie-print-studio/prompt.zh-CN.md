> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 服饰卫衣印花工作室

严格按照以下规范构建本网站。将 `[VARIABLES]` 替换为你的自定义值，其余设计、结构与交互保持不变。

## 简介
面向 `[BRAND]` 打造的电影级零后端浏览器 Three.js 3D 重磅街头卫衣与廓形短袖印花配置工作室，具备程序化垂坠纯棉毛圈卫衣模型、支持自定义 PNG/SVG 与内置矢量图案的胸口/后背/袖口实时 UV 印花映射、10 款成衣水洗矿染配色、360° 电动转台控制，以及本地 2x 高清 PNG 型录与 60fps 旋转 WebM 视频导出能力。

- 目标受众：独立街头服饰品牌、服装平面设计师、创意周边工作室与定制按需印制品牌。
- 核心目标：让设计师无需桌面 3D 建模软件即可在浏览器中将自定义图案实时贴合到写实 3D 重磅潮牌版型上，快速推敲水洗染剂、印花工艺与多部位构图，并一键在本地导出可直接交付客户的 2x PNG 型录成图或 60fps 360° WebM 转台样片。
- 视觉与语气：触感奢华街头制衣工坊——深沉暗房棚拍光影、精密服装工艺规格排版、真实棉织物肌理与干脆的硬件级交互阻尼。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/syne (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。零后端、无服务端代码、无外部 API 调用。
- 项目配置：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保所有静态文件通过相对路径解析且不输出 source map。
  - 在 `src/main.tsx` 中引入 `@fontsource/syne`（600、700）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500、600）。
  - 在 `tailwind.config.ts` 中配置自定义色彩与 fontFamily 词元（display: Syne，sans: Inter，mono: JetBrains Mono）。
  - 将全部品牌元数据、服装工艺参数、10 款成衣水洗色卡、6 款原创内置街头矢量图案规格、3 套棚拍灯光情绪、机位预设与界面文案集中维护在单一文件 `src/content.ts` 中。
  - 在 `src/studio/` 下实现纯 Three.js 工作室引擎模块：高细分程序化垂坠卫衣与廓形短袖几何体及无重叠 UV 印花分区（`garmentGeometry.ts`）、程序化棉质毛圈织纹/罗纹针织/水洗矿染 CanvasTexture 及凹凸粗糙度贴图生成器（`fabricTextures.ts`）、胸口/后背/袖口实时多区 UV 印花与工艺合成器（`printCompositor.ts`）、稳健的五点棚拍布光与 OrbitControls 视口引擎（`sceneEngine.ts`），以及 2x PNG 型录与 60fps 360° MediaRecorder WebM 导出器（`exporter.ts`）。
  - 关键 WebGL 稳定性铁律：仅使用标准 `THREE.WebGLRenderer({ antialias: true, preserveDrawingBuffer: true })`、搭配 `THREE.SRGBColorSpace`、`ACESFilmicToneMapping`、`PCFSoftShadowMap`、标准 `MeshStandardMaterial` 与标准 HTML `CanvasTexture` 贴图。严禁使用 `PMREMGenerator`、`HalfFloatType`、`FloatType`、`RoomEnvironment`、`RGBELoader`、`EXRLoader` 或 `EffectComposer` 后处理通道，确保软件 WebGL 与所有桌面显卡均可稳定渲染高质感服装且杜绝黑屏故障。
  - 在 `src/studio/sound.ts` 中提供克制的可选 Web Audio 触觉微动音效模块，仅在首次用户手势后激活，并由顶栏静音/开启图标按钮控制。

## 变量
- `[BRAND]` — 3D 服饰工作室名称（默认：“织影成衣 3D 工坊”）。显示在顶部工作室栏、后领织标、型录导出卡片与页脚。
- `[STUDIO_SUBTITLE]` — 顶栏与型录规格条展示的简短副标题（默认：“重磅毛圈与针织 UV 印花实验室”）。控制在 54 个字符以内。
- `[COLLECTION_CODE]` — 虚构服饰系列或批次代号（不含公历年份，默认：“SERIES-04 HEAVYWEIGHT”）。简短大写服装批次编码，严禁出现任何年份或日期。
- `[DEFAULT_SKU]` — 导出 2x PNG 型录图与 60fps WebM 旋转样片时使用的文件名前缀（默认：`ag3d-hoodie-480`）。小写连字符标识。
- `[CREDIT]` — 在页脚保留指向 https://vibefather.ai/t/3d-apparel-hoodie-print-studio 的轻量 “Template by VibeFather” 链接（默认：是；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、语气与结构重写全部标题、段落、标签与示例数据；布局、配色、字体与动效保持不变。
将全部文案、素材路径与链接集中在单一内容文件（例如 `src/content.ts`）并按区块键值组织，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/browser-3d-apparel-hoodie-print-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
