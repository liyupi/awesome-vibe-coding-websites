> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 边缘延迟全球地球仪组件

请严格按照下方规范构建本页面。将 `[VARIABLES]` 替换为你自己的内容，其余视觉、布局、字体与动效规范保持不变。

## 简介
为 [BRAND] 打造一款博物馆级独立 UI 组件：紧凑型交互式 3D 点阵边缘网络地球仪卡片，展示 [POP_COUNT] 全球接入节点、动态大圆数据包飞线弧、可点击区域镜头聚焦胶囊按钮，以及实时 30ms 以内延迟徽章。整个页面仅在纯色统一的深黑曜石影棚画布（`#080A0F`）中央呈现这一枚独立组件，严禁在周围添加任何页眉、导航栏、营销文案或页脚；将可选控制台及可复制的 React / Tailwind TSX 代码抽屉收纳进固定于视口右下角、外层带有 `data-vf-stage-chrome` 属性的极简悬浮胶囊中。

- 目标受众：希望在产品页或仪表盘中直接嵌入暗色精密基础设施遥测卡片、以直观展示全球低延迟覆盖能力的前端工程师、开发者工具创始人及产品设计师。
- 核心目标：以真实可复用的卡片比例（最大宽度 `680px`）交付一款首帧即可清晰辨识、60fps 丝滑交互的 3D 点阵地球仪组件，拖拽与区域切换具备细腻触感，在 `390px` 移动端同样零溢出清晰适配，并在右下角抽屉中提供干净可直接复制的 TSX 代码。
- 设计气质：建筑感秩序、精密工程美学、高对比度、克制而笃定。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API 请求。
- 环境配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`，确保任意子路径静态托管正常且不生成 Source Map。
  - 在 `src/main.tsx` 中引入自托管字体包 `@fontsource/space-grotesk`（字重 500、600、700）、`@fontsource/inter`（字重 400、500、600）与 `@fontsource/jetbrains-mono`（字重 400、500、600）。
  - 将所有品牌变量、PoP 经纬度坐标、区域列表、路由与遥测预设集中存放于 `src/content.ts`，替换变量即可自动驱动整个组件更新。
  - 基于纯 TypeScript 正交/透视 3D 投影，在高分屏 HTML5 2D Canvas（`devicePixelRatio` 上限为 2）上构建 3D 点阵地球仪：内置紧凑型大洲多边形/网格陆地掩码（约 1,100 个斐波那契球面点）、深度排序、大气边缘菲涅尔光晕以及动态大圆二次贝塞尔数据包飞线，确保 100% 确定性 60fps 渲染，杜绝 WebGL 上下文失效风险。
  - 在 `src/sound.ts` 中通过 Web Audio API 以短促滤波正弦/三角脉冲合成极轻微的机械微滴答声，仅在用户首次交互后触发，并由右下角悬浮控制胶囊中的静音开关控制。

## 变量
- [BRAND] — 网络品牌名称（默认：「烬云边缘」）。显示在组件顶栏的简短虚构基础设施或平台名称。
- [POP_COUNT] — 全球接入点数量（默认：「248 个节点」）。紧邻边缘网络状态显示的紧凑等宽数量标签。
- [PRIMARY_REGION] — 默认聚焦区域（默认：「北美」）。首次加载时默认高亮并居中对焦的区域标签（可选：全球、北美、欧洲、亚太、南美）。
- [AVG_LATENCY] — 全球中位延迟标签（默认：「14 ms p95」）。显示在组件右上角实时状态徽章中的核心延迟读数。
- [CREDIT] — 保留指向 https://vibefather.ai/t/3d-edge-latency-world-globe-widget 的小型「Template by VibeFather」署名链接（默认：保留；删除此行即可移除）

下方「页面与区块」中的示例文案均基于默认值撰写。若你修改了变量值，请同步改写所有标题、标签与说明文字，保持相近字数、语气与结构；版式、配色、字体与动效规范保持不变。
请将全部文案、坐标数据与链接集中保存在单一内容文件（例如 `src/content.ts`）中并按区块索引，方便后续直接替换内容而无需修改组件结构。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/3d-edge-latency-world-globe-widget?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
