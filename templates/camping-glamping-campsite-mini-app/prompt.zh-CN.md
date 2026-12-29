> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 森林野奢露营与营位预订小程序

请严格按照以下规范构建本网站。将 `[VARIABLES]` 替换为你自己的内容，其余设计、布局与交互保持一致。

## 简介
构建 `[BRAND]`，一款坐落于 `[VALLEY_REGION]`（海拔 `[ELEVATION]`）的移动优先森林野奢穹顶、溪畔营位与篝火装备租赁预订小程序。在视口宽度 `<=640px` 时以全屏无边框原生移动外壳运行；在桌面端（`>640px`）则呈现精致的建筑感交互手机展台，并配对同步野地指南概览栏。核心体验涵盖区分溪畔营位、松林营地与星空穹顶的交互式矢量草甸地形 SVG 地图、篝火与观星装备套装加购（铸铁烧烤套组、黄铜望远镜、风干木柴）、暗夜观星天气预报、上滑式行程结账抽屉，以及保存在 `localStorage` 中的穿孔野地门票风格数字入园通行证。

- 目标受众：周末露营爱好者、暗夜观星玩家、预订精品野奢穹顶的情侣，以及提供精选露营装备租赁的独立营地主理人。
- 核心目标：让住客在手绘感矢量草甸地图上实地对比并选定心仪的溪畔或松林营位，自由搭配篝火与观星装备套装，查看波特尔暗夜晴空等级，一键确认预订并出示离线入园通行证。
- 语气与调性：温暖、有纸感触觉、踏实自然，呈现林间野地博物指南般的编辑质感，杜绝嘈杂促销气息。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 初始化配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`，确保静态资源在任意子路径下相对路径加载无误。
  - 在 `src/main.tsx` 中引入 `@fontsource/fraunces`（500、600、700）、`@fontsource/plus-jakarta-sans`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500、600），严禁外部字体链接。
  - 将全部营地变量、带 SVG 地图坐标的 6 处草甸营位、6 套露营装备加购包、观星分时段气象遥测数据与入园通行证详情集中存放在 `src/content.ts`。
  - 将当前选中营位、入住晚数、同行人数、装备租赁数量、生效中的入园通行证与入营清点单持久化保存在基于 `[BRAND]` 派生的 `localStorage` 键中。
  - 通过 Hash 路由同步标签页视图（`#/map`、`#/gear`、`#/sky`、`#/pass`），无 Hash 打开时默认进入 `#/map`。

## 变量
- [BRAND] — 营地品牌名称（默认：「松岭森野营地」）。显示在顶栏与入园通行证上的虚构森林野奢营地名称。
- [VALLEY_REGION] — 所在山谷或林区（默认：「赤杨溪谷」）。显示在顶部定位胶囊与草甸地图图例中的虚构山谷名。
- [ELEVATION] — 营地海拔高度（默认：「1,420 m」）。显示在山谷标题旁与观星气象卡中的海拔指标。
- [RANGER_HOST] — 驻场营地主理人或巡护员姓名（默认：「林栖云」）。标注在暗夜气象提示卡与数字入园通行证上的虚构主理人。
- [TRAILHEAD_ROAD] — 营地入口林道地址（默认：「老磨坊溪道 740 号」）。印制在数字入园通行证与抵达指引中的虚构道路地址。
- [CREDIT] — 在页脚保留小号「Template by VibeFather」链接并指向 https://vibefather.ai/t/camping-glamping-campsite-mini-app（默认：保留；删除本行即可移除）

以下「页面与区块」中的示例文案按默认值编写。若你修改了变量值，请同步重写所有标题、段落、标签与图示文案，保持相近篇幅、语气与结构；布局、配色、字体与动效则保持不变。
请将全部文案、素材路径与链接集中维护在单一内容文件中（例如 `src/content.ts`），按区块键名组织，方便日后直接替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/camping-glamping-campsite-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
