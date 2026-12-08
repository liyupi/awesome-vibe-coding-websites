> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 定制建筑照明工作室

完全按照以下描述构建此网站。将 [VARIABLES] 替换为您自己的值；其余内容保持不变。

## 简介
为 [BRAND]（[STUDIO_CITY]）打造一个雕塑感建筑照明铸造厂旗舰网站，以从 https://media.vibefather.ai/assets/2c489c53-6576-4690-917b-b3e5c2482df5/ 下载的 4 张原创 Nano Banana 灯具摄影作品为核心锚点。氛围画廊调色板：暮色炭灰石膏（#151412）、深色石灰岩表面（#1E1C19）、发光暖雪花石膏（#F4E7CE）、未上漆拉丝黄铜（#C69B53）、暖石膏纸色（#F6F2EA）以及细线石材色（#332E28）。区块：（1）极简透明到炭灰的粘性页头，带线性吊灯几何标志 + [BRAND]、链接（#collection、#kelvin-lab、#materials、#trade-configurator）、实时色温指示器（'2700K · CRI 97+'）以及 'Book Showroom' CTA；（2）首屏全出血暮色雪花石膏吊灯主视觉，在 1440x900 下使用 light-hero-alabaster-pendant.webp（发光的西班牙雪花石膏圆柱体悬挂在右侧玄武岩基座上方，左侧平静的暮色石膏负空间承载纪念碑式 Cormorant Garamond 衬线标题 '[HERO_HEADLINE]'、简洁的流明/铸造厂规格行、'Explore Luminaires' 暖黄铜按钮以及 'Open Kelvin Dimmer Lab' 幽灵链接）；（3）交互式 2200K-4000K 开尔文调光与洗墙氛围实验室（#kelvin-lab）：搭配 light-brass-dimmer-macro.webp——触感旋转式开尔文温度滑块（2200K Candle / 2700K Warm Gallery / 3000K Museum / 4000K Daylight）+ 调光强度滑块（5%-100%），实时动态改变建筑洗墙视觉灯具舞台的 CSS 辉光色相、辐射光晕、流明读数、瓦数和阴影柔和度；（4）建筑灯具与罗纹蛋白石壁灯系列（#collection）：展示 light-blown-glass-sconces.webp + 4 种可筛选灯具类型（Linear Pendants / Wall Sconces / Table Monoliths / Chandeliers），每种均带可点击的 'Trade Spec Tear-Sheet' 模态框，显示 SVG 尺寸立面图、UL/CE 光度指标以及一键 Print Tear-Sheet 按钮；（5）铸造厂工艺与未上漆包浆跨页（#materials）：搭配 light-foundry-bench-patina.webp 与交互式材料色板检查器（Spanish Alabaster / Hand-Blown Ribbed Opal / Unlacquered Brass / Oil-Rubbed Bronze）；（6）定制灯具配置器与展厅咨询抽屉（#trade-configurator）：配置灯具型号、金属饰面、漫射器石材/玻璃以及悬挂下垂长度（cm），实时更新交期与贸易价格 + 'Save to Project Schedule' 列表持久化于 localStorage + 交互式展厅咨询抽屉模态框 + 极简页脚（[CONTACT_EMAIL]，零日历年）。

- 受众：室内建筑师、定制酒店照明规格制定者、奢华住宅工作室以及雕塑感照明铸造厂。
- 目标：交付一个 unmistakably poetic、画廊般宁静的建筑照明网站，将暮色雪花石膏摄影与触感开尔文调光实验室及可打印的贸易 tear-sheets 相结合。
- 语调：明亮、从容、博物馆触感、建筑师流畅——雕塑石材与温暖掠射光。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/cormorant-garamond (400, 500, 600)、@fontsource/plus-jakarta-sans (400, 500, 600) 和 @fontsource/ibm-plex-mono (400, 500)。
  - 从 https://media.vibefather.ai/assets/2c489c53-6576-4690-917b-b3e5c2482df5/ 下载全部 4 张建筑照明照片到 public/images/，并通过 ./images/*.webp 引用——切勿热链接。
  - 将灯具目录、光度规格、开尔文色温曲线数据、材料色板和配置器规则集中放在 src/content.ts 中；将保存的项目灯具清单持久化到 localStorage。

## 变量
- [BRAND] — 灯具工坊名称（默认：“Lumen & Stone”）。虚构的雕塑建筑照明品牌
- [STUDIO_CITY] — 工坊城市（默认：“Milan & Antwerp · Foundry”）。工坊位置标签
- [HERO_HEADLINE] — 主视觉编辑式标题（默认：“Carved alabaster and brass shaped for twilight.”）。诗意的 6-8 词灯具标题
- [CONTACT_EMAIL] — 贸易展厅邮箱（默认：“trade@lumenstone.example”）。虚构的建筑贸易联系邮箱
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/bespoke-architectural-lighting-atelier（默认：是；删除此行即可移除）

“页面与区块”下的文案是为默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/bespoke-architectural-lighting-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
