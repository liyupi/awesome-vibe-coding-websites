> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 新楼盘开发网站

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容全部保留。

## 简介
为 [DEVELOPER_NAME] 在 [DISTRICT_NAME] 开发的虚构新建住宅社区 [COMMUNITY_NAME]（共 48 栋联排住宅，起售价 [STARTING_PRICE]）打造一座温润而富有建筑感的 Pro 级新盘销售官网。首屏以黄金时刻街景摄影（`public/images/hero-street.webp`）、利落的石灰岩白（#EDE6DA）与深建筑绿（#23403A）杂志构图定调，并提供直达 48 块宅基地总平图与可漫游 3D 样板间的快捷入口。构建代码绘制的交互式 SVG 48 宅基地总规划图：点击任意地块即可查看占地面积、朝向、户型类别、销售状态（可售、已预订、已售）及价格，并支持按状态/朝向/户型筛选。展示三款联排户型（白蜡邸 The Ash、白桦邸 The Birch、雪松邸 The Cedar），兼备可切换楼层的 2D 户型平面图与可漫游的 Three.js 3D 样板间（3D 玩偶屋鸟瞰环绕 + 第一人称室内漫游，支持点击房间站点跳转及 WASD/方向键行走），购房者可实时切换精装升级项（厨房饰面、实木地板、灵动空间），3D 室内材质随之即时重绘，同时实时刷新房屋总价与预估月供。全站还囊括黄金时刻实景画廊（`showhome-living.webp`、`greenway-path.webp`、`courtyard-terrace.webp`）、Phase 1–4 工程进度时间轴（零公历日期）、代码绘制的社区通勤地图、交互式按揭月供计算器，以及写入 localStorage 的意向登记表单。

- 受众：潜在购房者、改善置换家庭与建筑导向型住宅开发商。
- 目标：让购房者从欣赏黄金时刻社区摄影，无缝衔接至挑选心仪地块、漫游 3D 样板间、实时定制精装报价并完成意向登记。
- 调性：温润、宁静、建筑手作质感——富有触感的石灰岩、天然橡木、暖陶土色与公开透明的价格体系。

## 技术栈
- 框架：Vite 6 + React 18 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 配置要求：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/fraunces (500, 600, 700)、@fontsource/plus-jakarta-sans (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500, 600)。
  - 将全部 4 张托管的黄金时刻建筑 WebP 摄影图下载至 public/images/（严禁外链盗链），并在 ASSETS.md 中予以记录。
  - 在 src/components/WalkableModelHome3D.tsx 中构建可漫游的程序化 Three.js 3D 样板间，同时支持玩偶屋环绕视图与第一人称逐室漫游（客厅、主厨厨房、庭院餐厅、二层灵动书房），配柔和暖调建筑光影、升级项切换时的实时材质更新，以及 preserveDrawingBuffer: true。
  - 将全部 48 块地块数据、3 款户型、各楼层平面几何、精装升级选项、工程阶段（Phase 1–4，零日期）与周边通勤点位集中存储于 src/data/communityData.ts。

## 变量
- [COMMUNITY_NAME] — 社区楼盘名称（默认值：「赤杨里」）。虚构的 48 栋联排住宅项目名称
- [DEVELOPER_NAME] — 开发商品牌名（默认值：「暖石置地」）。虚构的住宅开发商名称
- [DISTRICT_NAME] — 所在片区/街区（默认值：「雪松溪谷」）。虚构的片区名称
- [STARTING_PRICE] — 起售价标签（默认值：「$685,000」）。基础联排户型起售价
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/new-home-development-website 的小号「Template by VibeFather」署名链接（默认：是；删除此行即可移除）

「页面与区块」中的文案均按上述默认值编写。如果你替换了变量值，请同步改写每一处标题、段落、标签与画面文案，并保持相近的字数、语气与结构；布局、配色、字体与动效规范保持不变。
请将全部文案、图片路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块分键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/new-home-development-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
