> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 品牌 Logo 动态演绎工作室

请严格按照以下说明构建此网站。仅替换其中的 [VARIABLES] 为你自己的内容，其余部分保持不变。

## 简介
为 [STUDIO_NAME] 打造一座极致考究的品牌 Logo 动态演绎工作室，默认预载虚构旗舰品牌标识「[DEMO_BRAND]」（「[DEMO_TAGLINE]」、「[STING_COUNT]」）。整体视觉呈现瑞士暗房级品牌动效套件质感（`#0B0C10` 深哑光黑曜石、`#15171E` 控制台面、流光香槟银金 `#E2C98F` 与纯白高光）：(1) **60fps Canvas2D 上的 8 套标志性广播级 Logo 揭示引擎** — `光学镜头扫光`（变形宽银幕金白光晕划过哑光金属暗面，勾勒出徽标与宽字距字标）、`液态墨韵擦除`（有机高对比度流体元球/波浪遮罩揭晓利落编辑排版）、`瑞士动态网格`（建筑级细线交汇、精准吸附边界框并滑入徽标与字标）、`3D 金属立体挤出`（多层伪 3D 旋转金属徽标收平落位并掠过锐利镜面边缘高光）、`机场机械翻牌`（触感机械翻页字牌高速翻转后精准锁定品牌名称）、`广播故障锁定`（RGB 色差通道分离、扫描切片与紧致磁吸定格）、`几何折纸展开`（多面三角多边形平面逐层展开构筑徽标），以及 `精密矢量描边`（动态细线蓝图描摹徽标轮廓后注入流光墨色填充）；(2) **实时品牌识别自定义器** — 支持编辑品牌字标、标语、字距微调，从 **12 款原创几何矢量徽标**（罗盘星、莫比乌斯缎带、棱镜光圈、建筑拱门、轨道星环、独石立方、浪峰纹、六边形核心、地平线朝阳、动感斜杠、菱形网格、声学音叉）中任选，或直接上传本地 PNG/SVG 徽标清晰渲染至画布，并内置 5 套精选品牌套件（`隼影光学`、`索利斯建筑`、`维克托实验室`、`奥蕾莉亚工坊`、`诺登声学`）；(3) **5 种影棚材质底面**（`黑曜石玻璃`、`瑞士雪花石膏`、`深邃钴蓝`、`暖调香槟`、`透明网格 / 绿幕抠像` 方便剪辑软件后期合成！）；(4) **程序化 Web Audio 声音标识合成器** — 5 套原创声音片头（`谐波玻璃绽放`、`影院低频重击`、`暖调合成三和弦`、`触感机械清脆击键`、`锐利光学微闪`），自动对齐视觉定格锁死时刻达到声画巅峰；(5) **交互式 3s–8s 动效时间轴与 16:9 / 1:1 / 9:16 比例重构** — 毫秒级拖拽预览每一帧画面，查看「引入 / 揭示 / 定格 / 停留」阶段标记，一键切换循环播放；(6) **真实离线导出** — 支持真实 `MediaRecorder` `.webm` 视频导出（画面 + 声音标识同步合成！）、2x 高 DPI 定格帧 `.png` 导出，以及 JSON 演绎预设导出。

- 受众：品牌设计师、初创公司创始人、视频创作者、创意代理商与后期剪辑师。
- 目标：让任何人都能在 30 秒内打造并导出广播级质感、兼具震撼光学表现与定制声音标识的动态品牌片头。
- 调性：高工艺广播级视觉识别工作室：手术级光学精准度、从容负空间与不容置疑的奢华成片质感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/syne (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包引入 @fontsource/syne (600, 700, 800)、@fontsource/inter (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500)。
  - 规划 14+ 个模块化 TypeScript 文件，分布于 src/motion/（emblems.ts 在 Canvas2D 上绘制且支持描边进度的 12 款锐利程序化矢量徽标、reveals.ts 全部 8 套多阶段广播级编排渲染器、surfaces.ts 含微粒质感与绿幕/透明网格在内的 5 种影棚底面、stingEngine.ts 60fps 高 DPI 播放与画幅比例管理器）、src/audio/（sonicLogo.ts 基于 Web Audio 与 MediaStreamDestination 的 5 套程序化声音标识）、src/presets/（brandKits.ts 5 套完整原创品牌套件）、src/exporters/（webmExporter.ts），以及 src/components/（TopBar.tsx、StingStage.tsx、BrandInspector.tsx、RevealGrid.tsx、StingTimeline.tsx、ExportModal.tsx）。
  - 打开页面即预定位至标志性的定格高潮帧（5.0s 中的 t=2.85s），此时徽标与字标在深黑曜石玻璃上闪烁着锐利的变形镜头扫光，确保首屏截图过目难忘！
  - 在 Playwright 的 1440x900、1920x1080 与 390x844 移动端视口下验证全部 8 种揭示引擎、12 款徽标、自定义图片上传、全部 5 种底面、16:9/1:1/9:16 比例模式、声音标识触发及导出弹窗。

## 变量
- [STUDIO_NAME] — 工作室品牌名（默认：「瞬徽实验室」）。虚构 Logo 动态演绎工作室名称
- [DEMO_BRAND] — 默认 Logo 字标（默认：「KESTREL 隼影」）。画布中展示的虚构品牌名称
- [DEMO_TAGLINE] — 默认 Logo 标语（默认：「精密光学仪器」）。字标下方简短副标
- [STING_COUNT] — 动效编排徽章（默认：「8 套广播级揭示 · 3–8s」）。揭示方案数量概览
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/brand-logo-motion-sting-studio 的小号「Template by VibeFather」链接（默认：是；删除本行即可移除）

下方「页面与区块」中的文案均针对默认值编写。如果你的变量值不同，请按相同字数、调性与结构改写每一处标题、段落、标签与图像。布局、配色、字体与动效保持不变。
请将所有文案、图片路径与链接集中保存在单个内容文件（例如 `src/content.ts`）中并按区块索引，以便日后无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/brand-logo-motion-sting-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
