> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 定制香氛调香工作室

请严格按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余部分保持不变。

## 简介
为坐落于 [CITY] 的 [BRAND] 打造一座丝绒奢华风 Three.js 3D 高定调香工作室，预置经典配方「[EDITION_NAME]」（[BATCH_CODE]）。整体置于深邃茄紫黑曜石空间中，以温润烟熏琥珀轮廓光与植物玫瑰铜色点缀；舞台中央陈列一只程序化雕琢的 3D 竖棱水晶玻璃香水瓶，配滚花实心黄铜磁吸瓶盖与微光流转的瓶内香水液，四周升腾着细微飘逸的香雾微粒。访客可在交互式三层嗅觉金字塔中挑选前调、中调、后调植物香材并调节浓度权重——实时见证 3D 瓶内液色、折射光晕与 5 轴 SVG 气味雷达图（木质、柑橘、花香、烟熏、清新）平滑蜕变；通过 CanvasTexture 将自定义羊皮纸瓶身铭牌实时镌刻至 3D 香水瓶面；自由切换香精浓度（淡香水 EDT / 浓香水 EDP / 30% 香精 Extrait）与容量规格（50ml / 100ml）并实时核算奢华礼盒定价；还可离线导出 2x 高定配方卡 PNG。

- 目标受众：高定沙龙香氛品牌、定制美妆 DTC 品牌、美妆电商创意工作室及体验式产品设计师。
- 核心目标：传递高级香水屋的感官奢华与玻璃黄铜真实材质触感，同时提供深度交互式定制体验与可分享的离线配方卡片。
- 整体调性：仪式感、静谧奢华、植物学精准美学与温润杂志级格调。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要求：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }，确保相对路径始终准确解析。
  - 在 src/main.tsx 中直接引入 @fontsource/cormorant-garamond (500, 600, 700)、@fontsource/inter (400, 500) 及 @fontsource/jetbrains-mono (400, 500)。
  - 配置 WebGLRenderer 开启 antialias: true、preserveDrawingBuffer: true、PCFSoftShadowMap、ACESFilmicToneMapping，并在 WebGL 失败时提供清晰的 Canvas2D 玻璃瓶降级方案——确保零控制台报错。
  - 精细建模程序化 3D 竖棱玻璃香水瓶（厚重玻璃瓶底、建筑感垂直棱纹、MeshPhysicalMaterial 透射/清漆高光、独立的内部着色香水液体及液面弯月面边缘、金属喷头项圈、纤细导液管及滚花厚重拉丝黄铜磁吸盖），并叠加通过 CanvasTexture 实时渲染的清晰羊皮纸正面瓶标，动态展示 [BRAND]、自定义 [EDITION_NAME]、香精浓度与 [CITY]。
  - 在 src/content.ts 中集中管理品牌变量、4 套调香大师精选配方预设、12 种植物原料（前调 4 种、中调 4 种、后调 4 种，各含十六进制液色贡献与 5 轴嗅觉向量）、浓度/容量定价及礼盒选项。
  - 实现离线 2x 高 DPI 定制配方与 3D 瓶身卡片 PNG 导出，融合截取的 3D 瓶身渲染图、嗅觉金字塔香材清单、5 轴雷达图与专属批次印记。

## 变量
- [BRAND] — 香氛世家名称（默认：「暮霭香舍」）。虚构奢华香水品牌名
- [EDITION_NAME] — 默认定制香氛名称（默认：「沉香与佛手柑」）。实时印刻于 3D 玻璃瓶标的定制香名
- [BATCH_CODE] — 瓶身批次铭文（默认：「NO. 07 · 香精版」）。瓶标上的简短镌刻副行
- [CITY] — 调香工坊城市落款（默认：「格拉斯」）。瓶标与配方卡上的工坊城市名
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/3d-bespoke-fragrance-scent-studio 的小号「Template by VibeFather」链接（默认：yes；删除此行即可移除）

「页面与区块」中的文案均按默认值编写。如果你的变量值不同，请按相同长度、调性和结构改写每一处标题、段落、标签与画面文案。布局、色彩、字体与动效保持不变。
将所有文案、图片路径与链接集中存放在同一个内容文件（例如 `src/content.ts`）中并按区块索引，以便日后替换内容而无需改动组件。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-bespoke-fragrance-scent-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
