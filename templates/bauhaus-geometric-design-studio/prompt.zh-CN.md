> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 包豪斯几何设计工作室

请严格按照下方规范构建此网站。将其中的 [VARIABLES] 替换为你自己的内容，其余布局、配色、字体与交互细节保持不变。

## 简介
为位于 [CITY] 的 [BRAND] 打造一座博物馆级、富有生命力的包豪斯功能主义设计工作室与动态海报铸字工坊网站。整站以暖象牙制图纸（#F5F2EA）为底，搭配纯黑（#111111）结构分割线、严苛的 0px 建筑直角，以及信号朱红（#D62828）、包豪斯钴蓝（#1D4ED8）、镉黄（#EAB308）三原色几何色块。融合可交互几何主视觉构成、支持本地 2x 高清 PNG 导出的浏览器端包豪斯海报编排器、可调参数的动态几何字体标本实验室、三原色形态与材质哲学矩阵、带侧滑审阅抽屉的工作室作品档案，以及带顶部静音开关的手势触发 Web Audio 机械咔嗒声反馈。

- 目标受众：设计总监、独立平面设计师、建筑策展人、创意技术开发者，以及希望委托现代主义视觉识别系统或研习三原色网格工艺的设计系统团队。
- 核心目标：通过可亲手操作的工作室工具展现严谨的几何功能主义——让访客在线编排并导出清晰展览海报、实时测试字体几何结构、检视归档设计印版，并提交项目委托需求。
- 品牌语气：建筑化、果断、克制且逻辑清晰——使用具体的网格尺寸、几何比例与工坊级参数，杜绝空洞营销话术与任何公历年份。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS v4
- 依赖库：@tailwindcss/vite (MIT)、lucide-react (ISC)、@fontsource/jost (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`build.sourcemap: false`，并同时启用 `@tailwindcss/vite` 与 `@vitejs/plugin-react` 插件。
  - 在 `src/main.tsx` 中直接引入 `@fontsource/jost`（500、600、700）、`@fontsource/dm-sans`（400、500、700）与 `@fontsource/jetbrains-mono`（400、500），确保全部字体 100% 自托管打包进 `dist/`。
  - 在 `src/index.css` 中定义与「设计规范」章节完全一致的 CSS 自定义属性与 Tailwind v4 `@theme` 令牌，并在所有界面元素上强制执行 `border-radius: 0px`。
  - 将全部页面文案、海报预设、作品档案数据、材质规格与联络信息集中存放在 `src/content.ts` 中并按区块键值组织，确保替换 [VARIABLES] 时整站同步更新。
  - 编写独立的 `src/audio.ts` 模块，纯代码通过 Web Audio API 合成柔和的机械棘轮嘀嗒与快门轻响（仅在用户首次点击或按键后惰性初始化 AudioContext，绝不自动播放，并由顶部常驻静音开关控制）。

## 变量
- [BRAND] — 设计工作室与海报铸字工坊名称（默认值：「音构魏玛设计工坊」）。虚构现代主义设计工作室名，用于顶部字标、首屏、海报编排器默认标题与页脚。
- [TAGLINE] — 首屏核心设计主张（默认值：「形式服从结构：动态海报工坊与空间视觉系统」）。展示在首屏的凝练建筑设计宣言。
- [CITY] — 工作室所在城市（默认值：「魏玛」）。用于顶部坐标铭牌、工坊版权说明与联络区块。
- [PRIMARY_CTA] — 首屏主按钮文案（默认值：「进入海报编排器」）。平滑滚动至交互式海报编排工作台。
- [STUDIO_EMAIL] — 虚构工作室委托邮箱（默认值：「atelier@klangwerk-weimar.example」）。请使用虚构 `.example` 域名。
- [CREDIT] — 在页脚保留一行小字“Template by VibeFather”，链接指向 https://vibefather.ai/t/bauhaus-geometric-design-studio（默认开启；删除本行即可移除）

下方「页面与区块」中的示例文案基于默认值编写。如果你替换了变量值，请将全部标题、段落、标签与画面信息同步改写为匹配你业务的内容——保持同等长度、语气与结构；布局、色彩、字体与动效严格按规范保留。
请将全部文案、图片路径与链接集中维护在一个内容文件（例如 `src/content.ts`）中并按区块索引，方便后续只改数据不碰组件。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/bauhaus-geometric-design-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
