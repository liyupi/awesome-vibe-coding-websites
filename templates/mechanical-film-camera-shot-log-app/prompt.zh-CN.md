> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 机械胶片相机拍摄日志应用

严格按照以下规范构建本网站。请将方括号内的 `[VARIABLES]` 替换为你自己的内容，其余所有布局、配色、字体与交互细节保持不变。

## 简介
为 [PHOTOGRAPHER] 打造一款名为 [BRAND] 的零边框、移动优先触感 PWA 模拟胶片摄影日志应用：支持追踪装填在 [PRIMARY_BODY] 等纯机械机身中的 35mm 与 120 胶卷，逐帧记录光圈、快门速度、焦段、曝光补偿（EV）、光线场景标签以及面向 [HOME_LAB] 的迫冲/减冲冲洗说明，并支持离线在浏览器内直接导出高分辨率可打印接触印相表（Contact Sheet）PNG。

- 目标用户：35mm 与中画幅胶片摄影师、暗房冲印爱好者，以及希望自定义并离线运行硬件质感 PWA 工具的独立创意开发者。
- 核心目标：让摄影师在三秒内以机械刻度般的精准手感记录每一格曝光参数，无后端管理拍摄中与待冲洗胶卷，在虚拟放大镜下审片，并在浏览器内离线导出清晰可打印的接触印相表。
- 视觉与文案气质：强触感、精密、暗房沉静、仪表级工艺，温润的模拟胶片质感而非浮夸复古做旧。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/barlow-condensed (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)
- 构建命令：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build.sourcemap: false`，确保静态资源在任意子路径下正常加载且不输出 source map。
  - 在 `src/main.tsx` 中引入自托管字体 `@fontsource/barlow-condensed`（字重 500、600、700）、`@fontsource/dm-sans`（字重 400、500、600、700）与 `@fontsource/ibm-plex-mono`（字重 400、500、600），并映射为 Tailwind 的 `display`、`sans`、`mono` 字体家族。
  - 将全部默认胶卷、机械机身、原创合成胶卷型号、预置已拍帧数据、光线标签与品牌文案集中存放在 `src/content.ts` 中，替换变量即可统一更新全站。
  - 在 `src/storageAdapter.ts` 中封装所有 `localStorage` 持久化逻辑与离线导出元数据，存储命名空间基于 [BRAND] 派生。
  - 在 `src/soundEngine.ts` 中纯代码通过 Web Audio API 合成拨盘定位棘轮声、布帘快门释放声、过片扳手棘轮声与选片标记轻响（仅在首次用户交互后惰性初始化，严禁外部音频文件）。
  - 在 `src/contactSheetExporter.ts` 中使用 HTML5 Canvas 2D 实现离线高 DPI 接触印相表 PNG 渲染，仅使用代码绘制的矢量几何与本地自托管字体，确保画布导出绝不跨域污染。
  - 使用 React Hash 路由（`window.location.hash` 对应 `#/`、`#/rolls`、`#/contact-sheet`、`#/stocks`），保证每个视图都能在静态 `index.html` 下顺畅切换，默认加载记拍工作台。

## 变量
- [BRAND] — 应用名称（默认：「银盐记」）。镌刻在侧边导轨顶部、移动端顶栏与接触印相表眉头的品牌标识
- [PHOTOGRAPHER] — 摄影师姓名（默认：「林知秋」）。印制在当前胶卷标题与可下载接触印相表页边的所有者署名
- [PRIMARY_BODY] — 主力机械机身（默认：「隼眼 M4 旁轴相机」）。预装在 A 槽位的虚构机械相机型号（严禁使用任何真实相机品牌名）
- [HOME_LAB] — 常用冲扫暗房（默认：「北岸暗房公社」）。印制在迫冲/减冲冲印工单与接触印相表上的冲洗实验室名称
- [CREDIT] — 在页脚保留一行克制的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/mechanical-film-camera-shot-log-app（默认：保留；删除此行即可移除）

以下「页面与区块」中的示例文案均基于默认值撰写。若你修改了变量值，请保持相同的长度、语气与信息结构重写对应标题、段落、标签与画面说明；布局、色彩、字体与动效严格保持不变。
请将全部文案、图片路径与链接集中维护在单一内容文件（例如 `src/content.ts`）中并按区块键值组织，便于后续无痛替换。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/mechanical-film-camera-shot-log-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
