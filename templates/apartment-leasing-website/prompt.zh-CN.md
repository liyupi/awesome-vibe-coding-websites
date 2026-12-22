> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 公寓租赁网站

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值；其余部分保持不变。

## 简介
为位于 [LOCATION] 的 [PROPERTY_TYPE]——[BRAND] 构建一座质感出众的单页公寓租赁网站。将大气舒展的建筑摄影与交互式房源库（含四种户型与八套在租房源）、公区配套与街区故事，以及纯前端看房预约无缝结合。房源起租价为 [STARTING_RENT]，看房时间为 [TOUR_HOURS]，租赁联系邮箱为 [LEASING_EMAIL]。

- 受众：正在比对户型格局、月租金与入住时间的潜在租客，以及需要清晰且易于改版租赁门户的小型物业团队。
- 目标：帮助访客从房源库中筛选出心仪居所、直观了解社区日常氛围，并直接携带选定房号完成纯前端看房预约，全程无需后端。
- 语气：温润、笃定、准确，富有居家感而非冰冷的企业腔。善用具体细节与从容的行动引导，摒弃逼单话术、夸张最高级与空洞的豪宅辞藻。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：motion (MIT), lucide-react (ISC), @fontsource/dm-serif-display (OFL), @fontsource-variable/inter (OFL)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 在 vite.config.ts 中启用 React，设置 base: './'，build.outDir: 'dist'，build.sourcemap: false。
  - 在 tailwind.config.ts 中为 index.html 与 src/**/*.{ts,tsx} 配置 content；将所列色彩与字体家族定义为主题 token。
  - 在 src/main.tsx 中引入自托管字体包，在 src/index.css 中引入全局 Tailwind 指令。
  - 将全部标题、段落、标签、房源记录、配套设施、街区信息、联系方式、链接与图片路径按区块分键存放在 src/content.ts 中。
  - 拆分为精炼的区块组件，用 React 状态管理筛选条件、已选房号、手风琴、移动端菜单与看房表单；仅在指定的显现与过渡处使用 Motion for React。
  - 以相对于访客当前本地日期的非负天数偏移存储房源可入住时间，并基于该本地日期派生入住筛选与看房日历。

## 变量
- [BRAND] — 公寓名称（默认值：「桤木庭院」）。使用虚构的住宅项目名称。
- [PROPERTY_TYPE] — 建筑类型描述（默认值：「现代红砖庭院公寓」）。用于首屏与简介的简短建筑描述。
- [LOCATION] — 街区与城市（默认值：「榆树公园 · 芝加哥」）。使用合理虚构或常见地段并相应调整周边文案。
- [STARTING_RENT] — 宣传起租价（默认值：「$1,875」）。含货币符号的月租金，并与房源库保持一致。
- [TOUR_HOURS] — 看房时间（默认值：「每日 9:00–18:00」）。简洁易读的开放时段。
- [LEASING_EMAIL] — 租赁邮箱（默认值：「hello@alderandrow.example」）。为虚构项目使用的示例邮箱。
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/apartment-leasing-website 的小号「Template by VibeFather」链接（默认：保留；删除此行即可移除）

「页面与区块」中的文案均按默认值编写。若你的变量值不同，请相应重写所有标题、段落、标签与图片说明——保持相同篇幅、语气与结构。布局、色彩、排版与动效均保持所述不变。
将全部文案、图片路径与链接统一存放在单个内容文件（例如 `src/content.ts`）中并按区块分键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/apartment-leasing-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
