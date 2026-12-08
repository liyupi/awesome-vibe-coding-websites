> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 商用 eVTOL 空中出租车融资路演幻灯片

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简报
一份 10 页 16:9 航空航天编辑风格的 eVTOL C 轮投资者演示文稿，面向 [BRAND]，用于扩展 [AIRCRAFT_CODE]（'[ROUND_BADGE]'、'[HERO_SPEC]'）。将飞行手册级的精密排版与交互式 Metro Vertiport Corridor Map（城市空中交通垂直起降场走廊地图）、实时 Aircraft Turnaround & Unit Economics Simulator（飞机周转与单位经济性模拟器）以及 Acoustic Footprint（声学足迹）对比相结合。

- 受众：深科技风险投资基金、主权基础设施投资者、航空公司机队合作伙伴以及机场管理机构。
- 目标：传达无可置疑的航空航天工程纪律、监管认证严谨性，以及高利用率的城市空中出租车单位经济性。
- 基调：瑞士飞行操作手册遇上商用航空简报——极致清晰、遥测数据丰富、零炒作。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不要使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 在 src/index.css 中包含一个专用的 @media print 样式表，隐藏交互式 HUD/模态框/注释，并以精确的 16:9 横向宽高比和 break-after: page 输出全部 10 张幻灯片。

## 变量
- [BRAND] — eVTOL 航空公司名称（默认：“AeroVert”）。虚构的电动空中出租车品牌
- [BRAND_SLUG] — 小写域名标识（默认：“aerovert”）。用于投资者联系邮箱
- [AIRCRAFT_CODE] — 旗舰 eVTOL 机型代号（默认：“VX-400 5-Seat Tilt-Prop”）。虚构的机型名称
- [ROUND_BADGE] — 融资轮次眉标（默认：“Series C · $165M Type Certification”）。机密演示文稿徽标
- [HERO_SPEC] — 主视觉飞行规格标注（默认：“185 mph Cruise · 44 dBA Whisper Rotor”）。标题区的工程实力证明
- [CREDIT] — 在页脚保留一个小的“Template by VibeFather”链接，指向 https://vibefather.ai/t/commercial-evtol-air-taxi-pitch-deck（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/commercial-evtol-air-taxi-pitch-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
