> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 近地轨道微重力制造路演演示文稿

请严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的内容；其余设计、结构与交互保持不变。

## 简介
一套 10 页 16:9 航天技术专著风路演演示文稿，专为 [BRAND] 打造（「[ORBIT_SPEC]」、「[RAISE_BADGE]」、「[CAPSULE_METRIC]」）。将精密隔热瓦象牙白与轨道深空岩黑页面有机结合，内置可交互的 1g 对比 10⁻⁶g 晶体纯度模拟器 SVG、正交自主返回舱剖面图以及实时轨道拼车发射载荷与单位经济模型。

- 目标受众：航天硬科技投资基金、海底光缆通信运营商、生物制药制剂副总裁以及机构工业投资人。
- 核心目标：严谨论证为何无人自主轨道返回舱能够将微重力制造转化为高毛利的工业供应链，而非局限于载人空间站的科学实验。
- 整体调性：阿波罗时代 NASA 技术专著邂逅瑞士航天工程明晰感——锐利的正交工程制图、零廉价科幻霓虹套路，以及脚踏实地的载荷经济学。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC), @fontsource/inter (OFL-1.1), @fontsource/fraunces (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 务必在 vite.config.ts 中设置 base: './' 与 build.sourcemap: false，确保 dist/index.html 加载相对路径 ./assets/... 脚本与样式表（严禁使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中引入 @fontsource/inter (400, 500, 600, 700)、@fontsource/fraunces (500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500, 600)。
  - 将 1440x900 桌面端视口干净锁定为零溢出的 16:9 舞台，支持 Left/Right/Space/Home/End 快捷键、幻灯片总览网格（'G'）、演讲者备注（'N'），并在 390x844 移动端自适应为纵向幻灯片序列。

## 变量
- [BRAND] — 轨道微重力制造公司名称（默认值：「远地点智造」）。虚构的近地轨道制造企业名
- [BRAND_SLUG] — 小写域名标识（默认值：「apogeeforge」）。用于投资人联系邮箱
- [ORBIT_SPEC] — 轨道高度与微重力参数（默认值：「450 km 近地轨道 · 10⁻⁶g 自由飞卫星工厂」）。封面工程遥测信息
- [RAISE_BADGE] — 融资轮次页眉徽章（默认值：「A 轮硬科技简报 · 2800 万美元」）。不含公历年份的封面胶囊
- [CAPSULE_METRIC] — 核心返回舱载荷参数（默认值：「85 kg 返回载荷 · 21 天在轨合成周期」）。核心任务指标
- [CREDIT] — 在页脚保留一个低调的「Template by VibeFather」链接，指向 https://vibefather.ai/t/orbital-microgravity-foundry-deck（默认：保留；删除此行即可移除）

「页面与区块」下的示例文案均基于默认值编写。如果你的变量取值不同，请对应重写每一处标题、段落、标签与配图内容——保持同等字数长度、语调与结构。布局、配色、字体与动效保持原样不变。
将所有文案、图片路径与链接集中管理在一个内容文件中（例如 `src/content.ts`），并按区块分类键值，方便后续在不改动组件代码的情况下直接替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/orbital-microgravity-foundry-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
