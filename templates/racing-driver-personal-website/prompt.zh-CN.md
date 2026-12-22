> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 赛车手个人网站

严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为虚构新生代赛车手 [DRIVER_NAME]（车号 [CAR_NUMBER]，效力于 [TEAM_NAME]，征战 [SERIES_NAME]）打造一座奖项级交互式个人品牌官网。首屏以一顶完全由代码雕琢而成的可拖拽 Three.js 3D 赛车头盔为核心（无外部模型文件），随着访客滚动页面或点击涂装胶囊，头盔会在三款截然不同的赛季涂装之间平滑渐变（第一赛季·钴蓝疾驰、第二赛季·安全炽焰、第三赛季·午夜碳纤）。随后依次展开：赛季数据仪表盘（覆盖 8 座虚构赛道的可交互纯代码地球赛历、分站战绩表与 SVG 积分走势图）、「赛道直击」支持页面滚动与滑块双驱动的纯代码赛道单圈回放（实时刷新车速、挡位、转速与横向 G 值）、磁吸悬停围场幕后故事卡、虚构合作伙伴横条、附带本地购物车抽屉的复刻头盔与周边商店，以及基于 localStorage 的车迷俱乐部数字通行证生成器。配色采用碳黑石墨（#121417）、电光钴蓝（#2F6BFF）、安全橙（#FF6A1A）与赛道粉笔白（#F2F2EF），搭配窄体运动展示字标——零荧光黄、零真实赛车品牌、零四位数年份。

- 受众：赛车运动车迷、潜在赞助品牌以及交互设计爱好者。
- 目标：在首屏即刻释放 3D 触感张力，继而通过富有动能的赛事遥测与丰富交互区块，在桌面端与 390px 移动端均呈现出举重若轻的沉浸体验。
- 气质：疾速动感、精密工程质感、自信利落的赛车运动编辑格调。

## 技术栈
- 框架：Vite 6 + React 18 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/barlow-condensed (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中引入 @fontsource/barlow-condensed（600、700、800）、@fontsource/inter（400、500、600）与 @fontsource/jetbrains-mono（500、600、700）。
  - 在 src/components/HelmetHero3D.tsx 中构建可拖拽的程序化 Three.js 3D 全盔，具备动态 CanvasTexture 涂装拉花（[CAR_NUMBER] + 竞速条纹）、立体下巴扰流板、熏黑反光环绕式护目镜、影棚轮廓光、跨 3 赛季平滑色彩/涂装变形以及 preserveDrawingBuffer: true。
  - 在 src/data/driverData.ts 中存放所有虚构车手档案数据、8 条赛道、分站成绩、积分、单圈遥测轨迹、幕后故事、虚构赞助伙伴与商店商品 SKU（零真实车队、真实赞助商或日历日期）。
  - 实现交互式纯代码地球赛历、滚动驱动赛道单圈回放与实时遥测、本地演示商店购物车抽屉，以及 localStorage 车迷俱乐部数字通行证卡。

## 变量
- [DRIVER_NAME] — 车手姓名（默认值：「陆骁」）。虚构赛车手全名
- [CAR_NUMBER] — 车号（默认值：「#47」）。印制在头盔与周边上的车手赛号
- [TEAM_NAME] — 虚构车队名称（默认值：「伏特拉赛车队」）。虚构赛车队名称
- [SERIES_NAME] — 虚构赛事名称（默认值：「极锋世界房车锦标赛」）。虚构锦标赛名称
- [CREDIT] — 在页脚保留一小行「Template by VibeFather」链接，指向 https://vibefather.ai/t/racing-driver-personal-website（默认：保留；删除此行即可移除）

下方「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请按相同的篇幅、语气与结构重写每一条标题、段落、标签和图像描述；布局、色彩、字体与动效保持不变。
请将所有文案、图片路径与链接集中保存在同一个内容文件（例如 `src/content.ts`）中并按区块索引，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/racing-driver-personal-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
