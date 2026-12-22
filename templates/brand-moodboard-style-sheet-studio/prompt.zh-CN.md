> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 品牌情绪板风格表工作台

请严格按照以下描述构建此网站。请将 [VARIABLES] 替换为你自己的值；其余部分保持不变。

## 简介
面向 [BRAND]（虚构的品牌设计师工作台）的快速品牌方向情绪板与单页视觉风格表工作室。在 1440x900 视口首屏即刻打开充满质感触觉的双栏创意工作台：（1）吸顶 56px 顶部操作栏，配备几何色卡徽标 + [BRAND] 字标、3 个一键初始风格方向预设胶囊（「方向 01 · 刊物奢华」/「方向 02 · 瑞士工业」/「方向 03 · 植物手作」）、「导出 2x PNG」按钮（通过纯离屏 HTML5 Canvas 2D 以 2560x1440 分辨率真实渲染当前 16:9 风格展板且零画布污染）、「打印 / 保存 PDF」按钮（横向单页 @media print CSS），以及由 localStorage 持久化的「已存方向 (N)」抽屉按钮；（2）左侧实时方向编辑栏（桌面端 400px，390px 移动端切换为编辑/展板标签页），内设四大标签模块——品牌识别（客户品牌名 [CLIENT_BRAND]、定位标语 [CLIENT_TAGLINE]、方向标题）、色彩体系（5 个可编辑 Hex 取色器，附带自动 WCAG AA/AAA 对比度徽章与占比权重滑块）、字体与材质（切换 3 套内置字体搭配——刊物衬线+无衬线 / 瑞士无衬线+等宽 / 展示体+人文无衬线，并挑选 3 块程序化触感材质片：纸张肌理、拉丝黄铜、长虹玻璃、原麻织物、哑光石材、磨砂黑曜石）、品牌语调与氛围（4 条交互式光谱滑块：克制↔张扬、经典传承↔前卫先锋、温润↔冷静理智、刊物感↔玩趣活泼，另支持可选的本地 FileReader 情绪图块上传）；（3）右侧 16:9 实时演示风格展板，每次微调即时更新，如同一页精品设计机构的客户提案展板，呈现品牌标识锁组与定位、带 Hex/RGB/WCAG 编码的 5 色比例色带、实时字体样张（H1/H2/正文/等宽）、3 块触感材质/情绪瓷砖、迷你 UI 组件预览（采用当前调色板的主按钮 + 徽章 + 卡片）以及品牌语调光谱条；（4）滑出式「已存方向」抽屉，在 localStorage 中预置 3 套客户风格方向，底部附紧凑工作台页脚（[STUDIO_EMAIL]，零日期/年份）。

- 受众：在搭建完整设计系统之前，需要快速就视觉品牌方向达成共识的品牌设计师、自由艺术指导、创意代理机构与创业者。
- 目标：取代繁琐缓慢的幻灯片手工拼贴，提供一款富有质感触觉的专用风格表生成器，完全离线产出可直接交付客户的 16:9 情绪板，并导出清晰 2x PNG 与横向 PDF。
- 调性：富有触感、强艺术指导感、通透明亮、游刃有余——精品设计工作室的匠心案头体验。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中引入 @fontsource/cormorant-garamond (400, 500, 600)、@fontsource/space-grotesk (500, 600, 700)、@fontsource/dm-sans (400, 500, 600) 和 @fontsource/jetbrains-mono (400, 500)。
  - 在 src/lib/exportStyleSheetPng.ts 中将实时 16:9 情绪板风格表精确绘制至 2560x1440 离屏 HTML5 Canvas 2D（完整包含色带、WCAG 对比度标签、字体样张、程序化纹理图案、可选的本地上传图片及语调滑块），确保「导出 2x PNG」离线稳定可用。
  - 内置横向 @media print 样式表（@page { size: 16in 9in landscape; margin: 0; }）以干净输出单页 16:9 展板；通过 localStorage 持久化已存方向。

## 变量
- [BRAND] — 情绪板工作室应用名（默认：「触感情绪板」）。虚构的品牌情绪板与风格表工作室名称
- [CLIENT_BRAND] — 展板默认客户品牌（默认：「墨岚植萃」）。初始风格表展示的虚构客户品牌
- [CLIENT_TAGLINE] — 默认客户定位标语（默认：「汲取冷压海岸植物精华的建筑感香氛配方。」）。凝练的品牌定位语
- [DIRECTION_LABEL] — 初始方向名称（默认：「方向 01 · 静谧编排奢华」）。默认提案方向标题
- [STUDIO_EMAIL] — 工作室联系邮箱（默认：「art@tactileboard.example」）。虚构工作室邮箱
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/brand-moodboard-style-sheet-studio 的小号「Template by VibeFather」链接（默认：保留；删除此行可移除）

「页面与区块」中的文案均针对默认值编写。如果你的变量值不同，请按相同的长度、调性与结构重写所有标题、段落、标签与图片说明。布局、色彩、排版与动效保持原描述不变。
请将所有文案、图片路径和链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/brand-moodboard-style-sheet-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
