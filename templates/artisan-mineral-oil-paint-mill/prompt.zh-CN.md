> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 手工矿物油画颜料磨坊

严格按照以下说明构建本网站。将 `[VARIABLES]` 替换为你自己的内容；其余设计、布局与规范保持不变。

## 简介
为位于 [MILL_CITY] 的虚构石磨天然矿物油画颜料磨坊 [BRAND] 打造的通透美术颜料商旗舰网站。首屏落于一片阳光洒满的卡拉拉大理石台面，鲜明的手工研磨青金石群青、孔雀石翠绿与辰砂朱红矿物色粉丘静置其上，一旁摆放透明玻璃研杵与一抹光泽丰润的研磨群青漩涡（./images/hero-mineral-pigments-muller.webp），左侧沉静的大理石与亚麻布负空间托起 Fraunces 展示字体、色粉负载指标以及直达「交互式罩染与干燥实验室」与「画家颜料箱抽屉」的核心入口。整站顺畅流转于：标志性的「交互式矿物色粉耐光性、遮盖力与干燥实验室」（选择天然矿物色粉——真青金石群青 PB29 / 天然孔雀石绿 PG39 / 辰砂朱红 PR106 / 塞浦路斯生褐 PBr7 / 罗马黄赭 PY43，选择干性油媒介——冷榨波罗的海亚麻籽油 / 浅色核桃油 / 罂粟籽罩染油，选择涂膜技法——不透明厚涂 / 半透明罩染 / 薄雾扫涂，系统实时渲染原色亚麻底布上的 SVG 光学罩染叠层色片与氧化表干天数曲线，同步呈现 ASTM I 耐光等级、色油比 %、微米研磨粒径与 40ml 手工灌装锡管价格，并支持一键存入持久化至 localStorage 的滑入式画家颜料箱抽屉）、三组「典藏颜料商画廊」（无标签拉丝铝管与原矿石、浸油胡桃木罩染调色板与猪鬃画笔、原色紧绷比利时肖像亚麻画布工作室）、「斑岩石板研磨与冷榨油调和规程」（./images/porphyry-slab-linseed-oils.webp 与 ./images/lapis-impasto-macro.webp），以及「定制批次研磨与博物馆修复供应服务台」。

- 目标受众：美术级天然矿物颜料磨坊、博物馆文物修复材料供应商、当代油画家以及档案级美术材料工作室。
- 核心目标：礼赞纯净单一矿物色度、零填充石磨研磨与传世数世纪的档案级耐久性，将画家与文物修复师转化为定制画箱与专属研磨批次客户。
- 语气风格：色彩丰盈、富有触感、严谨考据、通透明净——十七世纪荷兰颜料商工作台与现代艺术专志的融合。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态文件输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中引入 @fontsource/fraunces (400, 500, 600)、@fontsource/dm-sans (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 将全部品牌变量、5 种天然矿物色粉（含 ASTM/Colour-Index 编号、十六进制色卡、遮盖力数值与干燥天数曲线）、3 种冷榨干性油、3 种涂膜方式、3 组颜料商典藏套装以及 4 个石磨工序统一存放在 src/content.ts 中。
  - 将全部 6 张生成的摄影图下载至 public/images/，并通过 ./images/<file> 引用。

## 变量
- [BRAND] — 颜料磨坊名称（默认：「斑岩与青金」）。虚构的美术级矿物油画颜料磨坊名称
- [MILL_CITY] — 磨坊所在城市（默认：「哈勒姆与安特卫普」）。虚构的低地国家颜料商工坊城市
- [HERO_HEADLINE] — 首屏标题（默认：「天然矿石入钵，冷榨亚麻油慢磨成彩。」）。7-10 字通透美术颜料标题
- [TUBE_BASE] — 40ml 管装起步价（默认：「€34」）。40ml 手工灌装矿物土色油画颜料起步价
- [MILL_EMAIL] — 颜料商工作室邮箱（默认：「mill@porphyrylapis.example」）。虚构的美术矿物颜料磨坊邮箱
- [CREDIT] — 在页脚保留一处小号「Template by VibeFather」链接并指向 https://vibefather.ai/t/artisan-mineral-oil-paint-mill（默认：保留；删除本行即可移除）

「页面与区块」中的文案均基于默认值编写。若你使用了不同的变量值，请同步重写所有标题、段落、标签与配图描述，并保持同等篇幅、语气与结构；布局、配色、字体与动效须严格遵循下文规范。
将全部文案、图片路径和链接统一存放在单个内容文件（例如 `src/content.ts`）并按区块键值组织，以便后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/artisan-mineral-oil-paint-mill?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
