> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 活版铸铁印刷工坊

请严格按照以下规范构建本网站。将 [VARIABLES] 替换为你自己的值；其余设计、布局、交互与技术细节保持不变。

## 简介
面向 [BRAND]（[WORKSHOP_TAGLINE]）打造的复古触感 Three.js 3D 铸铁平压活版印刷机与定制压凹海报工坊。全程序化建模的黑色铸铁飞轮、旋转黄铜匀墨盘、往复上墨辊、凸起金属活字版框、铰链压印台、胡桃木拉杆与压凹棉浆纸张能够真实合模压印，将用户自定义的标题、副标题、木刻活字饰花与油墨颜料（朱砂红、普鲁士蓝、炭墨黑或金箔色）直接印制到高分辨率压凹 CanvasTexture 上。拉动交互压杆即可观看完整机械印刷循环，伴随纯代码 Web Audio 铸铁撞击声与墨辊嘶鸣，并支持 100% 离线导出高清 2x PNG 活版印刷海报。

- 受众：字体排印师、编辑设计师、创意总监、独立创作者，以及寻求触感 3D 海报生成器与工艺展示的印刷爱好者。
- 目标：交付一间即开即玩、沐浴在暖阳下的 3D 活版印刷工坊，让用户自由编排定制海报、拉动带机械合成音效的物理动画铸铁印刷机、感受棉浆纸上的真实压凹肌理，并导出印刷级 2x PNG。
- 语气：复古印刷工坊工艺美学：温润、触感扎实、考究且严谨排版，在厚重铸铁工业质感与克制的暖纸编辑美学之间取得平衡。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/playfair-display (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- 构建：`npm run build` → 静态文件输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要求：
  - 在 `vite.config.ts` 中配置 `base: './'`、`build.sourcemap: false`，并通过 `manualChunks` 将 `three` 拆分为独立 vendor chunk。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字体字重：Playfair Display (600, 700, 800, 900 与 italic 600)、Inter (400, 500, 600) 与 IBM Plex Mono (400, 500, 600)；在首次海报画布压印前等待 `document.fonts.ready`，确保首帧字体清晰锐利。
  - 将全部文案、品牌标识、精选样张预设、油墨颜料、纸张材质、饰花元数据与导出文件名前缀集中维护在单一 `src/content.ts` 文件中。
  - 在 `src/print/posterCanvas.ts` 中构建离线高分辨率活版海报合成器，生成：(1) 1200x1600 色彩与纸纹 `CanvasTexture`（带逼真活版压凹高光/暗部咬痕与可选木纹干印肌理）；(2) 配套的 1200x1600 凹凸/高度图 `CanvasTexture`，让侧光在 3D 棉纸上投射出真实物理压凹阴影；(3) 无水印 2x PNG 离线下载工具。
  - 使用标准 `WebGLRenderer`（`antialias: true`、`preserveDrawingBuffer: true`、`ACESFilmicToneMapping`、`SRGBColorSpace`、`PCFSoftShadowMap`、`pixelRatio` 上限为 2）搭配显式三点暖日光影棚灯光与程序化 `CanvasTexture` PBR 粗糙度/凹凸贴图（砂型铸铁、拉丝黄铜、橡木工作台纹路、棉浆纸纤维）构建 Three.js 场景；严格避免使用 `PMREMGenerator`、`RoomEnvironment`、`HalfFloatType` 渲染目标、外部 HDRI 贴图或易出错的后处理管线。
  - 在 `src/audio.ts` 中打造零外部素材的纯代码 Web Audio 机械拟音引擎，合成铸铁连杆撞击声、飞轮惯性转动声、粘性橡胶墨辊嘶鸣声、压印台合模闷响与清脆的黄铜色卡切换咔哒声；严格在首次用户交互后启动 `AudioContext`，并在顶栏提供常驻声音开关。

## 变量
- [BRAND] — 印刷工坊名称（默认：「古铜印坊实验室」）。显示在顶栏、样张牌记与页面标题中的虚构活版印刷工坊名。
- [WORKSHOP_TAGLINE] — 工坊副标题（默认：「铸铁平压与木活字排版工坊」）。位于工坊标题旁的紧凑说明。
- [DEFAULT_HEADLINE] — 默认海报主标题（默认：「压痕之艺 · 活版印记」）。锁定在字版框内并压印在初始样张上的大写主标题。
- [DEFAULT_COLOPHON] — 默认牌记印文（默认：「第四卷 · 600 克纯棉纸手工拉印」）。压印在海报底部的版次说明行（严禁包含公历年份）。
- [EXPORT_PREFIX] — 导出 PNG 文件名前缀（默认：「gutong-letterpress-poster」）。下载 2x PNG 海报时使用的小写连字符前缀。
- [CREDIT] — 在页脚保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/3d-letterpress-printing-press-workshop（默认保留；删除本行即可移除）

以下「页面与区块」中的文案均按默认值撰写。若你的变量值不同，请围绕新变量重写所有标题、说明、标签与示例数据，保持相同篇幅、语气与结构；布局、配色、字体与动效严格遵循下文规范。
请将全部文案、图片路径与链接集中维护在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-letterpress-printing-press-workshop?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
