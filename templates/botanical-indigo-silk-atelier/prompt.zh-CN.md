> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# Botanical Indigo Silk Atelier

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 打造的明亮植物染坊专题论著，[BRAND] 是一家虚构的活态染缸天然靛蓝与植物染生丝纺织工坊，位于 [DYE_VALLEY]。开篇是阳光洒落的木构庭院主视觉区，以三幅在竹竿上晾晒、随风鼓胀的手染靛蓝至象牙白渐变生丝幔帐（./images/hero-indigo-silk-courtyard.webp）为视觉锚点，左侧留出宁静的日光石灰泥墙负空间，衬托 Fraunces 展示字体、染缸发酵参数，以及通往交互式染缸浸染色彩工作室与色卡作品集抽屉的主要操作入口。页面依次展开：标志性交互式活态染缸浸染与媒染色彩工作室（选择植物染料发酵蓝靛 / Rubia 茜草根 / Reseda 木犀草与胡桃壳，丝绸织法生柞蚕竹节绸 / 16 姆米哈博泰绸 / 重磅丝落绵，拖动浸染次数滑块从 1 到 12 次，并切换媒染浴纯泉水 / 明矾与橡树五倍子 / 铁盐色移，同时实时渲染双 SVG 植物色彩可视化器，展示 (1) 顺序多次浸染色卡递进条 浸染 1 → 浸染 N 和 (2) CIELAB 明度 L* 与彩度 C* 变化曲线，并同步显示姆米丝绸克重、染缸氧化循环与每米染色速率，附“将色卡配方添加到作品集”并持久化于 localStorage），三幅自然色彩丝绸系列图版（生柞蚕靛蓝渐变织纹微距、茜草陶土色与木犀草赭石色折叠丝绸匹料、阳光花岗岩庭院泉水漂洗），活态发酵染缸与植物采收规程（./images/fermented-indigo-vat-foam.webp 与 ./images/botanical-dyestuffs-still-life.webp），以及建筑帷幔与样品色卡工作台。

- 受众：室内纺织品总监、高级定制工坊、博物馆文物保护专家，以及建筑声学帷幔工作室。
- 目标：展现木灰发酵靛蓝与野生植物根茎在生柞蚕丝和哈博泰绸上的活态有机深度，同时将设计师转化为定制码数委托与样品色卡作品集的客户。
- 语调：轻盈、诗意、触感、植物气息——阳光庭院微风与数百年天然染缸化学的交汇。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/fraunces（400、500、600）、@fontsource/dm-sans（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 将所有品牌变量、3 种植物染料（含 1-12 次浸染色阶和 CIELAB L*/C* 曲线）、3 种丝绸织法、3 种媒染剂偏移、3 块纺织品收藏图版和 4 个染坊阶段保留在 src/content.ts 中。
  - 将所有 6 张生成的图片下载到 public/images/ 中，并通过 ./images/<file> 引用。

## 变量
- [BRAND] — 植物染工坊名称（默认："Vat & Gossamer"）。虚构的植物靛蓝与天然染色丝绸工坊名称
- [DYE_VALLEY] — 染坊山谷位置（默认："Tokushima & Drôme"）。虚构的天然染坊所在地
- [HERO_HEADLINE] — 主视觉标题（默认："Raw tussah silk steeped in living wood-ash indigo vats."）。8-10 词的植物天然染色丝绸标题
- [SILK_BASE] — 丝绸每米起售价（默认："$185/m"）。手工染色建筑用丝绸每米起售价
- [DYE_EMAIL] — 色卡册服务台邮箱（默认："vats@vatgossamer.example"）。虚构的天然染色丝绸工坊邮箱
- [CREDIT] — 在页脚保留一个小号 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/botanical-indigo-silk-atelier（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/botanical-indigo-silk-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
