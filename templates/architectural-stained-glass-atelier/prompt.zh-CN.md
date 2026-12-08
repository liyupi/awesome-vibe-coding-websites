> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 建筑彩绘玻璃工作室

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 打造的明亮现代主义建筑玻璃专著式网站，[BRAND] 是一家虚构的手工吹制古董彩色玻璃与铅条光墙工作室，位于 [STUDIO_CITY]。网站开篇进入一个阳光充沛的白色石灰岩画廊主视觉区，核心是一件纪念碑式的几何琥珀色、含籽透明色与钴蓝色铅条玻璃光墙，在浅色石材上投射出清晰锐利的彩色棱镜（./images/hero-architectural-stained-glass.webp），左侧以平静的画廊石膏留白衬托 Instrument Serif 展示字体、日光透射规格，以及通往 Interactive Daylight Facade Studio 和 Commission Dossier Drawer 的主要操作入口。随后依次呈现：Signature Interactive Architectural Daylight & Lead-Came Facade Studio（可选择 Panel Geometry 面板几何：Vertical Fluted Clerestory / Asymmetric Mullion Grid / Concentric Ocular Medallion，Mouth-Blown Glass Palette 手工吹制玻璃色板：Smoked Amber & Seeded Clear / Nordic Cobalt & Frosted Alabaster / Verdigris & Warm Ochre，并拖动 Solar Azimuth Hour 太阳方位时刻滑块，从 08:00 Morning East 到 17:00 Golden West，同时实时渲染 SVG Architectural Lead-Came Elevation 建筑铅条立面图与 Dynamic Interior Floor Light-Cast Projection 动态室内地面光投射、可见光透射率 %、铅条型材 mm，以及每平方米制作估价，这些内容保存进一个滑出式 Commission Dossier Drawer，并持久化在 localStorage 中）、Three-Plate Architectural Light & Cylinder Glass Archive（Board-Formed Concrete Clerestory Stairwell、Edge-Lit Mouth-Blown Antique Glass Rack、Cast Alabaster & Honey-Amber Prisms）、Lead-Came Glazing & Solder Craft Protocol（./images/lead-came-solder-macro.webp 和 ./images/glazier-bench-tools.webp），以及一个 Architectural Commission & Sample Crate Desk。

- 受众：博物馆建筑师、沉思型住宅设计师、画廊策展人和建筑日光顾问。
- 目标：展示手工吹制光学玻璃的波纹与极细铅条竖框如何塑造自然日光，使其洒布于建筑室内，同时将建筑师转化为立面研究与样品箱的客户。
- 基调：明亮、克制、几何、诗意——现代画廊石灰岩遇上珠宝般的光学折射。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/instrument-serif (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/instrument-serif (400)、@fontsource/dm-sans (400, 500, 600) 和 @fontsource/jetbrains-mono (400, 500)。
  - 将所有品牌变量、3 个带有 SVG 竖框立面图和动态 08:00-17:00 太阳方位角地面光投射的面板几何结构、3 个玻璃调色板、3 个安装档案板以及 4 个玻璃装配阶段保留在 src/content.ts 中。
  - 将所有 6 张生成的 photograph 下载到 public/images/ 中，并通过 ./images/<file> 引用。

## 变量
- [BRAND] — 玻璃工作室名称（默认：“Came & Prism”）。虚构的建筑彩色玻璃工作室名称
- [STUDIO_CITY] — 玻璃工坊所在城市（默认：“Antwerp & Basel”）。虚构的欧洲建筑玻璃工坊所在地
- [HERO_HEADLINE] — 主视觉标题（默认：“Mouth-blown cylinder glass tuned to moving architectural daylight.”）。8-10 个词的建筑彩色玻璃标题
- [PANEL_BASE] — 每平方米起价（默认：“€4,200/m²”）。建筑彩色玻璃每平方米起价
- [STUDIO_EMAIL] — 建筑项目委托邮箱（默认：“daylight@cameprism.example”）。虚构的建筑玻璃工作室邮箱
- [CREDIT] — 在页脚保留一个小号“Template by VibeFather”链接，指向 https://vibefather.ai/t/architectural-stained-glass-atelier（默认：是；删除此行即可移除）

Pages & Sections 下的文案是按默认值撰写的。如果你的取值不同，请为这些取值重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/architectural-stained-glass-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
