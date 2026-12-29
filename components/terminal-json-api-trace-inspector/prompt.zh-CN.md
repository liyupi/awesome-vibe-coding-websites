> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 终端 JSON 与 API 链路检视器

请严格按照下方规范构建此网站。将其中的 [VARIABLES] 替换为你自己的内容，其余视觉、布局与交互规范保持不变。

## 简介
这是一个纯净舞台独立开发者 UI 组件，在深邃黑曜石（#05080D）的 100dvh 控制台画布正中央独立呈现 [BRAND] 的高质感可折叠 JSON 载荷与 API 链路追踪树检视器，零常驻顶部导航栏、侧边栏、营销段落或页脚：首屏即预加载一套高度拟真的虚构边缘 API 链路载荷（路由 [ENDPOINT_PATH]，链路标识 [TRACE_ID]，边缘节点 [EDGE_REGION]）并精准默认展开两层结构，具备平滑弹簧高度折叠/展开嵌套节点、清晰语义化语法高亮（字符串、数字、布尔值、null 与 HTTP 方法/状态徽章）、带实时命中计数的即时筛选与子串高亮输入框、悬停/聚焦行即显的一键复制 JSONPath 胶囊、行内毫秒级瀑布流耗时条、可选手势门控 Web Audio 机械轻响，以及右下角唯一一枚默认收起的极简悬浮胶囊（Controls | Code，16px 边角留白，高度 <= 40px，严格包裹于 data-vf-stage-chrome 容器内），用于展开皮肤/预设/弹簧参数控制面板与一键 Copy TSX 代码抽屉。

- 受众：[AUDIENCE]，用于打造 React 19 与 Tailwind CSS 4 开发者控制台、API 载荷检视器、边缘可观测性工具与高质感暗色技术界面。
- 目标：在首屏呈现锐利纯净的深黑曜石（#05080D）极简舞台，让开发者打开页面即可直观检视结构清晰、语法高亮且默认展开两层的边缘 API 链路树与行内毫秒耗时条，流畅体验弹簧节点折叠、实时过滤高亮、悬停复制精确 JSONPath 胶囊，并从右下角收起的代码抽屉一键复制 100% 独立解耦的 React TSX 模块。
- 语气：精密外科手术般利落、极具触感、暗夜终端通透感——犹如一台精密硬件逻辑分析仪凝练为深蓝黑曜石玻璃与锐利等宽墨迹。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC), @fontsource/jetbrains-mono (OFL-1.1), @fontsource/ibm-plex-sans (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中配置 base: './'、@tailwindcss/vite 插件与 build.sourcemap: false，确保静态资源使用相对路径解析且零 source map。
  - 在 src/main.tsx 中引入自托管字体 @fontsource/jetbrains-mono (400, 500, 600) 与 @fontsource/ibm-plex-sans (400, 500, 600)；严禁在 index.html 中添加任何 CDN 字体链接。
  - 将应用清晰拆分为独立组件模块与舞台边角外框：src/content.ts、src/types/traceTree.ts、src/lib/finishes.ts、src/lib/treeFilter.ts、src/lib/springHeight.ts、src/lib/soundEngine.ts、src/lib/exportTsx.ts、src/hooks/useReducedMotion.ts、src/components/StatusPill.tsx、src/components/SpanBar.tsx、src/components/JsonTreeNode.tsx、src/components/TerminalJsonInspector.tsx、src/components/StageCornerChrome.tsx、src/components/ControlsPopover.tsx、src/components/CodeDrawer.tsx、src/App.tsx、src/main.tsx 与 src/index.css。
  - 保持 src/components/TerminalJsonInspector.tsx（连同 JsonTreeNode、SpanBar、StatusPill、treeFilter、springHeight，并在 exportTsx.ts 中整合）与演示边角外框（StageCornerChrome、ControlsPopover、CodeDrawer）100% 解耦，使 Copy TSX 导出可直接落地的独立 React 19 + Tailwind CSS 4 模块。
  - 关键要求：务必使用带有精确 HTML 属性 data-vf-stage-chrome 的外层容器包裹右下角悬浮 Controls | Code 边角控件（fixed bottom-4 right-4，16px 边角留白），以确保卡片缩略图与预览视频录制时自动隐藏边角控件，同时在实时交互演示中保持 100% 可用。
  - 在 src/index.css 中通过根节点单一 [data-finish] 属性将全部 4 款控制台工作室皮肤（deep-obsidian、midnight-slate、phosphor-crt、daylight-console）绑定至 CSS 自定义变量，并严格默认启用 deep-obsidian（#05080D）。
  - 在 src/lib/springHeight.ts 中构建平滑弹簧高度容器（或由可配置刚度 Stiffness 与阻尼 Damping 驱动的 requestAnimationFrame 弹簧高度插值器），使任意嵌套 JSON 对象或数组展开/折叠时平滑过渡垂直高度、箭头旋转（0deg <-> 90deg）与子节点不透明度，且不裁切溢出内容或不引起滚动跳动；在 prefers-reduced-motion 环境下优雅降级为利落的 90ms 直接过渡。
  - 在 src/lib/treeFilter.ts 中实现纯函数递归树过滤与 JSONPath 生成：为每个节点计算规范 JSONPath（如 $.routing.edge_pop、$.spans[1].duration_ms），按属性名、原始值或 JSONPath 子串实时过滤分支，检索激活时自动展开命中节点的祖先分支，以亮琥珀色高亮匹配文本片段，并实时计算命中总数。
  - 在 src/components/SpanBar.tsx 中根据每个链路阶段的 startOffsetMs 与 durationMs 相对于总耗时 totalDurationMs（默认 42.8 ms）计算按比例排布的行内毫秒瀑布流耗时条，在各行整齐右对齐呈现轨道、着色耗时条与等宽毫秒数值。
  - 在 src/lib/soundEngine.ts 中纯代码合成轻盈的手势门控 Web Audio 机械按键轻响与柔和复制确认提示音（零外部音频文件，仅在首次指针或键盘交互后初始化，可在 Controls 中开关）。
  - 在 src/index.css 中通过 @media (hover: none), (pointer: coarse) 规则在触屏设备上隐藏快捷键提示徽章（如「/」与「Esc」等 .kbd-hint 元素）。
  - 严禁在虚构链路载荷或界面任何位置出现公历日期、含年份的 ISO 时间戳或版权年份——统一改用单调递增耗时与周期字段（total_ms、offset_ms、ttl_sec、retry_after_sec）。

## 变量
- [BRAND] — 控制台 / 平台名称（默认："隼翼边缘"）。用于页面标题与导出 TSX 头部注释的虚构边缘计算或 API 平台名称。
- [ENDPOINT_PATH] — 示例 API 路由路径（默认："/v2/edge/dispatch"）。展示在检视器顶部栏中的虚构 REST 或 RPC 接口路由。
- [TRACE_ID] — 示例链路追踪标识（默认："trc_9f4c82b1e0a7"）。展示在链路顶栏与根载荷中的虚构字母数字请求追踪 ID。
- [EDGE_REGION] — 边缘节点区域编码（默认："sjc-edge-02"）。嵌入默认路由节点中的虚构边缘 PoP 节点标识。
- [AUDIENCE] — 目标开发者受众（默认："后端工程师与开发者工具团队"）。用于简介中的目标受众描述。
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/terminal-json-api-trace-inspector 的小型 "Template by VibeFather" 署名链接（默认：yes；删除此行即可移除）

下方「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、语气与结构改写所有标题、文案、标签与示例数据；布局、色彩、字体与动效保持原规范不变。
请将全部文案、路径与配置集中存放在单一内容文件中（例如 `src/content.ts`），按区块组织键值，便于后续替换内容而无需修改组件逻辑。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/terminal-json-api-trace-inspector?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
