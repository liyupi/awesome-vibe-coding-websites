> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 机械针轮计算器实验室

请严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的值，其余内容保持不变。

## 简介
一款博物馆收藏级触感复古黄铜与哑光烤漆机械针轮计算器（[BRAND]，型号规格「[MODEL_CODE]」，机身漆面「[DEFAULT_FINISH]」）。完整还原 8 位拨杆置数寄存器、13 位结果累加器、8 位转数计数器、可横向移位的小数滑架、可旋转黄铜摇柄、基于 Web Audio 的机械棘轮声效与溢出铜铃，以及交互式手摇乘法教学和纸带运算审计卷。

- 目标受众：工业设计爱好者、数学与计算史发烧友、创意技术工程师，以及钟爱实体机械拟真交互的探索者。
- 目标：还原手摇真实旋转式机械计算器的纯粹触感乐趣，让用户直观见证多位数乘法如何仅靠齿轮转动与滑架移位完成。
- 语调：中世纪北欧/德式精密机械美学——哑光褶皱铸铁烤漆、温润缎面精铣黄铜拨杆、象牙色镌刻数字滚轮与胡桃木制图台边框。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中始终设置 `base: './'` 和 `build.sourcemap: false`，确保 `dist/index.html` 加载相对路径 `./assets/...` 脚本和样式表（绝不使用绝对路径 `/assets/...`）。
  - 在 `src/main.tsx` 中引入 `@fontsource/cormorant-garamond`（500、600、700）、`@fontsource/inter`（400、500、600）和 `@fontsource/jetbrains-mono`（400、500、600）。
  - 实现真实精确的针轮机械算术引擎（`src/lib/pinwheelEngine.ts`）：8 位设置寄存器、滑架位次（`0–5`，对应将置数乘以 `10^carriage`）、13 位结果累加寄存器（`0` 至 `9,999,999,999,999`，含真实借位下溢/进位上溢回绕并触发黄铜铃声！）、8 位转数计数器（忠实还原真实旋转计算器：正向 `+` 转数以象牙白显示，反向 `-` 转数以朱红显示！）、蝶形螺母寄存器清零钮，以及完整键盘快捷键（`+`/`Enter` 正摇加法、`-` 反摇减法、`[`/`]` 滑架左右移位、`0–9` 拨杆直接置数）。
  - 使用 Web Audio API 合成逼真的短促金属棘轮摇动声、拨杆滑动与滑架定位的清脆卡顿声，以及寄存器溢出/借位回绕时的温润共振黄铜铃谐波（首次点击后平稳解锁音频上下文，并配静音开关）。

## 变量
- [BRAND] — 机械计算器铭牌名称（默认：「算轮仪」）。虚构的复古精密计算机制造品牌
- [MODEL_CODE] — 黄铜铭刻型号规格（默认：「IX 型 · 8×8×13」）。机身上镌刻的寄存器位数规格
- [DEFAULT_FINISH] — 默认机身烤漆配色（默认：「曜石烤漆与缎面黄铜」）。初始机身配色方案
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/mechanical-pinwheel-calculator-lab 的小型「Template by VibeFather」链接（默认：yes；删除此行即可移除）

「页面与区块」中的文案均针对默认值编写。如果你的变量值不同，请按相同的长度、语调和结构改写每一处标题、段落、标签和配图；布局、配色、字体与动效保持如下描述不变。
将所有文案、图片路径和链接集中存放在单个内容文件中（例如 `src/content.ts`），按区块键值索引，方便后续在不改动组件的情况下替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/mechanical-pinwheel-calculator-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
