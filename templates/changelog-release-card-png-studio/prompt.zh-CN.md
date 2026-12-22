> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 更新日志发布卡片 PNG 工作室

请严格按照以下说明构建本网站。将 `[VARIABLES]` 替换为你自己的内容，其余部分保持不变。

## 简介
一款纯浏览器端离线运行的 2x PNG 与矢量 SVG SaaS 更新日志及版本发布公告卡片工作室（[BRAND]，示例产品「[SAMPLE_PRODUCT]」、示例版本「[SAMPLE_VERSION]」、示例核心指标「[SAMPLE_METRIC]」）。帮助创始人自由编排带 `NEW`/`IMPROVED`/`FIXED` 语义标签的更新条目，一键切换 5 套建筑感平面主题与 3 种社媒画幅比例，并完全离线导出像素级一致的 2x PNG 与独立 `.svg` 矢量图。

- 目标受众：每周发布版本更新动态的独立 SaaS 创始人、DevRel 团队、开源维护者与产品营销人员。
- 核心目标：在 30 秒内将枯燥的 Git 发布记录转化为设计机构水准的社媒发布卡片，并保证离线导出的 2x PNG 与 SVG 清晰锐利、零误差。
- 语气风格：瑞士平面编辑工作室气质——干净克制的打样工作台背景、干脆利落的发布排版、色彩编码的语义标签，拒绝任何冗余臃肿的界面装饰。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/inter (OFL-1.1)、@fontsource/fraunces (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 生成静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中始终配置 `base: './'` 与 `build.sourcemap: false`，确保 `dist/index.html` 通过相对路径 `./assets/...` 加载脚本与样式（绝不使用绝对路径 `/assets/...`）。
  - 在 `src/main.tsx` 中本地引入 `@fontsource/inter` (400, 500, 600, 700)、`@fontsource/fraunces` (500, 600, 700) 与 `@fontsource/jetbrains-mono` (400, 500, 600)。
  - 构建共享的确定性 SVG 渲染器（`src/lib/changelogRenderer.ts`）并内置智能多行自动换行计算，确保实时预览、独立 `.svg` 下载与离屏 2x HTML5 Canvas `.png` 导出（`2400×1350`、`2160×2160`、`2160×2700`）像素级完全一致且绝无文字溢出。
  - 使用 `localStorage` 持久化已保存的更新日志卡片草稿，并提供真实可用的一键复制 Markdown 更新日志功能。

## 变量
- [BRAND] — 更新日志卡片工作室名称（默认值：「发版卡片社」）。虚构的发布视觉资产工具品牌名。
- [BRAND_SLUG] — 小写英文标识（默认值：「shipcard」）。用于导出的 PNG/SVG 文件名。
- [SAMPLE_PRODUCT] — 卡片示例 SaaS 产品名（默认值：「经纬边缘 API」）。可编辑的产品名称。
- [SAMPLE_VERSION] — 示例版本发布标签（默认值：「Release v2.8 · 每周速递」）。不含年份的可编辑版本徽章。
- [SAMPLE_METRIC] — 示例核心性能指标（默认值：「P99 查询延迟降低 62%」）。可编辑的指标高亮框。
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」，链接至 https://vibefather.ai/t/changelog-release-card-png-studio（默认：保留；删除本行即可移除）

以下“页面与区块”中的示例文案均基于默认值撰写。若你修改了变量值，请同步重写所有标题、段落、标签与配图说明——保持同等篇幅、语气与结构；布局、配色、字体与动效保持不变。
请将全部文案、图片路径与链接集中存放在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可整体替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/changelog-release-card-png-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
