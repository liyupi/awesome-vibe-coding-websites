> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 模块化木结构预制小屋工作室

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的内容，其余细节全部保持不变。

## 简介
打造一座宁静的北欧建筑风格模块化炭化雪松预制小屋工作室网站，核心由四张建筑摄影大片、交互式三款小屋户型与 SVG 建筑平面图切换器、实时离网系统与造价配置器、木材榫卯工艺专论，以及基于 localStorage 的工厂生产档期预约抽屉构成。

- 目标受众：土地所有者、精品生态度假村开发商、建筑师，以及希望定制低生态足迹离网木结构居所的设计型买家。
- 核心目标：将建筑工艺与离网工程转化为透明、可交互的决策体验，促成工厂生产档期预约。
- 整体调性：建筑感、克制沉静、透明且富有触感——以真实木材规格、热工性能与场地生态守护为根基的北欧精准美学。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist` 目录生成静态文件。无后端、无服务端代码、无外部 API。
- 初始化：
  - npm install

## 变量
- [BRAND] — 预制小屋工作室名称（默认：「森舍木屋」）。虚构的北欧模块化木建筑工作室名称
- [REGION] — 制造与交付区域（默认：「奥斯陆与不列颠哥伦比亚」）。工厂预制与吊装交付覆盖范围
- [LEAD_ARCHITECT] — 创始建筑师（默认：「阿斯特丽德·霍尔姆，创始建筑师」）。虚构的主创建筑师姓名与头衔
- [ENTRY_PRICE] — 24 m² 工作室户型起售价（默认：「$118,000」）。最小模块化户型的精装基础价
- [FACTORY_LEAD_TIME] — 厂外预制生产周期（默认：「14 周工厂预制」）。不含具体年份的工厂预制交付周期
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/modular-timber-prefab-cabin-studio 的小号「Template by VibeFather」链接（默认：是；删除此行即可移除）

「页面与区块」中的文案基于默认值编写。如果你的变量值不同，请按相同长度、调性与结构重写每一处标题、段落、标签和图片描述。布局、色彩、字体与动效保持原规范。
将所有文案、图片路径和链接集中在同一个内容文件（例如 `src/content.ts`）中并按区块索引，方便后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/modular-timber-prefab-cabin-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
