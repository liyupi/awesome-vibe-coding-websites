> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 海岛金酒蒸馏厂网站

请严格按照以下描述构建本网站。将 [VARIABLES] 替换为你自己的内容；其余所有设计、结构与交互保持不变。

## 简介
为位于 [ISLAND] 的虚构海岸植物金酒蒸馏厂 [BRAND] 打造的富有氛围感的品牌旗舰网站。打开页面即可直入一张极具冲击力的全幅杂志级蒸馏厂实景摄影（绝不弹出阻断浏览的年龄验证弹窗——改为在顶部导航栏展示精致的 21+ / 理性饮酒徽章与切换开关），搭配超大号衬线编辑标题、核心酒款快速跳转，以及直达招牌「交互式铜制蒸馏器植物调配实验室」的入口。在调配实验室中，访客可以将 6 种海岸植物原料（野生杜松子、糖海带、荒原石楠、塞维利亚柑橘皮、粉红胡椒、海岸当归）点击添加或拖拽至精细绘制的动画 SVG 铜制壶式蒸馏器中——实时改变上升蒸汽的颜色、重新计算 5 轴 SVG 风味雷达图（柑橘、咸鲜、花香、辛香、松木），为自定义批次命名，并导出/打印专属药剂瓶风格酒标卡片。网站还包含配以独立酒瓶实景摄影的 3 款核心酒品画廊、季节性潮汐采摘发布日历、支持切换装饰与配比视图的 4 款招牌鸡尾酒特调，以及将预订状态持久化至 localStorage 的品鉴室参观预约系统。

- 目标受众：追求高水准杂志感叙事的精酿烈酒蒸馏厂、手工饮品创始人、奢华酒店与餐饮品牌以及美食创意工作室。
- 核心目标：将富有氛围感的奢华编辑摄影与令人难忘的交互式植物调配实验室融为一体，吸引访客深入探索并预约蒸馏厂参观品鉴。
- 语调风格：诗意、沉稳、海岸手工匠心与细腻的感官精准度——杜绝俗套酒类广告词或千篇一律的电商促销噪音。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中引入 @fontsource/fraunces（400、600、italic）、@fontsource/plus-jakarta-sans（400、500、600、700）以及 @fontsource/jetbrains-mono（400、500）。
  - 将所有文案、变量默认值、3 款核心酒品、带 5 轴风味向量的 6 种植物原料、4 期季节性潮汐限定发布、4 款鸡尾酒特调以及参观预约时段集中存放在 src/content.ts 中。
  - 将全部 6 张生成的杂志级摄影图片下载至 public/images/，并通过 ./images/<file> 相对路径引用。

## 变量
- [BRAND] — 蒸馏厂名称（默认："盐湾荒原蒸馏厂"）。虚构的手工蒸馏厂名称
- [ISLAND] — 海岸岛屿地点（默认："凯恩海角岛"）。虚构的海岸岛屿或半岛名称
- [HERO_HEADLINE] — 首屏杂志主标题（默认："于大西洋海盐与野石楠之间蒸馏而成。"）。简练诗意的主标题
- [FOUNDER_STILL] — 铜制蒸馏器名称（默认："02 号铜制蒸馏器 — 450L 直火蒸馏"）。标志性铜制蒸馏器编号与规格
- [CONTACT_EMAIL] — 品鉴室联系邮箱（默认："stillhouse@saltwickmoor.example"）。虚构的接待联系邮箱
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/island-gin-distillery-website 的小型 "Template by VibeFather" 署名链接（默认：保留；删除本行即可移除）

「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请按相同长度、语调和结构重写每一处标题、段落、标签和配图描述；布局、色彩、字体与动效保持原样。
将所有文案、图片路径和链接集中在一个内容文件中（例如 `src/content.ts`），按区块键值组织，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/island-gin-distillery-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
