> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 3D 定制运动鞋配色工作室

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个面向 [BRAND] 的交互式 Three.js 3D 性能运动鞋配色定制器，用于揭晓 [SHOE_MODEL]（[PRICE_USD]），并带有实时自定义后跟字母组合 '[MONOGRAM]'。场景设在一间明亮温暖的石灰岩鞋类工作室中，点缀着电光黄绿色、深靛蓝和红外珊瑚色；用户可环绕一只线条流畅、解剖结构精准的 3D 跑鞋，直接点击 7 个可定制鞋部区域（鞋面针织、防泥挡、后跟稳定片、侧向支撑笼、中底泡棉、外底纹路、鞋带与鞋舌）中的任意一个，以应用精选配色方案和程序化 PBR 纹理（工程针织、拉绒麂皮、防撕裂尼龙），选择精选专业配色预设，拖动 0-100% 的“解构鞋底工程”滑块，将鞋面、编织碳纤维推进板、氮气中底和抓地外底分离展示，查看实时重量（g）与堆叠/落差规格，触发细微的可选 Web Audio 触感点击音，并离线导出清晰的 2x 工作室 PNG 配色图。

- 受众：鞋类 DTC 品牌、运动服饰产品设计师、运动鞋创作者，以及构建旗舰级 3D 配置器的电商团队。
- 目标：交付一个触感十足、雕塑感强的 3D 运动鞋定制器，具备鲜明无误的轮廓工艺、真实的解构鞋底叙事，以及真正的离线 2x PNG 导出。
- 基调：动感运动服饰设计实验室——利落、运动感、画廊级、触感十足、零噱头。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、@types/three（MIT）、lucide-react（ISC）、@fontsource/syne（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }，以便相对资源可从任意子目录干净解析。
  - 在 src/main.tsx 中导入 @fontsource/syne（600、700）、@fontsource/plus-jakarta-sans（400、500、600、700）和 @fontsource/jetbrains-mono（400、500）。
  - 配置 WebGLRenderer，启用 antialias: true、preserveDrawingBuffer: true、PCFSoftShadowMap、ACESFilmicToneMapping，并在 WebGL 失败时提供清晰的 Canvas2D 配置回退——控制台零错误。
  - 在 src/sneakerGeometry.ts 中雕刻一个连贯、解剖学上令人信服的程序化 3D 运动鞋网格（轮廓摇杆中底、倒角华夫外底凸耳、弯曲的模压编织碳推进板嵌于鞋底叠层内、平滑雕刻的鞋面鞋头/鞋领/鞋舌、环绕式防泥板、带实时 CanvasTexture 字母组合的空气动力学后跟稳定器、侧向支撑肋笼，以及带金属鞋带头的交叉管状鞋带），并搭配程序化针织、麂皮、碳纤维编织和泡沫卵石凹凸 CanvasTextures。
  - 在 src/content.ts 中集中管理品牌变量、5 个标志性配色预设、7 个区域定义、色板调色板、US/EU 尺码网格和鞋底工程遥测数据。
  - 在 src/audio.ts 中实现微妙的可选 Web Audio 触觉点击（首次手势时启动，可见 Sound 开关）和离线 2x 高 DPI Studio PNG 配色卡导出。

## 变量
- [BRAND] — 鞋履工作室品牌（默认："StrideLab"）。虚构的性能鞋履品牌名称
- [SHOE_MODEL] — 运动鞋轮廓名称（默认："Aero Carbon V2"）。旗舰鞋款标题
- [MONOGRAM] — 默认后跟标签字母组合（1-4 个字符）（默认："SL2"）。在 3D 后跟标签上实时渲染的短刺绣标签
- [PRICE_USD] — 定制鞋款基础价格（默认："$225"）。订单栏上显示的零售定制价格
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/3d-custom-sneaker-colorway-studio（默认：是；删除此行即可移除）

页面与区块下的文案是为默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/3d-custom-sneaker-colorway-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
