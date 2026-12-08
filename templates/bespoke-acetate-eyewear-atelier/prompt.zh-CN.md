> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 定制醋酸纤维眼镜工坊

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简报
为 [BRAND] 打造的触感日式-意式手工纤维素醋酸纤维眼镜专著，[BRAND] 是位于 [ATELIER_CITY] 的虚构光学镜架工坊。开篇展开为阳光洒落的洞石石膏主视觉，由两副雕塑感手工抛光玳瑁色与烟熏香槟色醋酸纤维镜架锚定，在磨光石材上投下琥珀色焦散光斑（./images/eyewear-hero-tortoiseshell-plinth.webp），左侧以平静温暖的石膏留白衬托 Cormorant Garamond 展示字体、8mm 熟成醋酸纤维工艺遥测数据，以及通往交互式光学贴合与日光染色工作室和试戴档案抽屉的主要操作入口。流程贯穿：(1) 标志性交互式光学鼻梁、镜片宽度与光谱日光染色贴合工作室（#fit-studio），让佩戴者选择轮廓（Crown Panto / Architectural Square / Keyhole Round）、陈化醋酸纤维板材（Havana Tortoiseshell / Forest Olive / Smoked Champagne / Obsidian Ink），拖动镜片宽度（44–52mm）与钥匙孔鼻梁（20–24mm）滑块，并选择矿物玻璃日光染色（Clear Anti-Reflective 99% VLT / Bottle Green 15% VLT / Warm Amber Gradient 28% VLT / Smoked Slate 12% VLT），同时实时渲染双 SVG 光学可视化器，显示 (a) 正面毫米镜架比例蓝图，含实时鼻梁/镜片/总宽度毫米尺寸与半透明彩色镜片预览，以及 (b) 光谱透射曲线（380nm–780nm UV400 滤镜曲线），连同镜架重量克数与定制委托费用一并保存至滑入式试戴档案抽屉，并持久化于 localStorage；(2) 三盘光学系列与材料档案（#collection），展示矿物玻璃日光染色三件组（./images/eyewear-sunglass-tint-trio.webp）、陈化 8mm 纤维素醋酸纤维材料板材（./images/eyewear-acetate-slab-colors.webp）与实金五铰链微距（./images/eyewear-five-barrel-hinge-macro.webp），附精确毫米尺寸（`47□22-145`）与一键“在贴合工作室中载入镜架”；(3) 四阶段手工锉磨、铆接与雪松木屑滚磨协议（#craft），将五铰链微距与俯视光学镜架制作工作台（./images/eyewear-sabae-filing-bench.webp）与阶段 01–04（零日历年）配对呈现；以及 (4) 私人沙龙试戴与处方服务台（#fitting，[ATELIER_EMAIL]），持久化于 localStorage。

- 受众：独立眼镜收藏家、奢华验光师、建筑时尚买手与定制光学精品店。
- 目标：颂扬缓慢陈化的纤维素醋酸纤维、实金五铰链的恒久性与精确的毫米鼻梁几何，同时将访客转化为私人沙龙试戴与定制染色委托。
- 语调：触感、明亮、雕塑感、精确——日式光学工艺邂逅地中海洞石极简主义。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/cormorant-garamond（400、500、600）、@fontsource/dm-sans（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 将所有 5 张生成的光学照片下载到 public/images/ 中，并通过 ./images/<file> 引用。
  - 将所有品牌变量、3 个镜框轮廓、4 块醋酸纤维板、4 种矿物镜片色调（含 SVG 光谱透射曲线）、3 个系列展示板以及 4 个制框阶段集中存放在 src/content.ts 中。

## 变量
- [BRAND] — 眼镜工坊名称（默认：“Miter & Horn”）。虚构的手工纤维素醋酸纤维眼镜工坊名称
- [ATELIER_CITY] — 光学工坊所在地（默认：“Sabae · Milan”）。虚构的日本-意大利光学工艺城市
- [HERO_HEADLINE] — 主视觉标题（默认：“Eight-millimeter cured cotton acetate pinned with solid gold.”）。8-10 个词的奢华光学工艺标题
- [FRAME_BASE] — 定制镜架起售价（默认：“$540”）。手工醋酸纤维镜架起售价
- [ATELIER_EMAIL] — 私人试戴服务台邮箱（默认：“salon@miterhorn.example”）。虚构的光学沙龙邮箱
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/bespoke-acetate-eyewear-atelier（默认：是；删除此行即可移除）

“页面与区块”下的文案是为默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/bespoke-acetate-eyewear-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
