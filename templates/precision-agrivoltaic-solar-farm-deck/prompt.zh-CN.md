> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 精准农业光伏太阳能农场演示文稿

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值，其余部分保持不变。

## 简介
一款视口锁定的 16:9 交互式农业光伏气候基础设施路演演示文稿（[BRAND]，土地效率「[LAND_EFF]」，节水率「[WATER_SAVE]」，支架净空「[CANOPY_HEIGHT]」，目标融资额「[FUND_TARGET]」）。将沐浴阳光的植物石灰岩页与深橄榄树冠页相结合，内置交互式太阳倾角微气候 SVG 图示与实时单公顷双重收益计算器。

- 受众：投资双用途可再生能源的气候基础设施基金、农业土地信托机构、公用事业购电协议（PPA）买方及家族办公室。
- 目标：证明高架双面光伏顶棚能够在为高附加值经济作物抵御极端热浪与干旱的同时，成倍提升每公顷农田的综合收益。
- 调性：植物学瑞士工程专著——沐浴阳光的温润石灰岩纸面、深橄榄果园树冠章节页、光伏琥珀金光线与节水青蓝遥测数据。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 务必在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保 `dist/index.html` 加载相对路径 `./assets/...` 脚本与样式表（绝不使用绝对路径 `/assets/...`）。
  - 在 `src/main.tsx` 中导入 `@fontsource/cormorant-garamond`（500、600、700）、`@fontsource/plus-jakarta-sans`（400、500、600、700）及 `@fontsource/jetbrains-mono`（400、500、600）。
  - 构建一套在 1440x900 桌面端视口锁定的 16:9 演示引擎（零裁切、无内部滚动条），并在 390x844 移动端自适应为纵向堆叠演示卡片；支持 `ArrowLeft`/`ArrowRight`、`Space`、`G`（9 页总览网格）、`N`（演讲者备注抽屉）、`F`（全屏）及可点击的进度节点。
  - 全部工程示意图均采用确定性精密 SVG 绘制：交互式太阳高度角与双面光伏跟踪支架微气候剖面图、每公顷双重收益经济性图表、4.2m 拖拉机净空立面图与季节性降温曲线。

## 变量
- [BRAND] — 农业光伏开发商名称（默认：「曦林农光」）。虚构的太阳能与农业基础设施品牌
- [LAND_EFF] — 土地综合产出指标（默认：「164% 土地当量比」）。作物与发电叠加产出增幅
- [WATER_SAVE] — 灌溉蒸发减少幅度（默认：「灌溉用水 -28%」）。微气候保水节水指标
- [CANOPY_HEIGHT] — 高架光伏结构净空高度（默认：「4.2 m 农机净空」）。满足全尺寸农业机械通行需求
- [FUND_TARGET] — 融资目标标签（默认：「4200 万美元项目股权融资」）。展示于收尾银团路演页
- [CREDIT] — 在页脚保留一个低调的「Template by VibeFather」链接，指向 https://vibefather.ai/t/precision-agrivoltaic-solar-farm-deck（默认：是；删除此行即可移除）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步重写所有标题、段落、标签与配图，保持相同的篇幅、语气与结构。布局、配色、字体与动效保持不变。
请将所有文案、图片路径与链接集中存放在单个内容文件中（例如 `src/content.ts`），按区块键名索引，方便日后直接替换内容而无需改动组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/precision-agrivoltaic-solar-farm-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
