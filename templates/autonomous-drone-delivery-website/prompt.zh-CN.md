> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 自主无人机配送网站

严格按照以下说明构建本网站。将 `[VARIABLES]` 替换为你自己的内容；其余设计、布局与规范保持不变。

## 简介
为虚构的自主医疗与偏远地区冷链无人机配送运营商 [BRAND]（旗舰机型 [AIRFRAME_NAME]）打造的现代 B2B 与市政航空网站。首屏呈现一幅极具震撼力的黄金时刻山地航空摄影作品：一架流线型白色碳纤维复合材质 VTOL 配送无人机在高山峡谷上空平稳升空，搭配 Space Grotesk 展示字体，并直达标志性的「交互式航线走廊覆盖模拟器」。在模拟器中，医院物流负责人可选择 3 座区域调度中心之一（峡谷区域枢纽、海岸渡口枢纽、高地医疗基地），在精细绘制的等高线地形 SVG 航图上点选目标乡村诊所，并拖动冷链载荷重量滑块（0.5 kg 至 4.5 kg）——系统将动态演示抛物线飞行轨迹，实时重算自主航线预计抵达时间（ETA）与山路货车 ETA 对比（例如 11 分钟对比 64 分钟）、单次能耗（kWh）、电池余量百分比以及每 100 架次减少的碳排放量（CO2）。网站还包含交互式机体遥测与冗余架构蓝图、声学噪声对比图表（40m 高度下 62 dB 对比柴油配送货车与医疗直升机）、3 组合作区域医疗网络案例研究，以及持久化至 localStorage 的市政试点部署咨询抽屉。

- 目标受众：自主航空初创企业、医院物流总监、乡村医疗网络以及市政交通规划部门。
- 核心目标：将博物馆级航空航天工业摄影与可信、可交互的航线走廊投资回报及省时模拟器相结合，促使区域医疗负责人推进试点部署。
- 语气风格：沉稳的瑞士—北欧航空工程气质、清晰的人道主义医疗表达，杜绝军事化或浮夸营销陈词。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态文件输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中引入 @fontsource/space-grotesk (400, 500, 600, 700)、@fontsource/dm-sans (400, 500, 700) 与 @fontsource/jetbrains-mono (400, 500)。
  - 将全部文案、变量默认值、3 座调度中心、6 座目标诊所及其真实感距离与陆空耗时换算公式、机体遥测规格、噪声对比柱状数据以及 3 组合作诊所案例集中存放在 src/content.ts 中。
  - 将全部 6 张生成的航空摄影图下载至 public/images/，并通过 ./images/<file> 引用。

## 变量
- [BRAND] — 航空公司名称（默认：「云层翼航」）。虚构的自主医疗无人机运营商
- [AIRFRAME_NAME] — 旗舰 VTOL 机型名称（默认：「SW-4 医翼 VTOL」）。虚构的自主货运无人机型号
- [HERO_HEADLINE] — 首屏编辑标题（默认：「十一分钟穿越高山走廊，送达冷链检验样本。」）。7-12 字干练物流标题
- [CRUISE_RANGE] — 往返航程指标（默认：「110 km 航程」）。自主飞行航程参数
- [CONTACT_EMAIL] — 市政合作邮箱（默认：「corridors@stratawing.example」）。虚构的 B2B 合作联络邮箱
- [CREDIT] — 在页脚保留一处小号「Template by VibeFather」链接并指向 https://vibefather.ai/t/autonomous-drone-delivery-website（默认：保留；删除本行即可移除）

「页面与区块」中的文案均基于默认值编写。若你使用了不同的变量值，请同步重写所有标题、段落、标签与配图描述，并保持同等篇幅、语气与结构；布局、配色、字体与动效须严格遵循下文规范。
将全部文案、图片路径和链接统一存放在单个内容文件（例如 `src/content.ts`）并按区块键值组织，以便后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/autonomous-drone-delivery-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
