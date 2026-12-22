> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 海上巨藻蓝碳演示文稿

严格按照以下说明构建该网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND]（「[OCEAN_SITE]」、「[RAISE_BADGE]」、「[YIELD_METRIC]」）打造一套 10 页 16:9 海道测量图风格的远海巨藻蓝碳农场融资演示文稿。以深海大西洋暗渊与航海象牙白纸面交替呈现，并内置交互式水深营养盐上升流 SVG 探索器、潜没式张力腿锚泊阵列剖面图，以及实时碳信用与生物刺激素双引擎营收 IRR 测算模型。

- 目标受众：气候基础设施投资机构、海事项目融资方、企业碳移除（CDR）采购方及可持续农业合作伙伴。
- 核心目标：直观论证由波浪驱动深层营养盐上升流赋能的自动化远海巨藻阵列，如何同时实现可规模化、可核查的蓝碳移除与高毛利农用生物刺激素营收。
- 语气风格：水文海图专著美学——细腻的等深线线条、克制的航海黄铜色点缀、澄澈的海洋翡翠绿与机构级单位经济模型。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 生成静态文件。无后端、无服务端代码、无外部 API。
- 配置要求：
  - 务必在 vite.config.ts 中设置 base: './' 与 build.sourcemap: false，确保 dist/index.html 通过相对路径 ./assets/... 加载脚本与样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中引入 @fontsource/fraunces（500、600、700）、@fontsource/plus-jakarta-sans（400、500、600、700）与 @fontsource/jetbrains-mono（400、500、600）。
  - 在 1440x900 桌面端严格锁定为零溢出的 16:9 演示舞台，支持方向键 Left/Right、Space、Home、End 翻页、幻灯片总览网格（`G`）与演讲者备注（`N`）；在 390x844 移动端自适应为清爽的纵向堆叠幻灯片流。

## 变量
- [BRAND] — 远海巨藻气候科技公司名称（默认：「远洋藻业 PelagicFrond」）。虚构的海洋蓝碳公司名
- [BRAND_SLUG] — 小写域名标识（默认：「pelagicfrond」）。用于投资者联系邮箱
- [OCEAN_SITE] — 远海海域坐标与水深（默认：「法罗-设得兰陆架 · 北纬 59° · 水深 320m」）。封面海图遥测信息
- [RAISE_BADGE] — 融资轮次徽章（默认：「A 轮气候基建融资 · $26M」）。不含日历年份的封面胶囊
- [YIELD_METRIC] — 核心生物量与固碳指标（默认：「165 t/ha 湿巨藻 · 42 tCO₂e / 公顷 / 周期」）。核心海洋农艺产出
- [CREDIT] — 在页脚保留一个低调的「Template by VibeFather」链接，指向 https://vibefather.ai/t/offshore-kelp-blue-carbon-deck（默认：开启；删除本行即可移除）

「页面与区块」中的文案均按默认值编写。如果你的变量值不同，请按相同长度、语气与结构重写每一处标题、段落、标签与视觉内容。布局、配色、字体与动效保持不变。
将所有文案、图片路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/offshore-kelp-blue-carbon-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
