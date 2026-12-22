> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 垂直水培温室农场演示文稿

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
为 [BRAND]（「[ROUND_BADGE]」、「[AG_THESIS]」、「[HERO_METRIC]」）打造的 10 页 16:9 实景摄影北欧混合日光垂直水培温室融资路演文稿。将 4 幅通透锐利的建筑级温室摄影画片与交互式 4 作物产率探索 SVG 以及实时「玻璃温室模块单店单位经济模拟器」有机结合。

- 目标受众：气候基础设施基金、可持续农业风险投资机构、生鲜商超供应链合作伙伴及项目融资贷款机构。
- 目标：直面对比高耗能暗室仓库 LED 垂直农场与高盈利日光玻璃+余热混合温室——以翔实数据验证降低 68% 用电负荷、95% 水循环回用率以及可融资级四壁单店单位经济。
- 调性：通透明亮的北欧建筑专著气质——清澈日光质感、鲜活叶绿素翡翠绿实证、温润雪松胶合木结构与严谨商超单位经济测算。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/instrument-serif (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 生成静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中务必设置 base: './' 与 build.sourcemap: false，确保 dist/index.html 以相对路径 ./assets/... 加载脚本与样式（切勿使用绝对路径 /assets/...）。
  - 将全部 4 幅托管实景温室摄影图自 https://media.vibefather.ai/assets/5bb6c7e2-e323-4edd-bc7d-87049dac54af/ 下载至 public/images/，并通过相对路径 ./images/... 引用。
  - 在 src/main.tsx 中引入 @fontsource/instrument-serif (400)、@fontsource/plus-jakarta-sans (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500, 600)。
  - 在 src/index.css 中配置专用 @media print 打印样式表，隐藏交互 HUD、弹窗与备注，并以精确 16:9 横版比例配合 break-after: page 逐页打印全部 10 页幻灯片。

## 变量
- [BRAND] — 水培温室企业名称（默认值：「翠玻温室农场」）。虚构设施农业科技品牌
- [BRAND_SLUG] — 小写域名标识（默认值：「verdantglass」）。用于投资人联系邮箱
- [ROUND_BADGE] — 融资轮次眉标（默认值：「B 轮融资 · $52M 混合玻璃温室扩建」）。机密演示文稿徽章
- [AG_THESIS] — 能耗与采收效率核心论点（默认值：「自然日光混合玻璃温室 · 节水 95% · 零农药残留」）。首屏技术主张
- [HERO_METRIC] — 核心单位经济验证（默认值：「32% 模块 EBITDA · 2.8 年 CapEx 回本周期」）。首屏财务实证
- [CREDIT] — 在页脚保留一个轻量的「Template by VibeFather」链接指向 https://vibefather.ai/t/vertical-hydroponic-greenhouse-farm-deck（默认值：yes；删除此行即可移除）

以下「页面与区块」中的文案基于默认值撰写。若你的变量值不同，请按相同篇幅、语气与结构重写每一处标题、段落、标签和配图描述；布局、色彩、字体与动效保持不变。
请将所有文案、图片路径与链接集中存放在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/vertical-hydroponic-greenhouse-farm-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
