> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 可控核聚变能源 A 轮科学融资路演文稿

严格按照以下规范构建此网站。将 [VARIABLES] 替换为你自己的内容；其余设计、布局与交互保持一致。

## 简介
为紧凑型高场磁约束核聚变能源初创公司 [BRAND] 打造一套旗舰级 12 页 16:9 机构级 A 轮科学与商业融资演示文稿（Keynote Deck），服务于其在 [ROUND_NAME] 中募集 [TARGET_RAISE] 资金，为 [TARGET_MARKET] 提供全天候 24/7 零碳基荷电力。桌面端（>= 768px）每页在等比缩放的 16:9 影院舞台内完整呈现、无纵向页面滚动并配极简演讲控制条；移动端（< 768px）将全部 12 页呈现为顺滑可触控的竖向滚动卡片流并联动底部导航。全套演讲者快捷键（方向键、Space、Home、End、G 总览网格、N 演讲备注与计时器、F 全屏以及每页一帧的纯净打印导出 PDF）与深度交互式等离子体物理剖面、对数刻度 Q 增益里程碑图及实时 LCOE $/MWh 平价敏感度计算器浑然一体。

- 目标受众：评估核聚变工程成熟度的硬科技气候风投合伙人、主权能源转型基金、大型工业购电方及技术科学尽调委员会。
- 核心目标：以清晰严谨的物理证据展示 [BRAND] 的高场高温超导磁体突破、可验证的磁体工程降险路径及具备电网平价竞争力的电厂经济性，支持投资人在路演现场直接检视反应堆诊断并压测 $/MWh 度电成本。
- 整体调性：科学严谨、光感深邃、机构级克制、精密实验工程感与视觉戏剧张力兼备；单页文字凝练克制，以真实物理常量与量化财务模型为核心说服力。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/sora (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build.sourcemap: false`，确保编译产物可在任意子路径独立运行且不含源码映射。
  - 在 `src/main.tsx` 中本地引入 `@fontsource/sora`（500、600、700）、`@fontsource/plus-jakarta-sans`（400、500、600）与 `@fontsource/ibm-plex-mono`（400、500、600）。
  - 将全部 12 页幻灯片文案、物理数据集、托卡马克热点参数、磁体基准曲线、三重积里程碑节点、LCOE 模型默认值、购电意向分层、路线图验证门控、核心团队履历及每页演讲备注统一保存在单一强类型模块 `src/content.ts` 中。
  - 将激活页索引与 `window.location.hash`（`#/slide/1` 至 `#/slide/12`）保持同步，当 hash 为空或无效时默认定位至第 1 页。
  - 桌面端（>= 768px）将固定逻辑尺寸 1280x720 的 16:9 舞台平滑缩放居中于 52px 底部悬浮控制栏上方，确保零纵向滚动；屏幕视图仅在底部 Presenter HUD 中单点呈现页码与章节标题（页眉右上页码与章节仅在 `@media print` 与移动端卡片顶栏可见）；可选模板署名链接仅低调置于第 12 页页脚，绝不放入底部控制栏。
  - 移动端（< 768px）将全部 12 页呈现为竖向滚动卡片堆叠（16px 水平外留白、16px 卡片纵向间距、12px 圆角 `#090B14` 卡片配 `1px #222A42` 边框，底部为固定 56px 导航栏留足余量且触控目标 >= 44px）。栈内每页交互控件均保持完整可用，滚动时通过 IntersectionObserver 同步更新底部页码，点击上一页/下一页或总览网格卡片平滑滚动至对应页。
  - 在 `src/index.css` 中编写专用 `@media print` 样式表，设定 `@page { size: 16in 9in; margin: 0; }` 与 `print-color-adjust: exact`，隐藏所有演讲者悬浮控制条与弹窗，并通过打印专用视图按 `break-after: page` 顺序输出全部 12 页 16:9 幻灯片。
  - 全面遵循 `prefers-reduced-motion`，在开启减弱动效偏好时立即呈现高细节静态等离子体帧并关闭位移过渡。

## 变量
- [BRAND] — 企业名称（默认：「曦磁聚能」）。贯穿整套路演文稿的虚构紧凑型高场核聚变公司名称。
- [ROUND_NAME] — 融资轮次（默认：「A 轮机构科学融资」）。展示于封面与尾页融资诉求的轮次标签。
- [TARGET_RAISE] — 目标股权融资金额（默认：「$110M」）。与尾页资金用途拆解联动的核心 A 轮募资规模。
- [TARGET_MARKET] — 首要电力消纳市场（默认：「超大规模 AI 算力与重工业电网」）。贯穿全篇的核心零碳基荷电力目标市场。
- [FOUNDER_NAME] — 首席执行官 / 联合创始人（默认：「沈维明博士」）。领导团队页展示的核心创始人兼主讲人姓名。
- [CONTACT_EMAIL] — 投资者关系邮箱（默认：「ir@xici-magnetics.example」）。第 12 页投资者资料室交互条展示的虚构 IR 邮箱。
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/fusion-energy-series-a-scientific-deck 的精致「Template by VibeFather」署名链接（默认：保留；删除此行可移除）。

以下「页面与区块」中的示例文案针对默认值编写。如果你的变量值不同，请按相同篇幅、语气与信息结构改写所有标题、正文、标签与图示内容；布局、配色、字体与动效规范保持不变。
请将全部文案、资源路径与链接集中保存在单一内容文件（例如 `src/content.ts`）中并按区块索引，方便后续在不改动组件代码的前提下快速替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/climate-fusion-energy-series-a-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
