> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 手工海岸葡萄园庄园演示文稿

完全按照以下描述构建此网站。将 [VARIABLES] 替换为您自己的值；其余内容保持不变。

## 简报
一套 10 页、16:9 的互动式地中海海岸有机葡萄园与雕凿石灰岩酒窖招股说明书演示文稿，以四张阳光充沛与暮色时分的照片为核心，支持键盘/触摸/网格导航、可折叠的演讲者备注、一张互动式单一地块风土地图幻灯片、一张容器陈酿比较器幻灯片、一张藏家配额计算器幻灯片，以及整套演示文稿的 PDF 打印导出。

- 受众：精品葡萄酒藏家、侍酒师买手、酒店业合作伙伴，以及正在评估一座精品海岸葡萄园与酒窖配额的农业庄园投资者。
- 目标：在一个富有触感、影院级质感的 16:9 浏览器演示文稿中，呈现风土渊源、建筑级酒窖工艺与稀缺配额经济学。
- 基调：阳光温润、克制内敛、兼具农业与建筑气质——扎根于白垩土、海盐风、陶土双耳瓶与耐心的低干预工艺。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/cormorant-garamond（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/ibm-plex-mono（OFL-1.1）
- 构建：`npm run build` → `dist` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - npm install

## 变量
- [BRAND] — 葡萄园庄园名称（默认：“Tenuta Calce”）。虚构的地中海有机海岸葡萄园庄园
- [ESTATE_REGION] — 海岸葡萄酒产区（默认：“Ligurian Limestone Coast”）。地中海海岸丘陵或海脊
- [WINEMAKER] — 庄园酿酒师（默认：“Elena Moretti, Estate Vigneron”）。虚构的首席酿酒师姓名与头衔
- [CASE_ALLOCATION_PRICE] — 六瓶配额价格（默认：“$780”）。6 瓶收藏级木箱的起价
- [RELEASE_LABEL] — 招股书发布标签（默认：“Release IX · Collector & Partner Deck”）。不标年份的采收发布标签（不含日历年）
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/artisanal-coastal-vineyard-estate-deck（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/artisanal-coastal-vineyard-estate-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
