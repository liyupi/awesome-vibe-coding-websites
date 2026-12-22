> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 展位配置器

请严格按照以下说明构建本网站。将 `[VARIABLES]` 替换为你自己的内容，其余部分保持不变。

## 简介
一款面向 [BRAND] 的参数化 Three.js 3D 展会展位与贸易展台设计器，用于为位于 [CITY] 的参展商 [EXHIBITOR_NAME]（“ [WALL_TAGLINE] ”）规划模块化展台。场景置身于自然采光的建筑感会展大厅，点缀国际钴蓝、信号珊瑚红与温暖天然橡木格栅；用户可自由切换展位占地规格（3x3m 标准单面、6x3m 线性连排、6x6m 独立岛型、4x4m 转角双面），开关 7 大模块化 3D 展位构件（背光品牌形象墙、接待演示台、顶部吊装桁架、双联 4K 演示立屏、洽谈休憩沙发舱、发光产品展示台、建筑原木格栅墙），直接在发光 3D 拉膜灯箱墙上实时编辑参展商主标与副标，更换地面材质与品牌强调色，切换展馆漫射环境光与戏剧聚光灯照明，开启米制尺寸标注与观众动线视线指示，实时审阅分项搭建/租赁预算与电力负荷（kW），并支持离线导出 2400x1350 分辨率的 3D 效果图 + 2D 俯视平面图与物料清单（BOM）PNG 规格单。

- 目标受众：会展营销负责人、筹备行业展会的 B2B SaaS 与硬件初创企业、展览搭建制作工作室以及空间建筑设计师。
- 核心目标：打造一款一眼清晰、精工细作的 3D 展位规划工作室，融合真实空间尺度计算、即时预算/电力透明度以及切实可用的离线规格单导出能力。
- 整体调性：建筑级严谨精度、瑞士展陈清晰秩序、温暖触感材质、高管汇报就绪质感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build: { sourcemap: false }`，确保相对路径资源在任意子路径下稳定加载。
  - 在 `src/main.tsx` 中引入 `@fontsource/space-grotesk`（500、600、700）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500）。
  - 初始化 `WebGLRenderer` 时开启 `antialias: true`、`preserveDrawingBuffer: true`、`PCFSoftShadowMap`、`ACESFilmicToneMapping`，并在 WebGL 不可用时提供清晰的 Canvas2D 平面图降级视图——保持零控制台报错。
  - 通过实时动态更新的 `CanvasTexture` 渲染背光拉膜品牌墙画面与顶部吊装桁架标识，内容随 [EXHIBITOR_NAME]、[WALL_TAGLINE] 与所选品牌强调色即时重绘。
  - 在 `src/content.ts` 中集中管理品牌变量、展位占地预设（3x3m、6x3m、6x6m、4x4m）、模块化构件报价与 kW 功率参数、地面材质预设及相机视角。
  - 实现离线 2400x1350 PNG 规格单导出，合成捕获的 3D 展位透视图、带米制网格与通道净宽箭头的矢量 2D 俯视平面图、电力 kW 汇总表以及分项 BOM 报价清单。

## 变量
- [BRAND] — 展位工作室平台名称（默认：“展构坊”）。虚构的会展配置平台名称
- [EXHIBITOR_NAME] — 3D 灯箱墙参展商品牌主标题（默认：“森维智造实验室”）。实时渲染在 3D 背光墙上的醒目品牌标识
- [WALL_TAGLINE] — 展位形象墙副标题（默认：“新一代空间机器人 · 412 号展位”）。渲染在 3D 灯箱墙上的简短副文案
- [CITY] — 展会搭建所在城市（默认：“法兰克福”）。展示于导出平面规格单上的城市署名
- [CREDIT] — 在页脚保留一处小巧的“Template by VibeFather”链接指向 https://vibefather.ai/t/3d-exhibition-booth-configurator（默认：保留；删除本行即可移除）

下方「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请按相同的字数篇幅、语调与结构改写所有标题、段落、标签与画面文案。布局、配色、字体与动效保持不变。
请将所有文案、图片路径与链接集中保存在单个内容文件（例如 `src/content.ts`）中并按区块索引，以便后续替换内容时无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-exhibition-booth-configurator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
