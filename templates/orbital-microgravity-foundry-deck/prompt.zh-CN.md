> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 轨道微重力铸造厂演示文稿

请完全按照以下描述构建此网站。将 [VARIABLES] 替换为您自己的值；其余内容保持不变。

## 简报
一份 10 页、16:9 的航空航天技术专著风格融资路演幻灯片，面向 [BRAND]（'[ORBIT_SPEC]'、'[RAISE_BADGE]'、'[CAPSULE_METRIC]'）。将精准的热瓦象牙白（Thermal Tile Ivory）与轨道虚空石板灰（Orbital Void Slate）幻灯片，与一个交互式 1g 对比 10⁻⁶g 晶体纯度模拟器 SVG、一个正交投影自主返回舱剖视图，以及一个实时轨道拼载载荷与单位经济学建模器搭配呈现。

- 受众：深科技航空航天基金、海底通信电缆运营商、药物制剂副总裁，以及机构产业投资者。
- 目标：证明为何自主无人轨道返回舱能将微重力制造转变为高利润的工业供应链，而非载人空间站的科学实验。
- 基调：NASA 阿波罗时代技术专著遇上瑞士航空航天式的清晰——利落的正交投影示意图、零科幻霓虹陈词滥调，以及脚踏实地的载荷经济学。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/inter（OFL-1.1）、@fontsource/fraunces（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不要使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/inter（400、500、600、700）、@fontsource/fraunces（500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 将桌面端 1440x900 视口干净地锁定到零溢出的 16:9 舞台中，支持 Left/Right/Space/Home/End 键、幻灯片概览网格（'G'）、演讲者备注（'N'），以及在 390x844 移动端上的响应式垂直幻灯片序列。

## 变量
- [BRAND] — 轨道铸造公司名称（默认：“Apogee Forge”）。虚构的轨道制造公司
- [BRAND_SLUG] — 小写域名标识（默认：“apogeeforge”）。用于投资者联系邮箱
- [ORBIT_SPEC] — 轨道倾角与微重力规格（默认：“450 km LEO · 10⁻⁶g Free-Flyer Foundry”）。封面工程遥测信息
- [RAISE_BADGE] — 投资轮次页眉标签（默认：“Series A Deep-Tech Brief · $28M”）。封面标签，不含日历年份
- [CAPSULE_METRIC] — 核心舱载荷规格（默认：“85 kg Return Payload · 21-Day Synthesis Run”）。关键任务参数
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/orbital-microgravity-foundry-deck（默认：是；删除此行即可移除）

页面与区块（Pages & Sections）下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/orbital-microgravity-foundry-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
