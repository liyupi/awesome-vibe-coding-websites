> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 精准农业光伏太阳能农场演示文稿

完全按照以下描述构建此网站。将 [VARIABLES] 替换为您自己的值；其余内容保持不变。

## 简介
一个锁定视口的 16:9 交互式农业光伏气候基础设施推介演示文稿（[BRAND]，土地效率 '[LAND_EFF]'，节水 '[WATER_SAVE]'，支架净空 '[CANOPY_HEIGHT]'，目标融资 '[FUND_TARGET]'）。将阳光下的植物石灰岩与深橄榄冠层幻灯片，与一个交互式太阳能倾角微气候 SVG 和实时双产出每公顷计算器配对呈现。

- 受众：气候基础设施基金、农业土地信托、公用事业 PPA 买家，以及投资双用途可再生能源的家族办公室。
- 目标：证明抬高式双面太阳能冠层可使每公顷农场收入成倍增长，同时保护特色作物免受极端热浪和干旱影响。
- 基调：植物学瑞士工程专著风格——阳光温暖的石灰岩纸张、深橄榄果园冠层章节、光伏琥珀金色光线，以及节水青绿色遥测。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/cormorant-garamond（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不要使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/cormorant-garamond（500、600、700）、@fontsource/plus-jakarta-sans（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 在 1440x900 桌面端构建一个锁定视口的 16:9 演示引擎（零裁剪或内部滚动条），并在 390x844 移动端提供响应式堆叠演示卡片，支持 ArrowLeft/ArrowRight、Space、G（9 张幻灯片概览网格）、N（演讲者备注抽屉）、F（全屏）以及可点击的进度点。
  - 用确定性精密 SVG 制作所有工程示意图：交互式太阳角度与双面太阳能跟踪器微气候剖面图、双产出公顷经济性图表、4.2m 拖拉机净空立面图以及季节性降温曲线。

## 变量
- [BRAND] — 农光互补开发商名称（默认：“HelioGrove”）。虚构的太阳能农业基础设施品牌
- [LAND_EFF] — 综合土地生产力指标（默认：“164% Land Equivalent Ratio”）。作物 + 能源综合生产力增益
- [WATER_SAVE] — 灌溉蒸发减少量（默认：“-28% Irrigation Water”）。微气候水分节约指标
- [CANOPY_HEIGHT] — 抬高式太阳能结构净空高度（默认：“4.2 m Tractor Clearance”）。允许全套农场设备通行
- [FUND_TARGET] — 融资目标标签（默认：“$42M Project Equity”）。显示在 closing syndicate 幻灯片上
- [CREDIT] — 在页脚保留一个小型 “Template by VibeFather” 链接，指向 https://vibefather.ai/t/precision-agrivoltaic-solar-farm-deck（默认：是；删除此行即可移除）

Pages & Sections 下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/precision-agrivoltaic-solar-farm-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
