> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 滚动驱动 3D 声学耳机旗舰发布站

请严格按照下方规范构建本网站。将文中的 [VARIABLES] 替换为你自己的数值，其余设计、交互与工程细节保持不变。

## 简介
为声学硬件工作室 [BRAND] 打造的旗舰级滚动驱动工业硬件发布网站，用于推出原创空间声学耳机系统 [PRODUCT_NAME]——采用多面倒角一体化声学腔体与阳极氧化钛合金滑盖充电仓。整站融合清透雾面日光首屏、深空消声炭黑粘性 Three.js 3D 爆炸解剖视图、纯代码 Web Audio API 实时主动降噪实验室、交互式频响曲线探索仪、实时 PBR 材质配色切换台、工程参数矩阵，以及右侧滑出式预订配置抽屉。

- 目标受众：挑剔的声学发烧友、工业设计爱好者、音频工程师，以及关注精密穿戴声学设备的硬件尝鲜用户。
- 核心目标：通过滚动驱动 3D 结构叙事与可亲耳试听的声学模拟直观展示内部工程实力，引导访客完成配色定制并提交本地预订登记。
- 语气风格：克制、笃定、精密工程化的工业极简主义，呈现透明可信的声学遥测数据，杜绝浮夸营销空话。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`，确保所有打包资源均使用相对路径稳定加载且不输出源码映射。
  - 在 `src/main.tsx` 中直接引入 `@fontsource/space-grotesk`（500、600、700）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500），并在 `tailwind.config.js` 中分别映射到 `font-display`、`font-sans` 与 `font-mono`。
  - 严禁对 `html`、`body`、`#root` 或任何包裹 `position: sticky` 容器的祖先节点设置 `overflow: hidden` 或 `overflow-x: hidden`；仅在最外层页面壳体使用 `overflow-x: clip`，确保粘性 3D 爆炸解剖视口在桌面端与移动端整个滚动区间内始终稳定固定。
  - 将所有页面文案、配色材质、声学预设、章节注释、工程参数与预订选项集中管理在由模板变量派生的单一强类型模块 `src/content.ts` 中。
  - 使用 `three/examples/jsm/environments/RoomEnvironment.js` 与 `PMREMGenerator` 在本地程序化合成 Three.js 棚拍高光环境贴图，零外部 HDRI 请求即可呈现细腻金属 PBR 反射；仅在 WebGL 上下文创建抛出异常时提供清晰的可交互 SVG 工程剖面回退视图。
  - 在 `src/audio/ancEngine.ts` 中严格使用程序化振荡器、噪声缓冲区与 `BiquadFilter` 构建全部 Web Audio API 声景（地铁通勤、烘焙咖啡馆、消声静室），仅在用户主动点击后初始化 `AudioContext`，同时页面加载即在实时预览模式下驱动波形与频谱画布动画。
  - 全局响应 `prefers-reduced-motion`，在滚动动画、持续 3D 旋转与画布波形动效中提供清爽降级，同时保证所有交互开关、章节跳转、滑块与配色预览保持完整可用。

## 变量
- [BRAND] — 声学硬件品牌名（默认值：「声境工坊」）。用于导航栏、首屏徽章与全站文案的虚构声学硬件工作室名称。
- [PRODUCT_NAME] — 旗舰耳机型号（默认值：「声境一号」）。用于主标题、参数表与预订抽屉的简短产品代号。
- [TAGLINE] — 首屏工程副标题（默认值：「五级钛合金切削声学架构，为纯粹空间解析而生。」）。主标题下方简洁的一句话技术定位。
- [PRICE] — 预售定价（默认值：「¥2,499」）。展示在行动按钮与预订抽屉中的单套零售价格。
- [HEADQUARTERS] — 工作室地址（默认值：「上海市静安区精密声学路 418 号」）。展示在工业风格页脚中的虚构工作室街道地址。
- [CREDIT] — 在页脚保留一行小号「Template by VibeFather」署名链接并指向 https://vibefather.ai/t/scroll-driven-acoustic-earbuds-launch（默认：开启；删除本行即可移除）

下方「页面与区块」中的示例文案按默认值撰写。若你修改了变量值，请同步改写每一处标题、段落、标签与图示说明，保持同等篇幅、语气与信息结构；版式、配色、字体与动效规范维持不变。
请将全部文案、素材路径与链接集中存放在单个内容文件（如 `src/content.ts`）中并按区块索引，便于后续替换内容而无需改动组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/scroll-driven-acoustic-earbuds-launch?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
