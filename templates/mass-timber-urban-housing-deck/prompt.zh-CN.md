> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 重木结构城市住宅路演演示文稿

请严格按照下方说明构建此网站。仅将 [VARIABLES] 替换为你自己的内容，其余细节全部保持不变。

## 简介
为 [BRAND]（「[PROJECT_TAG]」，「[CARBON_METRIC]」，「[TARGET_YIELD]」）打造一套 10 页 16:9 温暖建筑美学重木结构城市住宅投资路演演示文稿。将富有触感的黏土与木材建筑专著工艺，与交互式「6–18 层 CLT 重木 vs 现浇混凝土碳排与工期模拟器」以及可点击的混合功能街区平面 SVG 深度融合。

- 目标受众：可持续房地产私募股权机构、城市住房基金、市政规划委员会与气候科技投资人。
- 核心目标：以严密数据证明，精密预制正交胶合木（CLT）能够比传统现浇混凝土更快、更低碳、且以更高风险调整后收益率建造城市中高层住宅。
- 整体调性：建筑设计专著质感邂逅机构级地产承销严谨度——温润、扎实、结构缜密。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 务必在 vite.config.ts 中设置 base: './' 与 build.sourcemap: false，确保 dist/index.html 加载相对路径 ./assets/... 的脚本与样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中引入 @fontsource/fraunces (500, 600, 700)、@fontsource/plus-jakarta-sans (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500, 600)。
  - 在 src/index.css 中配置专用 @media print 打印样式表，隐藏交互式 HUD/弹窗/备注，并以精确 16:9 横版尺寸配合 break-after: page 输出全部 10 页幻灯片。

## 变量
- [BRAND] — 木构开发平台名称（默认：「森筑都市」）。虚构的重木结构住宅开发商名称
- [BRAND_SLUG] — 小写域名标识（默认：「sylvaurban」）。用于投资人联系邮箱
- [PROJECT_TAG] — 开发备忘录眉标（默认：「城市住房基金 · 预制重木结构」）。演示文稿顶部眉标
- [CARBON_METRIC] — 核心气候与工期实证（默认：「隐含碳排放 -58% · 建造工期提速 28%」）。首屏核心影响指标
- [TARGET_YIELD] — 核心承销回报目标（默认：「目标净 IRR 18.8% · 成本收益率 6.4%」）。首屏财务实证
- [CREDIT] — 在页脚保留一个轻巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/mass-timber-urban-housing-deck（默认：是；删除本行即可移除）

下方「页面与区块」中的文案基于默认值编写。如果你的变量值不同，请按相同的长度、调性与结构改写每一处标题、段落、标签与画面说明；布局、配色、字体与动效保持原样。
请将所有文案、图片路径与链接集中存放在单一内容文件中（例如 `src/content.ts`），按区块键值索引，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/mass-timber-urban-housing-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
