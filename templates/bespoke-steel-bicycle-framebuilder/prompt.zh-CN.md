> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 定制钢架自行车车架制造商

严格按照以下说明构建此网站。仅替换其中的 [VARIABLES] 为你自己的内容，其余细节全部保留。

## 简介
为位于 [ATELIER_CITY] 的虚构手工黄铜角焊钢架自行车制造商 [BRAND] 打造的精密骑行工艺旗舰官网。首屏铺展黎明阿尔卑斯山间的杂志编辑大片，一辆装配浅棕胎壁的英伦赛车绿定制钢架砾石公路车倚立在薄雾山壁旁（./images/hero-steel-gravel-alpine.webp），左侧留出沉静的雾岩灰负空间，以 Fraunces 展示排版呈现主标题、黄铜角焊冶金参数读数，以及直达“交互式车架几何蓝图”与“制架排期档案抽屉”的主操作按钮。页面依次呈现：标志性的交互式骑手几何蓝图与烤漆工坊配置器（拖动骑手身高滑块 160–196 cm，选择骑行取向：全路况长途耐力车 / 阿尔卑斯砾石车 / 超轻公路车，挑选钢管管材组：气冷硬化 853 / 双抽 Spirit / 无缝不锈钢 XCr，并选择湿喷烤漆涂装：赛车松绿 / 赭石陶土 / 阿尔卑斯岩灰 / 原色清漆，同时观看精密参数化 SVG 自行车车架与前叉几何蓝图实时调整车架三角比例、漆色、胎容轮廓，并精确刷新 Stack mm、Reach mm、头管角度 °、前叉拖曳距 Trail mm、目标裸架克重 g 与定金报价，支持一键保存至持久化存于 localStorage 的侧滑制架档案抽屉）、三图版工艺与定制整车画廊（手工锉修黄铜角焊微距、精密车架校准夹具、手工缝制真皮与银色把组）、烤漆工坊与飞艇级量身拟合室板块（./images/enamel-paint-tubes.webp 与 ./images/fit-atelier-showroom.webp）配四阶段焊炬至烤漆制造规程，以及量身拟合预约与排期队列色带。

- 目标受众：定制自行车车架制造商、手工单车工坊、匠心运动器械品牌以及手作工业设计工作室。
- 核心目标：将精密钢材冶金造诣、人体工学拟合权威与阿尔卑斯长途骑行浪漫熔于一炉，并将骑手转化为已存几何蓝图与拟合室预约客户。
- 语调风格：机械诗意、严整克制、阿尔卑斯晨风般凛冽清朗且富有触感——焊炬铜焊工坊手作与历久弥新的欧洲骑行专著交汇。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中引入 @fontsource/fraunces (400, 500, 600)、@fontsource/dm-sans (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 将全部品牌变量、3 种带基准几何公式（stack、reach、HTA、trail、胎容间隙）的骑行取向、3 套钢架管材组、4 款湿喷烤漆涂装、3 台定制整车以及 4 个焊炬至烤漆阶段集中维护在 src/content.ts 中。
  - 将全部 6 张生成的摄影作品下载至 public/images/ 并通过 ./images/<file> 引用。

## 变量
- [BRAND] — 车架工坊名称（默认：「铜焊松林」）。虚构手工定制钢架自行车制造商名称
- [ATELIER_CITY] — 工坊所在城市（默认：「波特兰 & 贝加莫」）。虚构车架工坊所在城市
- [HERO_HEADLINE] — 首屏主标题（默认：「每一副黄铜角焊钢架，只为一位骑手切管成角。」）。富有画面感的骑行工艺主标题
- [FRAMESET_BASE] — 定制车架组起步价（默认：「¥31,800」）。定制车架组起订价或定金
- [STUDIO_EMAIL] — 工坊咨询邮箱（默认：「bench@brazedpine.example」）。虚构车架工坊联系邮箱
- [CREDIT] — 在页脚保留一处小号“Template by VibeFather”链接指向 https://vibefather.ai/t/bespoke-steel-bicycle-framebuilder（默认：是；删除此行即可移除）

“页面与区块”中的文案按默认值撰写。若你的变量值不同，请按相同字数、语气和结构重写每一处标题、段落、标签与配图描述。布局、色彩、排版与动效保持原规范不变。
将全部文案、图片路径与链接统一存放在单一内容文件中（例如 `src/content.ts`），按区块键名组织，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/bespoke-steel-bicycle-framebuilder?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
