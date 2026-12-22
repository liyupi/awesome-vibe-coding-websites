> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 定制建筑照明工坊

请严格按照下方说明构建该网站。将 [VARIABLES] 替换为你自己的值；其余部分保持不变。

## 简介
为 [BRAND]（[STUDIO_CITY]）打造一座雕塑感建筑照明铸造工坊旗舰网站，全站以 4 幅从 https://media.vibefather.ai/assets/2c489c53-6576-4690-917b-b3e5c2482df5/ 下载的原创 Nano Banana 灯具实拍摄影为核心锚点。整体氛围画廊配色涵盖：暮光炭灰灰泥（#151412）、深色石灰岩表面（#1E1C19）、暖润雪花石光晕（#F4E7CE）、未覆漆拉丝黄铜（#C69B53）、暖调灰泥纸面（#F6F2EA）与石材细线（#332E28）。页面结构分为六大模块：（1）极简透明渐变为炭灰的吸顶顶栏，含线性吊灯几何徽标 + [BRAND]、导航锚点（#collection、#kelvin-lab、#materials、#trade-configurator）、实时色温指示胶囊（「2700K · CRI 97+」）与「预约展厅」CTA；（2）1440x900 首屏满幅暮光雪花石吊灯视觉区，采用 light-hero-alabaster-pendant.webp（右侧玄武岩基座上方悬垂发光的西班牙雪花石圆筒吊灯，左侧静谧暮光灰泥留白承托恢宏的 Cormorant Garamond 衬线主标题「[HERO_HEADLINE]」、精炼光通量与铸造规格行、暖黄铜色「探索灯具系列」主按钮及「打开色温调光实验室」幽灵链接）；（3）交互式 2200K–4000K 色温调光与洗墙光氛实验室（#kelvin-lab）：搭配 light-brass-dimmer-macro.webp —— 触感旋钮式开尔文色温滑块（2200K 烛光 / 2700K 暖画廊 / 3000K 美术馆 / 4000K 自然日光）+ 调光亮度滑块（5%–100%），实时驱动建筑洗墙灯具舞台的 CSS 光晕色相、漫射光斑、流明读数、功耗瓦数与阴影柔度动态演变；（4）建筑灯具与竖纹乳白玻璃壁灯系列（#collection）：展示 light-blown-glass-sconces.webp 及 4 类可筛选灯具形制（线性吊灯 / 建筑壁灯 / 台面石柱灯 / 雕塑枝形吊灯），每款均可点击唤起「设计师规格单（Trade Spec Tear-Sheet）」弹窗，呈现 SVG 尺寸立面图纸、UL/CE 光学参数及一键打印规格单按钮；（5）铸造工艺与未覆漆铜绿质感跨页（#materials）：将 light-foundry-bench-patina.webp 与交互式材质色板检视器结合（西班牙雪花石 / 手工吹制竖纹乳白玻璃 / 未覆漆拉丝黄铜 / 油擦古铜）；（6）定制灯具配置器与展厅预约抽屉（#trade-configurator）：自由配置灯具型号、金属饰面、透光石材/玻璃与吊杆长度（cm）并实时更新交期与设计师采购价，支持「加入项目灯表」并持久化至 localStorage，配备交互式展厅品鉴预约抽屉弹窗与极简页脚（[CONTACT_EMAIL]，无日历年份）。

- 受众：室内建筑师、精品酒店照明顾问、高端住宅设计事务所与雕塑照明铸造工坊。
- 目标：交付一座诗意沉静、极具美术馆辨识度的建筑照明站点，将暮光雪花石实拍摄影与触感色温调光实验室、可打印设计师规格单融为一体。
- 语调：温润光影、从容不迫、博物馆般触感、深谙建筑师语境——雕琢石材与掠墙暖光。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地引入 @fontsource/cormorant-garamond（400、500、600）、@fontsource/plus-jakarta-sans（400、500、600）与 @fontsource/ibm-plex-mono（400、500）。
  - 将全部 4 幅建筑照明摄影从 https://media.vibefather.ai/assets/2c489c53-6576-4690-917b-b3e5c2482df5/ 下载至 public/images/，并通过 ./images/*.webp 引用——严禁直连外链。
  - 在 src/content.ts 中集中管理灯具目录、配光规格、开尔文色温曲线数据、材质色板与配置器规则；将用户保存的项目灯表持久化至 localStorage。

## 变量
- [BRAND] — 照明工坊名称（默认：「光石工坊」）。虚构的雕塑感建筑照明品牌
- [STUDIO_CITY] — 铸造工坊所在城市（默认：「米兰 & 安特卫普 · 铸造工坊」）。工坊产地标识
- [HERO_HEADLINE] — 首屏编辑主标题（默认：「为暮光而雕琢的雪花石与黄铜灯具。」）。富有诗意的精炼灯具主标题
- [CONTACT_EMAIL] — 设计师展厅联络邮箱（默认：「trade@lumenstone.example」）。虚构的建筑照明商务联络邮箱
- [CREDIT] — 在页脚保留一行小巧的「Template by VibeFather」链接并指向 https://vibefather.ai/t/bespoke-architectural-lighting-atelier（默认：保留；删除本行即可移除）

「页面与区块」中的文案均按默认值编写。若你的变量值不同，请按相同长度、语调与结构改写每一处标题、段落、标签与图示说明；布局、色彩、排版与动效保持原样。
请将所有文案、图片路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），并按区块作为键名组织，以便后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/bespoke-architectural-lighting-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
