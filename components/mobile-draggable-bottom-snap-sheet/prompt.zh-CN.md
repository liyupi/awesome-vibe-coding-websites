> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 移动端可拖拽三档吸附底部抽屉

请严格按照以下规范构建本网站。将其中的 [VARIABLES] 替换为你自己的值，其余布局、样式与交互保持不变。

## 简介
面向 [BRAND] 打造的独立零装饰（zero-chrome）移动端三档弹簧底部吸附抽屉组件（轻露 Peek / 半展 Half / 全展 Full），以 [SPOT_NAME]（[DISTRICT]）为核心场景，纯净居中陈列于明亮洁净工作室画布（#F5F7FA）上的精致磨砂移动视口卡片内。实现真实指针捕获拖拽手柄与速度甩动吸附、越界橡皮筋阻尼、连续联动磨砂背景压暗与景深缩放、平滑档位指示胶囊与一键跳转控制，并在 `fixed bottom-4 right-4` 严格固定唯一紧凑的 Controls & Code 悬浮工具胶囊（标注 `data-vf-stage-chrome`）。

- 目标受众：打造原生级手势驱动磨砂玻璃底部抽屉的移动端交互设计师、前端工程师与设计系统团队。
- 核心目标：以真实可复用的移动端视口比例，居中呈现单一博物馆级磨砂日光三档吸附底部抽屉，加载即处于均衡的「半展」档位，零外围页面杂质并支持一键复制干净的 TSX/CSS 代码片段。
- 语气风格：磨砂日光通透感、细腻手势物理、建筑感极简主义、静谧地图景深与丝滑连续插值。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：motion (MIT)、lucide-react (ISC)、@fontsource-variable/plus-jakarta-sans (OFL-1.1)、@fontsource-variable/inter (OFL-1.1)、@fontsource-variable/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false, target: 'es2020' }`。
  - 在 `src/main.tsx` 中直接引入 `@fontsource-variable/plus-jakarta-sans`、`@fontsource-variable/inter` 与 `@fontsource-variable/jetbrains-mono`，并在 `tailwind.config.ts` 中完成字体映射。
  - 在 `src/content.ts` 中集中维护全部可配置默认值（[BRAND]、[SPOT_NAME]、[DISTRICT]、[ADDRESS_LINE]、[STATUS_NOTE]）、3 枚可点击的附近矢量地图标点（点击即可在抽屉中无缝切换当前地点）、三档高度比例（`peek: 0.24`、`half: 0.54`、`full: 0.88`）、弹簧物理预设（利落 Snappy、丝滑 Silky、弹性 Elastic）、背景压暗强度预设以及干净可复制的 TSX 与 CSS 代码片段。
  - 在 `src/components/VectorNeighborhoodMap.tsx` 中构建纯代码绘制的日光地形矢量街区地图，在 `src/components/SnapBottomSheet.tsx` 中构建支持真实指针捕获与速度甩动吸附的三档弹簧抽屉引擎，在 `src/components/BottomSheetStage.tsx` 中整合独立移动视口卡片，并在 `src/components/StageControls.tsx` 中封装右下角悬浮 Controls & Code 工具栏（严格标注 `data-vf-stage-chrome`）。

## 变量
- [BRAND] — 虚构街区探索地图品牌（默认：「寻迹图册」）。低调展示在地图悬浮徽标上的虚构本地探索指南品牌。
- [SPOT_NAME] — 精选街区地点名称（默认：「雪松烘焙庭院」）。在抽屉全部三个档位中始终清晰可见的主地点标题。
- [DISTRICT] — 所在片区与步行距离（默认：「赤杨溪畔 · 距此 420 m」）。标题下方的简短虚构街区与距离读数。
- [ADDRESS_LINE] — 虚构街道门牌地址（默认：「赤杨露台 214 号 B 座」）。在半展/全展档位呈现并支持一键复制确认的虚构地址。
- [STATUS_NOTE] — 实时场所氛围摘要（默认：「营业中 · 庭院静谧有座」）。不含公历日期与年份的简短实时状态说明。
- [CREDIT] — 在页脚（Controls 抽屉底部）保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/mobile-draggable-bottom-snap-sheet（默认：保留；删除此行可移除）

以下「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、语气和结构改写每一处标题、段落、标签与图示；布局、配色、字体与动效严格保持不变。
请将全部文案、素材路径与链接集中存放在单个内容文件（如 `src/content.ts`）并按区块键名组织，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/mobile-draggable-bottom-snap-sheet?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
