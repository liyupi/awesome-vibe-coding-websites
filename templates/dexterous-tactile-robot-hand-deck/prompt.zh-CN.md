> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 灵巧触觉机械手演示文稿

请严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的值，其余内容保持不变。

## 简介
一套面向 [BRAND] 的 10 页 16:9 阳极氧化硬件专著风 20 自由度（20-DOF）灵巧触觉机械手路演演示文稿（核心规格「[HARDWARE_SPEC]」、融资标识「[RAISE_BADGE]」、商业回报「[PAYBACK_METRIC]」）。内置交互式 20-DOF 肌腱抓取与指尖触觉压力热力图 SVG、前臂绳驱结构剖面蓝图，以及实时多班次工厂自动化回本周期测算器。

- 目标受众：硬科技机器人基金、汽车与电子装配副总裁、物流自动化负责人及具身智能研究员。
- 目标：以清晰的班次级回本数学证明，为何类人尺度的触觉力反馈能解锁刚性平行夹爪无法胜任的 70% 工厂装配工序。
- 语调：瑞士精密医疗/机器人硬件质感——纯净陶瓷白画布、精准牛顿/毫秒级遥测数据、外科手术般锐利的朱红力控标注，杜绝任何科幻陈词滥调。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中始终设置 `base: './'` 和 `build.sourcemap: false`，确保 `dist/index.html` 加载相对路径 `./assets/...` 脚本和样式表（绝不使用绝对路径 `/assets/...`）。
  - 在 `src/main.tsx` 中引入 `@fontsource/inter`（400、500、600、700）和 `@fontsource/jetbrains-mono`（400、500、600）。
  - 在 1440x900 桌面视口中严格锁定零溢出 16:9 演示舞台，支持左/右方向键、空格、Home/End 翻页、幻灯片总览网格（`G`）、演讲者备注（`N`），并在 390x844 移动端自适应为纵向滑页序列。

## 变量
- [BRAND] — 触觉机械手公司名称（默认：「灵触智手」）。虚构的触觉机器人初创品牌
- [BRAND_SLUG] — 小写域名标识（默认：「kinetigrip」）。用于投资人联系邮箱
- [HARDWARE_SPEC] — 核心自由度与触觉传感器遥测参数（默认：「20 主动自由度 · 0.05 N 触觉灵敏度 · 1 kHz」）。封面硬件参数条
- [RAISE_BADGE] — 融资轮次徽章（默认：「A 轮工业简报 · 2,800 万美元」）。不含年份的顶栏胶囊标签
- [PAYBACK_METRIC] — 商业部署实证指标（默认：「双班制 9.4 个月回本 · 420g 整手质量」）。关键单位经济性读数
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/dexterous-tactile-robot-hand-deck 的小型「Template by VibeFather」链接（默认：yes；删除此行即可移除）

「页面与区块」中的文案均针对默认值编写。如果你的变量值不同，请按相同的长度、语调和结构改写每一处标题、段落、标签和配图；布局、配色、字体与动效保持如下描述不变。
将所有文案、图片路径和链接集中存放在单个内容文件中（例如 `src/content.ts`），按区块键值索引，方便后续在不改动组件的情况下替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/dexterous-tactile-robot-hand-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
