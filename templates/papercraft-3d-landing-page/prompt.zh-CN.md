> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 纸艺 3D 落地页

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的内容，其余细节全部保持不变。

## 简介
为 [BRAND]（[PRODUCT]）打造的单页落地页。整张页面是一个渲染在 HTML 后方的 WebGL 折纸世界：全视口画布呈现一座剪纸立体模型，而页面各个区块则像纸质物件一样覆盖其上随滚动推进。首屏是处于黄金时刻的折纸山坡小镇 [TOWN]，第一帧便色彩饱满。页面加载时，一张平铺的信纸会自行折叠成纸飞机并载上 [CARGO]；随后的滚动会驱动纸飞机沿着一条连贯航线飞越五个站点（层叠丘陵、河流、集市广场、海岸、灯塔），每个站点对应一个内容区块：运作方式、邮票与信纸、定价方案、会员来信示例、注册表单。这段滚动旅程同时也完整跨越了一整天：天空从黄金时刻过渡到夜晚与日出，最终回到黄金时刻，让访客亲眼见证一封信恰好花上一整天抵达。请将每一帧都打磨得如同一张成品海报，在任意位置暂停都经得起细看。

- 受众：[AUDIENCE]。他们会在几秒钟内判断这只是一个玩具还是真正可用的产品，因此场景必须足够迷人，同时各区块仍要直接回答最朴素的问题：它是什么、怎么运作、如何收费、怎样开始。
- 目标：引导访客抵达灯塔处的注册表单并点击 [PRIMARY_CTA]。同一按钮也位于首屏与顶栏，点击后会平滑滚动至该表单。
- 语气：温暖、从容、具体。短句为主，用词朴实，带着一点关于等待的冷幽默。绝不刻意卖萌，也不讲技术黑话：不要提及 3D、着色器或页面的制作方式。

## 技术栈
- 框架：Vite 5 + 原生 TypeScript
- 样式：原生 CSS、CSS 自定义属性
- 依赖库：three 0.187（WebGL 渲染器、自定义 ShaderMaterial、来自 three/addons 的 BufferGeometryUtils）（MIT）、gsap 3.15 及 ScrollTrigger 插件（Standard no-charge GSAP license，免费且允许商用）、lucide（图标）（ISC）、@fontsource-variable/fraunces（OFL-1.1）、@fontsource-variable/figtree（OFL-1.1）、@fontsource-variable/caveat（OFL-1.1）、vite 5.4 与 typescript 5.6（仅开发环境）（MIT / Apache-2.0）
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - package.json 脚本：`dev = vite`，`build = vite build`，`preview = vite preview`。vite.config.ts 将 `base` 设为 `'./'`，`build.sourcemap` 设为 `false`，`build.target` 设为 `es2020`。
  - 文件结构：index.html（包含所有区块的 HTML 标记以及内联首屏海报 SVG）、src/main.ts、src/content.ts（基于变量生成的全部文案、站点名称、价格、邮票与示例信件）、src/styles.css、src/scene/（stage.ts、paperMaterial.ts、使用 ?raw 导入的 shaders/paper.vert.glsl 与 paper.frag.glsl、shapes.ts、plane.ts、path.ts、sky.ts、stops/town.ts、hills.ts、river.ts、square.ts、cove.ts、light.ts）、src/ui/（header.ts、panels.ts、stamps.ts、pricing.ts、signup.ts、sound.ts、posters.ts）。
  - 字体：在 main.ts 中导入 `'@fontsource-variable/fraunces/full.css'` 与 `'@fontsource-variable/fraunces/full-italic.css'`（包含 opsz、SOFT 与 WONK 轴）、`'@fontsource-variable/figtree'` 以及 `'@fontsource-variable/caveat'`。CSS 字体族名称为 `'Fraunces Variable'`、`'Figtree Variable'` 与 `'Caveat Variable'`。
  - 将五种核心色与六种辅助色以 CSS 自定义属性定义在 `:root` 中，并在 src/scene/palette.ts 中导出相同的十六进制色值；3D 场景与 HTML 仅从这两处读取配色。
  - 渲染器：`new WebGLRenderer({ antialias: true, alpha: false, powerPreference: 'high-performance' })`，`outputColorSpace` 设为 `SRGBColorSpace`，`toneMapping` 设为 `NoToneMapping`，关闭阴影贴图（shadow maps），不使用后处理（post-processing）。纸张片元着色器末尾包含 `colorspace_fragment`，确保满光照射下的纸片渲染色值与原十六进制色值误差在 4% 以内。
  - 通过 `gsap.registerPlugin` 注册一次 ScrollTrigger，并调用 `ScrollTrigger.config({ ignoreMobileResize: true })`。滚动保持浏览器原生：不引入平滑滚动库，不做 pin 固定，不使用会阻止默认行为的 wheel 或 touch 监听器。
  - 所有散布细节（树木位置、星辰坐标、邮票倾角、纹理偏移）均由同一个带种子的伪随机数生成器（mulberry32，种子 6401）生成，确保每次构建与每次刷新呈现完全一致。
  - 所有地貌轮廓均在 src/scene/shapes.ts 中以二维点数组一次性定义。3D 图层将其转换为 THREE.Shape 与 ShapeGeometry；src/ui/posters.ts 则用同一套点数组生成静态回退用的内联 SVG。同一站点内同一深度的平面纸片合并为带顶点色的单一几何体，使每个图层只需一次绘制调用（draw call）。
  - 图标：仅从 lucide 包中导入「素材」一节列出的图标，并以 `stroke-width` 1.75 的内联 SVG 渲染；若所安装版本的 createIcons API 有差异，可直接从包内复制对应图标的 SVG 标记。
  - 在项目根目录编写 ASSETS.md，列出三个字体包、lucide、three 与 gsap 的来源 URL、作者与许可证，并注明所有图像、邮票、海报与音效均由代码绘制或合成。

## 变量
- [BRAND] — 品牌名称（默认：「折日信箱」）。虚构的产品名称；用于顶栏文字标识、首屏与页脚。
- [PRODUCT] — 产品定位（默认：「一款每封信都需要一天才能送达的慢邮笔友应用」）。用于补全「[BRAND] 是……」的从句。
- [AUDIENCE] — 目标受众（默认：「怀念在信箱里拆开一封真正来信的人」）。用于补全首屏眉标中的「致……」句式。
- [CARGO] — 纸飞机承载物（默认：「一封信」）。从首屏一路飞往终点的物件，在纸飞机背部绘制为一枚小小的陶土色纸包。
- [TOWN] — 折纸小镇名称（默认：「云雀谷」）。首屏小镇的虚构地名，不可使用真实地名。
- [PRIMARY_CTA] — 主按钮文案（默认：「认领你的信箱」）。简短动词短语，用于顶栏、首屏与注册表单。
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/papercraft-3d-landing-page 的小号「Template by VibeFather」链接（默认：保留；删除本行即可移除）

「页面与区块」中的文案均按默认值编写。如果你替换了变量值，请同步改写所有标题、段落、标签与画面说明——保持相近篇幅、语气与结构。布局、配色、排版与动效均严格按规范保留。
请将全部文案、图片路径与链接集中放在单一内容文件（例如 `src/content.ts`）中并按区块索引，方便后续替换内容而无需修改组件。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/papercraft-3d-landing-page?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
