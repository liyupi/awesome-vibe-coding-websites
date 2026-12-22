> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 电影摄影师作品集网站

请严格按照以下说明构建此网站。仅将 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
一个为虚构电影摄影指导（Director of Photography）打造的个人作品集网站。首屏以带上下宽银幕黑边的电影剧照轮播配合缓慢推镜开场；作品列表采用片尾演职员表排布（片名、导演、画幅格式、年份）；独立项目详情页包含剧照网格、纯代码绘制的俯视布光拆解图（机位、主光、辅光、环境实景灯）与器材手记；另设作品集锦（Reel）预览区块、经纪代理与档期联络，以及浏览器本地生成的可下载简历。全部剧照统一采用钨丝暖琥珀高光与青蓝暗部调色；人物仅以背影或剪影入镜。主色为深黑 `#0B0B0C`、钨丝琥珀 `#F2A541` 与冷青暗调 `#1E5F74`。

- 目标受众：正在物色摄影指导的导演、制片人与商业影视制作公司。
- 核心目标：第一屏凭画面质感立住说服力，用布光拆解图展现创作思维，最终促成完整样片索取或简历下载。
- 语气风格：克制、笃定、言简意赅。只讲演职信息、画幅格式与创作缘由，绝不堆砌电影学院式的浮华形容词。

## 技术栈
- 框架：Vite 6 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：motion (MIT)、lucide-react (ISC)、@fontsource/syne (OFL-1.1)、@fontsource-variable/dm-sans (OFL-1.1)、@fontsource/space-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - `vite.config.ts`：`base: './'`，`build.sourcemap: false`，不将 `src/` 中任何文件复制到 `dist/`。
  - `tailwind.config.js`：扩展色板 `black` `#0B0B0C`、`blackSoft` `#151517`、`amber` `#F2A541`、`teal` `#1E5F74`、`tealLight` `#5FB3C9`、`warm` `#EDE6D8`、`grey` `#8C8880`、`line` `#26262A`；字体 `fontFamily.display` 为 `'Syne'`、`fontFamily.sans` 为 `'DM Sans Variable'`、`fontFamily.mono` 为 `'Space Mono'`。
  - `src/components/Letterbox.tsx` 将任意剧照裁切为 2.39:1 宽银幕画幅并配上下深黑遮幅（画框 `aspect-ratio: 2358 / 1080`，图片 `object-cover`）。
  - `src/components/LightingDiagram.tsx` 读取 `content.ts` 数据，以内联 SVG 绘制俯视布光拆解图（置景边界、带视场锥的摄影机、带光束锥的灯位、实景灯、被摄主体）；不引入第三方图表库。
  - 编写轻量 Hash 路由器解析 `location.hash`：`#/`（首页）、`#/work`、`#/work/<slug>`，切换路由时自动滚回顶部。不引入路由库。
  - 全部文案、项目、剧照、布光方案、器材笔记、演职表与简历文本均以强类型对象集中存放于 `src/content.ts`；组件不硬编码任何文案。

## 变量
- [BRAND] — 摄影师姓名（默认：「拉斐尔·门德斯」）
- [CITY] — 常驻城市（默认：「里斯本」）
- [FEATURED_FILM] — 代表作片名（默认：「夜班时刻」）
- [CREDIT] — 在页脚保留一行小号「Template by VibeFather」链接并指向 https://vibefather.ai/t/cinematographer-portfolio-website（默认：yes；删除此行即可移除）

下方「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请按相同的长度、语气和结构重写每一条标题、段落、标签与画面描述；布局、配色、字体与动效保持如下规范不变。
请将所有文案、图片路径与链接集中存放在单一内容文件中（例如 `src/content.ts`），按区块键值组织，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/cinematographer-portfolio-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
