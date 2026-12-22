> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 手工海岸葡萄园庄园演示文稿

请严格按照以下说明构建本网站。将 `[VARIABLES]` 替换为你自己的内容，其余部分保持不变。

## 简介
一套 10 页 16:9 交互式地中海海岸有机葡萄园与雕凿石灰岩酒窖募资/配额演示文稿，以四幅沐浴阳光与暮色的庄园实景摄影为核心锚点，支持键盘/触控/网格缩略图导航、可折叠演讲者备注、交互式「单一地块风土剖面图」页、交互式「容器陈酿对比器」页、「藏家配额计算器」页，以及完整演示文稿 PDF 打印导出。

- 目标受众：精品葡萄酒藏家、侍酒师买手、高端酒店餐饮合作伙伴，以及评估精品海岸葡萄园与酒窖配额的农业庄园投资人。
- 核心目标：在富有触感、影院级质感的 16:9 浏览器演示文稿中，从容呈现风土溯源、建筑级酒窖工艺与稀缺配额经济学。
- 整体调性：日光微醺、克制内敛、兼具农艺底蕴与建筑秩序——根植于白垩岩土壤、海盐微风、陶土双耳瓶以及耐心低干预的手工酿造。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - `npm install`

## 变量
- [BRAND] — 葡萄园庄园名称（默认：“白垩岭酒庄”）。虚构的地中海有机海岸葡萄园庄园名
- [ESTATE_REGION] — 海岸葡萄酒产区（默认：“利古里亚石灰岩海岸”）。地中海海岸丘陵或临海山脊产区
- [WINEMAKER] — 庄园酿酒师（默认：“埃琳娜·莫雷蒂，庄园首席酿酒师”）。虚构的首席酿酒师姓名与头衔
- [CASE_ALLOCATION_PRICE] — 六支木箱配额起价（默认：“¥5,600”）。6 支装藏家木箱的起售价
- [RELEASE_LABEL] — 招股/配额册发布标识（默认：“第九批发行 · 藏家与伙伴专册”）。不带公历年份的永恒采收发行标签
- [CREDIT] — 在页脚保留一处小巧的“Template by VibeFather”链接指向 https://vibefather.ai/t/artisanal-coastal-vineyard-estate-deck（默认：保留；删除本行即可移除）

下方「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请按相同的字数篇幅、语调与结构改写所有标题、段落、标签与画面文案。布局、配色、字体与动效保持不变。
请将所有文案、图片路径与链接集中保存在单个内容文件（例如 `src/content.ts`）中并按区块索引，以便后续替换内容时无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/artisanal-coastal-vineyard-estate-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
