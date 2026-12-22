> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 定制机械钢笔工坊

严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的值，其余部分保持不变。

## 简介
一座极具触感、博物馆级水准的定制生漆与实心黄铜机械钢笔工坊网站，以四幅棚拍实景摄影、一款交互式 HTML5 Canvas 笔尖打磨与笔迹粗细模拟器、一套自定义笔杆与笔尖定制配置器、一座典藏墨水画廊，以及基于 `localStorage` 持久化的定制清单抽屉为视觉与交互核心。

- 受众：藏家、建筑师、书法爱好者以及希望按个人执笔姿势定制手工车制书写器的高端文具拥趸。
- 目标：将定制文房工艺升华为极具吸引力的交互式线上工坊，在客户预订编号批次排期前先行印证每一丝触感精度。
- 调性：沉静、执着、精密机械感与深厚触感并存——宛如一本典藏级制表与制尖大师技术专著。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 生成静态文件。无后端、无服务端代码、无外部 API。
- 配置要点：
  - `npm install`

## 变量
- [BRAND] — 工坊名称（默认：「黑田铜笔工坊」）。虚构的定制钢笔工坊名称
- [CITY] — 工坊城市（默认：「金泽与京都」）。工坊所在工艺城市或双城地址
- [NIBMEISTER] — 首席制尖大师（默认：「黑田隆，首席制尖师」）。虚构的首席匠人姓名与头衔
- [FLAGSHIP_MODEL] — 旗舰钢笔型号（默认：「四号生漆缎面黄铜款」）。首屏主推的定制书写器名称
- [BASE_COMMISSION_PRICE] — 定制起售价（默认：「$580」）。手工车制定制钢笔起始价格
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」并链接至 https://vibefather.ai/t/bespoke-mechanical-fountain-pen-atelier（默认：yes；删除此行即可移除）

以下「页面与区块」中的文案基于默认值撰写。如果你的变量值不同，请按相应主题重写所有标题、段落、标签与图片说明——保持相同篇幅、调性与结构。布局、配色、字体与动效严格维持如下规范。
请将所有文案、图片路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），按区块键值组织，便于日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/bespoke-mechanical-fountain-pen-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
