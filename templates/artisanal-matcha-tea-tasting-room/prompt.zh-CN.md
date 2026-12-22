> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 手作抹茶品鉴室

请严格按照以下说明构建本网站。将 [VARIABLES] 替换为你自己的内容；其余设计、布局与交互规范保持不变。

## 简介
一座静谧的京都仪式级抹茶品鉴室与单品茶种茶罐精品店，以四张写实摄影级茶席影像为核心视觉，融合交互式单品茶种感官矩阵、实时薄茶（Usucha）/浓茶（Koicha）点茶计时器、支持 localStorage 持久化的茶罐订阅购物袋，以及八席桧木吧台预约抽屉。

- 目标受众：精品茶饮爱好者、酒店餐饮采购、主厨，以及钟情建筑美学、希望预约私密仪式抹茶品鉴或订阅鲜磨单品茶罐的访客。
- 核心目标：通过沉静的编辑叙事、富有触感的摄影画面与真正实用的冲泡指引，促进品鉴吧台预约与 30g 仪式级茶罐的直接购买。
- 语调风格：静谧、从容、富有触感且专业深厚——宛如京都建筑专著与石臼茶磨手记，而非浮夸的养生营销。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - npm install

## 变量
- [BRAND] — 茶室名称（默认：「苍苑茶寮」）。原创日式仪式抹茶品鉴室名称
- [CITY] — 品鉴室所在城市（默认：「京都 · 波特兰」）。单城或双城茶寮据点
- [FOUNDER] — 首席制茶师（默认：「佐藤遥 · 首席石臼制茶师」）。原创创始人与匠人头衔
- [SIGNATURE_CULTIVAR] — 旗舰茶种（默认：「早绿 · 覆下遮荫 28 日」）。主推单品仪式级抹茶
- [TASTING_FLIGHT_PRICE] — 品鉴席位价格（默认：「¥310」）。三道式吧台品鉴套餐每位价格
- [CREDIT] — 在页脚保留一个低调的「Template by VibeFather」链接，指向 https://vibefather.ai/t/artisanal-matcha-tea-tasting-room（默认：保留；删除此行即可移除）

「页面与区块」中的文案均基于上述默认值撰写。如果你的变量值不同，请按同等字数、语调与结构改写所有标题、段落、标签与画面说明；布局、配色、字体与动效规范保持不变。
请将所有文案、图片路径与链接集中在同一个内容文件（例如 `src/content.ts`）中并按区块分键管理，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/artisanal-matcha-tea-tasting-room?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
