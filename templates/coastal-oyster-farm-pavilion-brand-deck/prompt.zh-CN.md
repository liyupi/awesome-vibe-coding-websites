> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 海岸牡蛎养殖场品鉴亭品牌演示文稿

请严格按照以下规范构建本网站。将文中的 [VARIABLES] 替换为你自己的内容，其余设计与结构均保持不变。

## 简介
为 [BRAND]（「[ROUND_BADGE]」、「[MERROIR_NOTE]」、「[HERO_METRIC]」）打造一套 10 页 16:9 实景摄影风格的再生型海岸牡蛎养殖场暨建筑品鉴亭投资人演示文稿。将 4 幅富有氛围感的大西洋海水养殖实拍画面，与交互式「四海湾盐度海土风味探索器」SVG 及实时「捕捞规模与品鉴亭 EBITDA 模拟器」有机融合。

- 目标受众：蓝色经济再生主题基金、精品款待业投资机构、精致餐饮集团合作伙伴以及沿海地产家族办公室。
- 目标：将富有诗意的冷水海岸款待体验与高毛利、零投喂贝类水产养殖经济学融为一体——直观展示自有场内品鉴亭如何实现较常规大宗批发高出 4.5× 的单只牡蛎营收。
- 语调：北欧—大西洋海岸画册专著质感——清冽盐洗白垩日光、深沉潮坪石板蓝气度，以及坦诚克制的再生海水养殖财务尽调笔触。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置：
  - 在 `vite.config.ts` 中始终设置 `base: './'` 与 `build.sourcemap: false`，确保 `dist/index.html` 以相对路径 `./assets/...` 加载脚本与样式表（绝不使用绝对路径 `/assets/...`）。
  - 将全部 4 张托管的海岸实景摄影从 https://media.vibefather.ai/assets/8164ed54-a00c-4470-8577-a72a5cf85ace/ 下载至 `public/images/`，并在代码中统一通过相对路径 `./images/...` 引用。
  - 在 `src/main.tsx` 中本地引入 `@fontsource/cormorant-garamond`（500、600、700）、`@fontsource/plus-jakarta-sans`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500、600）。
  - 在 `src/index.css` 中编写专用 `@media print` 打印样式表：隐藏交互式 HUD、弹窗与演讲者备注，并以精确 16:9 横向比例逐页打印全部 10 页幻灯片（设置 `break-after: page`）。

## 变量
- [BRAND] — 牡蛎养殖场与品鉴亭名称（默认：「潮湾贝房」）。虚构的海岸牡蛎养殖场与品鉴空间
- [BRAND_SLUG] — 小写域名标识（默认：「tidehaven」）。用于投资人联系邮箱
- [ROUND_BADGE] — 融资轮次眉标（默认：「A 轮 · $8.4M 海水养殖与品鉴亭项目」）。机密演示文稿徽标
- [MERROIR_NOTE] — 盐度与潮汐海域租约背书（默认：「32 ppt 深水冷潮 · 100% 天然滤食」）。首屏工艺副标题
- [HERO_METRIC] — 核心产能与品鉴亭 EBITDA 指标（默认：「280 万只年捕捞产能 · 38% 品鉴亭 EBITDA」）。首屏财务实力佐证
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/coastal-oyster-farm-pavilion-brand-deck 的小号「Template by VibeFather」署名链接（默认：yes；删除此行即可移除）

「页面与区块」中的文案均按默认值编写。如你修改了变量值，请同步重写所有标题、段落、标签与图像说明，保持相同的篇幅、语调与结构；布局、配色、字体与动效规范保持不变。
请将所有文案、图片路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），按区块分键管理，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/coastal-oyster-farm-pavilion-brand-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
