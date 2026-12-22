> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 城市电动货运车队路演 PPT

请严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的值，其余内容保持不变。

## 简介
一套面向 [BRAND] 的 10 页 16:9 瑞士工业出行风城市电动货运车队路演演示文稿（车辆规格「[FLEET_SPEC]」、融资标识「[RAISE_BADGE]」、单票优势「[UNIT_EDGE]」）。内置交互式柴油厢货 vs 电动货运四轮车站点密度 SVG 对比器、滚装模块化货舱蓝图，以及实时单票城市车队单位经济性测算模型。

- 目标受众：城市出行风险投资机构、欧洲城市物流运营商、电商履约总监与绿色市政车队规划师。
- 目标：证明带防雨顶篷的四轮电动货运车搭配 45 秒换电站，为何在配送速度、单票成本与零排放进城路权上全面超越传统柴油厢货。
- 语调：瑞士工业实用主义精密感——清透雪花石膏画布、刀锋般利落的曜石黑底盘工程图、充满活力的信号电光绿高亮，以及透明扎实的单票账本计算。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中始终设置 `base: './'` 和 `build.sourcemap: false`，确保 `dist/index.html` 加载相对路径 `./assets/...` 脚本和样式表（绝不使用绝对路径 `/assets/...`）。
  - 在 `src/main.tsx` 中引入 `@fontsource/inter`（400、500、600、700）和 `@fontsource/jetbrains-mono`（400、500、600）。
  - 在 1440x900 桌面视口中将舞台严格锁定为零溢出 16:9 比例，支持左/右方向键、空格、Home/End 翻页、幻灯片总览网格（`G`）、演讲者备注（`N`），并在 390x844 移动端自适应为纵向滑页序列。

## 变量
- [BRAND] — 城市电动货运车队品牌（默认：「轻驰四轮」）。虚构的零排放城市物流公司
- [BRAND_SLUG] — 小写域名标识（默认：「kargoquad」）。用于车队合作联系邮箱
- [FLEET_SPEC] — 核心车辆与换电遥测参数（默认：「280 kg 欧标货舱 · 45 秒换电 · 非机动车道合规」）。封面硬件参数条
- [RAISE_BADGE] — 融资轮次顶栏徽章（默认：「A 轮城市车队简报 · 1,600 万欧元」）。不含日历年份的顶栏胶囊标签
- [UNIT_EDGE] — 核心单票成本优势（默认：「单票 €1.38 vs 柴油厢货 €2.74 · 24 站/小时」）。关键经济性标题
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/urban-e-cargo-fleet-pitch-deck 的小型「Template by VibeFather」链接（默认：yes；删除此行即可移除）

「页面与区块」中的文案均针对默认值编写。如果你的变量值不同，请按相同的长度、语调和结构改写每一处标题、段落、标签和配图；布局、配色、字体与动效保持如下描述不变。
将所有文案、图片路径和链接集中存放在单个内容文件中（例如 `src/content.ts`），按区块键值索引，方便后续在不改动组件的情况下替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/urban-e-cargo-fleet-pitch-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
