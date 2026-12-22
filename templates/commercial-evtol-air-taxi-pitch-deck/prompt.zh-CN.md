> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 商用 eVTOL 空中出租车融资路演

请严格按照以下说明构建此网站。请将所有 [VARIABLES] 替换为你自己的内容；其余设计、结构与交互请完整保留。

## 简介
为推进 [AIRCRAFT_CODE] 规模化量产的 [BRAND] 打造的 10 页 16:9 航空杂志风 eVTOL C 轮融资路演文稿（「[ROUND_BADGE]」，「[HERO_SPEC]」）。将瑞士飞行操作手册般的精密排版与交互式都市垂直起降场航廊地图、实时单机周转与单位经济模型模拟器以及声学噪声轮廓对比融为一体。

- 目标受众：硬科技风险投资基金、主权基础设施投资者、航空公司机队合作伙伴及机场管理机构。
- 目标：清晰传递毫不含糊的航空工程纪律、适航审定严谨度与高利用率城市空中出租车单位经济模型。
- 语调：瑞士飞行运行手册与商用航空简报的结合——利落精准、遥测信息丰富、零浮夸噱头。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中始终设置 base: './' 与 build.sourcemap: false，确保 dist/index.html 通过相对路径 ./assets/... 加载脚本和样式（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中引入 @fontsource/space-grotesk (500, 600, 700)、@fontsource/inter (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500, 600)。
  - 在 src/index.css 中编写专用 @media print 样式表，打印时隐藏交互 HUD/弹窗/备注，并以精确 16:9 横向比例通过 break-after: page 分页输出全部 10 页幻灯片。

## 变量
- [BRAND] — eVTOL 航空品牌名称（默认：「青翼航空」）。虚构的电动空中出租车品牌
- [BRAND_SLUG] — 小写域名标识（默认：「qingyi」）。用于投资者联系邮箱
- [AIRCRAFT_CODE] — 旗舰 eVTOL 机型代号（默认：「VX-400 五座倾转旋翼机」）。虚构的飞行器型号
- [ROUND_BADGE] — 融资轮次眉标（默认：「C 轮 · 1.65 亿美元型号合格审定」）。机密路演徽章
- [HERO_SPEC] — 核心飞行指标（默认：「185 mph 巡航 · 44 dBA 静音旋翼」）。头条工程实力证明
- [CREDIT] — 在页脚保留一个小巧的 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/commercial-evtol-air-taxi-pitch-deck（默认：是；删除此行即可移除）

「页面与区块」中的文案基于默认值编写。如果你的变量值不同，请按相同的篇幅、语调与结构重写所有标题、段落、标签与配图描述；布局、色彩、字体与动效保持不变。
请将所有文案、图片路径与链接集中在同一个内容文件（例如 `src/content.ts`）中并按区块分键管理，以便后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/commercial-evtol-air-taxi-pitch-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
