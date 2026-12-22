> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 沙漠温泉浴场度假村提案演示文稿

严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的值，其余部分保持不变。

## 简介
为 [BRAND] 打造的 10 页 16:9 实景建筑摄影沙漠温泉浴场与静修度假村投资提案演示文稿（包含「[ROUND_BADGE]」、「[SITE_NOTE]」、「[HERO_METRIC]」）。将 4 幅巨型夯土建筑摄影画板与交互式五池水疗循迹总平 SVG 以及实时度假村 ADR / 日间汤券 RevPAR 测算模拟器有机结合。

- 受众：酒店文旅私募股权基金、建筑地产家族办公室、超奢华康养运营方以及度假村开发合作伙伴。
- 目标：在展现震撼人心的凿石夯土建筑永恒质感的同时，清晰论证具备融资说服力的超奢华套房 ADR、高毛利温泉日间会员体系以及淡季稳健的入住率财务模型。
- 调性：建筑专著般的沉静克制——温润矿物石灰岩、峡谷暮影的从容气度，以及严谨的酒店地产承销逻辑。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 生成静态文件。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 务必在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保 `dist/index.html` 加载相对路径 `./assets/...` 脚本与样式表（绝不使用绝对路径 `/assets/...`）。
  - 将全部 4 张托管的建筑实景摄影图从 https://media.vibefather.ai/assets/0b993ebd-4da9-4547-b5ce-8e8cd808179d/ 下载至 `public/images/`，并通过相对路径 `./images/...` 引用。
  - 在 `src/main.tsx` 中引入 `@fontsource/cormorant-garamond`（500、600、700）、`@fontsource/plus-jakarta-sans`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500、600）。
  - 在 `src/index.css` 中编写专用 `@media print` 打印样式，隐藏交互 HUD/弹窗/演讲备注，并将全部 10 页幻灯片按精确 16:9 横版比例配合 `break-after: page` 分页输出。

## 变量
- [BRAND] — 温泉浴场静修地名称（默认：「穹光沙泉浴场」）。虚构的沙漠建筑温泉静修地名称
- [BRAND_SLUG] — 小写域名标识（默认：「solaramesa」）。用于投资者联系邮箱
- [ROUND_BADGE] — 投资备忘录眉标（默认：「静修地产股权 · $34M 旗舰项目」）。机密开发融资轮次徽标
- [SITE_NOTE] — 地块地质与独栋亭数（默认：「120 英亩天然地热温泉 · 28 栋沙漠私汤亭」）。封面副标题场地说明
- [HERO_METRIC] — 核心 ADR 与 IRR 指标（默认：「$1,390 目标 ADR · 23.8% 项目 IRR」）。封面财务实证指标
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」并链接至 https://vibefather.ai/t/desert-thermal-bathhouse-retreat-deck（默认：yes；删除此行即可移除）

以下「页面与区块」中的文案基于默认值撰写。如果你的变量值不同，请按相应主题重写所有标题、段落、标签与图片说明——保持相同篇幅、调性与结构。布局、配色、字体与动效严格维持如下规范。
请将所有文案、图片路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），按区块键值组织，便于日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/desert-thermal-bathhouse-retreat-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
