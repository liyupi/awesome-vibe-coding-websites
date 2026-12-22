> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 定制球鞋配色工作室

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的内容，其余细节全部保持不变。

## 简介
为 [BRAND] 打造的交互式 Three.js 3D 性能跑鞋配色定制工作室，首发旗舰鞋款 [SHOE_MODEL]（[PRICE_USD]），并支持鞋跟实时刺绣字母印记「[MONOGRAM]」。置身明亮温润的石灰岩鞋履实验室画布中，以电光荧光黄、深邃靛蓝与红外珊瑚红点亮动感视觉。用户可 360° 环绕欣赏流畅雕塑感的人体工学 3D 跑鞋，直接点击鞋身 7 大独立定制分区（编织鞋面、防泥护边、后跟稳定杯、侧翼支撑笼、中底泡棉、大底纹路、鞋带与鞋舌）套用精选色彩体系与程序化 PBR 材质纹理（工程飞织、磨砂麂皮、抗撕裂尼龙），切换精选专业配色预设，拖拽 0-100% 鞋底工程爆炸视图滑块将鞋面、编织碳纤维推进板、超临界氮气中底与耐磨抓地大底逐层分离，实时查看单鞋重量（g）与前后掌落差参数，触发按需开启的 Web Audio 触感轻响，并离线导出高清 2x 棚拍 PNG 配色大片。

- 目标受众：鞋履 DTC 品牌、运动产品设计师、球鞋共创者以及打造旗舰级 3D 商品定制器的电商团队。
- 核心目标：交付一款极具触感与雕塑美感的 3D 球鞋定制器，具备过目难忘的鞋型工艺、真正的鞋底爆炸结构叙事以及可靠的离线 2x PNG 导出能力。
- 整体调性：动感运动设计实验室——利落、竞技感、画廊级质感、富有触感、零花哨噱头。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/syne (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 目录生成静态文件。无后端、无服务端代码、无外部 API。
- 初始化：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }，确保相对资源在任意子目录正常加载。
  - 在 src/main.tsx 中引入 @fontsource/syne (600, 700)、@fontsource/plus-jakarta-sans (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500)。
  - 配置 WebGLRenderer 启用 antialias: true、preserveDrawingBuffer: true、PCFSoftShadowMap、ACESFilmicToneMapping，并在 WebGL 不可用时提供利落的 Canvas2D 侧面轮廓降级视图——确保控制台零报错。
  - 在 src/sneakerGeometry.ts 中雕塑结构连贯、比例逼真的程序化 3D 跑鞋网格（滚动弧度流线中底、倒角华夫大底防滑齿、嵌于中底夹层的弧形模压编织碳板、流畅雕塑鞋头/鞋口/鞋舌、环绕式防泥护边、带实时 CanvasTexture 刺绣印记的空气动力学后跟稳定杯、侧翼骨架支撑笼以及带金属绳头的交叉圆鞋带），并配程序化飞织、麂皮、碳纤维斜纹与微粒泡棉凹凸 CanvasTexture。
  - 在 src/content.ts 中集中管理品牌变量、5 套标志性配色预设、7 大定制分区定义、色卡面板、US/EU 尺码表与中底工程遥测参数。
  - 在 src/audio.ts 中实现克制的按需 Web Audio 触感点击音效（首次交互启动，顶栏可见音效开关）及离线 2x 高 DPI 影棚 PNG 配色卡导出。

## 变量
- [BRAND] — 鞋履工作室品牌名（默认：「步迹实验室」）。虚构的性能运动鞋品牌名称
- [SHOE_MODEL] — 球鞋鞋型型号名（默认：「疾风碳板 V2」）。旗舰跑鞋型号名称
- [MONOGRAM] — 默认后跟提环印记（1-4 字符）（默认：「SL2」）。实时渲染在 3D 后跟提环上的简短刺绣文字
- [PRICE_USD] — 定制单双起售价（默认：「$225」）。显示在底部下单条的零售定制价格
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/3d-custom-sneaker-colorway-studio 的小号「Template by VibeFather」链接（默认：是；删除此行即可移除）

「页面与区块」中的文案基于默认值编写。如果你的变量值不同，请按相同长度、调性与结构重写每一处标题、段落、标签和图片描述。布局、色彩、字体与动效保持原规范。
将所有文案、图片路径和链接集中在同一个内容文件（例如 `src/content.ts`）中并按区块索引，方便后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-custom-sneaker-colorway-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
