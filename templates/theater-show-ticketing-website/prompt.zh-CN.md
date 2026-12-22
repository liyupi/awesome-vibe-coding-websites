> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 剧院演出购票网站

严格按照以下说明构建此网站。请将 [VARIABLES] 替换为你自己的值，其余内容保持不变。

## 简介
为位于 [CITY] 的虚构 1,100 座大剧院 [BRAND] 所上演的原创新编音乐剧《[SHOW]》打造一座典雅的官方售票网站。首屏直接敞开在灯光璀璨的剧目舞台与最近三场可售场次面前，整体界面质感犹如入夜后在剧场翻开一本印制精良的纸质节目册。

- 目标受众：需要对比座次视野、无障碍观演设施与演出场次的观众，以及组织多人观剧的团体负责人。
- 核心目标：将选定的演出场次与座位转化为限时锁座、分项清晰的模拟订单与可验证的本地电子票。界面上每一个可见操作均真实可用。
- 品牌基调：节目册叙事典雅且热情待客；涉及余票库存、无障碍服务与票价信息时则直接明了、严谨准确。

## 技术栈
- 框架：Vite + React
- 样式：原生 Vanilla CSS
- 依赖库：qrcode (MIT)、lucide-react (ISC)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 将 Vite 的 base 设置为 './'；本地打包字体、实拍照片与 JavaScript，不输出 source map。
  - 将支持变量替换的文案、演职员表、媒体剧评与无障碍信息集中保存在单个内容文件中，并在默认构建中原样采用下述默认值。
  - 将确定性演出排期、座位库存、带绝对过期时间戳的锁座记录、购票篮、结账订单与团体预订请求统一封装至一个基于 localStorage 的票务适配器中。所有预订均与场次 ID 绑定；按场次持久化已售库存；防止重复提交结账。无任何网络请求或真实支付。
  - 采用 hash 路由。直接进入选座页时默认加载首个演出场次；当购票篮或订单为空时提供清晰的返回演出排期引导路径。

## 变量
- [BRAND] — 剧院名称（默认值：「暮拱大剧院」）
- [SHOW] — 剧目名称（默认值：「鎏金时刻」）
- [CITY] — 所在城市（默认值：「钟溪市」）
- [ADDRESS] — 剧场入口地址（默认值：「钟楼巷 18 号」）
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」链接至 https://vibefather.ai/t/theater-show-ticketing-website（默认：保留；删除此行即可移除）

「页面与区块」中的文案均针对默认值编写。若你的变量值不同，请按相同长度、语气与结构重写每一处标题、段落、标签和图像文案。布局、色彩、字体排版与动效保持原样不变。
将所有文案、图片路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块分键管理，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/theater-show-ticketing-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
