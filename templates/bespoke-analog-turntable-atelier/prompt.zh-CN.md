> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 定制模拟唱机工坊

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 打造的建筑工业奢华精密模拟专题专著，[BRAND] 是一家虚构的实心板岩与磷青铜参考级转盘工坊，位于 [WORKSHOP_CITY]。页面开场即进入一个阳光充沛的暖色洞石与胡桃木格栅聆听主视觉区，核心是一座雕塑感的哑光深色板岩与拉丝磷青铜皮带驱动转盘，配钛金属唱臂（./images/hero-slate-bronze-tturntable.webp），左侧以整洁的暖色洞石抹灰留白衬托 Syne/DM Sans 与 JetBrains Mono 字体、转盘质量规格，以及通往交互式循迹几何工作室与规格档案抽屉的主要操作入口。页面依次流经标志性交互式转盘惯量与唱臂循迹几何工作室（可选择底座架构 Monolith Slate & Bronze / Layered Composite & Aluminum / Dual-Arm Reference Deck、唱臂有效长度 9-Inch Gimbal / 10.5-Inch Oil-Damped / 12-Inch Transcription，以及唱头顺服度 Low-Compliance MC / Medium-Compliance Reference，同时实时绘制双 SVG 模拟工程可视化图，展示 (1) 在 60mm–146mm 音槽半径范围内的 Baerwald 零点循迹误差曲线 deg/mm，以及 (2) 唱臂-唱头系统共振峰值 Hz 与转盘转动惯量 kg·cm²，并附上底座质量 kg、抖晃率 %，以及带有“Save Deck Spec to Dossier”的自定义报价，保存于 localStorage）、三盘参考级工程与聆听室档案（Walnut-Slat Acoustic Listening Room、Titanium Gimbal Bearing & Phosphor-Bronze Counterweight、Machined Record Stabilizer & Slate Plinth）、轴承研磨与微槽工艺规程（./images/bronze-platter-bearing-spindle.webp 与 ./images/stylus-vinyl-microgrooves-macro.webp），以及私人聆听室与定制洽谈台。

- 受众：参考级模拟音响发烧友、工业设计收藏家、建筑聆听室设计师与母带工程师。
- 目标：彰显亚微米级流体动压青铜轴承、高惯量转盘的静谧，以及经数学验证的唱臂循迹对准，同时将聆听者转化为私人试听与定制转盘委托。
- 基调：精确、安静、整体如一、触感鲜明——瑞士-日本钟表级加工工艺与宁静声学建筑的相遇。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/cormorant-garamond（OFL-1.1）、@fontsource/dm-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/cormorant-garamond（400、500、600）、@fontsource/dm-sans（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 将所有品牌变量、3 种底座架构、3 种唱臂长度及其 SVG Baerwald 循迹误差曲线（60mm-146mm）和共振曲线（Hz）、2 种唱头顺服度、3 块参考转盘和 4 个加工阶段保留在 src/content.ts 中。
  - 将所有 6 张生成的图片下载到 public/images/ 中，并通过 ./images/<file> 引用。

## 变量
- [BRAND] — 转盘工坊名称（默认：“Plinth & Gimbal”）。虚构的精密模拟转盘工程工坊名称
- [WORKSHOP_CITY] — 机加工工坊所在城市（默认：“Winterthur & Nagano”）。虚构的瑞士-日本精密工坊城市
- [HERO_HEADLINE] — 主视觉标题（默认：“Solid slate and phosphor bronze machined to silent rotational stillness.”）。8-11 个词的精密模拟转盘标题
- [DECK_BASE] — 起始参考转盘价格（默认：“$18,400”）。定制模拟转盘建造的起始价格
- [WORKSHOP_EMAIL] — 听音室服务台邮箱（默认：“bench@plinthgimbal.example”）。虚构的模拟转盘工坊邮箱
- [CREDIT] — 在页脚保留一个小号“Template by VibeFather”链接，指向 https://vibefather.ai/t/bespoke-analog-turntable-atelier（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/bespoke-analog-turntable-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
