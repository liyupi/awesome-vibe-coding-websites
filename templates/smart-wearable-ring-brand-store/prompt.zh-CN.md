> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 智能戒指品牌商店

严格按照以下规范构建此网站。请将 [VARIABLES] 替换为你自己的内容，其余设计与结构保持不变。

## 简介
为虚构的 5 级钛合金生物健康智能戒指 [BRAND]（[MODEL_NAME]）打造的精工直面消费者（DTC）旗舰品牌商店。首屏以充满张力的满幅暗黑影棚微距主图开篇，搭配专属戒指实拍摄影、实时饰面预览胶囊以及直达预订入口。整站顺滑展开：交互式硬件配置器（在拉丝原色钛、隐曜黑曜石与香槟流金 3 款物理钛合金饰面间切换并同步切换专属棚拍图，选择 6–13 号戒圈尺码或「先免费寄送量指套件」，自由勾选 2 年钛金保障计划，并一键加入持久化于 localStorage 的侧滑预订购物袋）、标志性光学传感器与遥测探索器（交互式 SVG 戒圈剖面架构图，高亮红外 PPG、NTC 体表温度与三轴加速度传感器节点，并联动可切换的睡眠 / 准备度 / 恢复生物节律时间轴模拟器）、陶瓷充电底座与 7 天续航篇章、透明硬件参数对比矩阵，以及经认证佩戴者的真实使用心得。

- 目标受众：消费级硬件初创团队、可穿戴健康品牌、工业设计工作室与奢华 DTC 电子产品首发项目。
- 核心目标：将博物馆级微距硬件摄影与触感十足的配置交互、清晰的日常健康遥测叙事融为一体，驱动高意向预订转化。
- 语气风格：建筑级精密、静谧奢华、充满触感的工程自信——严禁任何医疗治愈宣称，严禁喧闹的打折横幅。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 生成静态文件。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中引入 @fontsource/space-grotesk (400, 500, 600, 700)、@fontsource/dm-sans (400, 500, 700) 和 @fontsource/jetbrains-mono (400, 500)。
  - 将全部文案、变量默认值、3 种戒指饰面的价格与图片映射、量指套件说明、传感器节点参数、3 组全天生物节律档案（睡眠、准备度、恢复）、续航对比行以及佩戴者评价统一集中存放在 src/content.ts 中。
  - 将全部 6 张生成的摄影作品下载至 public/images/，并通过 ./images/<file> 引用。

## 变量
- [BRAND] — 硬件品牌名称（默认值：「喀罗亚」）。虚构可穿戴硬件品牌
- [MODEL_NAME] — 戒指代数型号（默认值：「喀罗亚 Ring 4」）。旗舰智能戒指型号名称
- [HERO_HEADLINE] — 首屏主标题（默认值：「精妙恢复洞察，凝练于 2.6 克精密钛金之中。」）。简洁凝练的旗舰硬件主标语
- [STARTING_PRICE] — 起售零售价（默认值：「¥2,499」）。基础饰面起步价格文本
- [SUPPORT_EMAIL] — 礼宾客服邮箱（默认值：「concierge@karoa.example」）。虚构硬件客户支持邮箱
- [CREDIT] — 在页脚保留小号「Template by VibeFather」链接并指向 https://vibefather.ai/t/smart-wearable-ring-brand-store（默认：yes；删除此行即可移除）

下方「页面与区块」中的文案均基于默认值撰写。若你的变量值不同，请相应重写所有标题、段落、标签与视觉内容，保持相近的字数、语气和结构；布局、色彩、字体与动效则保持规范不变。
请将所有文案、图片路径和链接统一集中存放在一个内容文件中（例如 `src/content.ts`），按区块键名组织，以便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/smart-wearable-ring-brand-store?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
