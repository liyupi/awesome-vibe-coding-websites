> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 移动端极速票据 OCR 扫描报销应用

严格按照以下说明构建本网站。将 [VARIABLES] 替换为你自己的内容；其余全部保持不变。

## 简介
面向 [BRAND]（[WORKSPACE]）打造的移动优先极速票据 OCR 扫描模拟器、自动分类差旅报销账本、互动周期预算环形图与一键批量报销提交应用。在 640px 及以下视口呈现贴边原生移动端外壳，在桌面端则置于利落的无品牌瑞士建筑感移动端展示框架中，并同步显示实时 OCR 遥测。

- 受众：独立顾问、初创公司创始人、远程外勤团队、自由职业者，以及打造极简移动金融与费用工具的产品设计师。
- 目标：让用户模拟一键闪拍扫描票据与光学识别框提取字段、核验明细税额与费用分类标签、通过互动 SVG 环形图追踪周期预算，并将批量报销记录持久化至 localStorage。
- 语气：瑞士静谧工作台清晰感——利落的纸墨层级、等宽表格数字严谨度、光学扫描仪精度与零冗余视觉。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build.sourcemap: false，确保任意子路径静态托管下正常运行且不产出 source map。
  - 在 src/main.tsx 中本地引入 @fontsource/space-grotesk (500, 600, 700)、@fontsource/inter (400, 500, 600, 700) 与 @fontsource/ibm-plex-mono (400, 500, 600)。
  - 将品牌变量、示例扫描票据、初始分类账本记录、费用合规规则与默认成本中心集中管理于 src/content.ts。
  - 在 src/utils/audio.ts 中实现轻量 Web Audio 合成音效工具（首次交互后懒加载解锁 AudioContext：闪拍扫描触发清脆光学快门咔嗒声、切换分类标签播放细腻轻敲声、提交报销批次播放清爽双音核验提示音，并配显眼的静音/开启开关）。
  - 将已保存票据、当前批次勾选项、已提交报销历史与静音偏好以品牌命名空间键持久化至 localStorage。

## 变量
- [BRAND] — 应用品牌名（默认：「瞬账」）。虚构的移动票据扫描与费用报销应用名称。
- [WORKSPACE] — 工作区副标题（默认：「外勤费用账本」）。显示在应用顶栏的简洁工作区或团队账本名称。
- [MEMBER_NAME] — 账户持有人姓名（默认：「林澄」）。关联到已提交报销批次的虚构团队成员姓名。
- [CYCLE_CAP] — 周期预算上限（默认：「$2,400」）。显示在互动预算环形图中的目标支出限额。
- [COST_CENTER] — 默认成本中心编号（默认：「CC-408 产品差旅」）。附加于报销批次的虚构财务成本中心标签。
- [CREDIT] — 在页脚保留一行小号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/mobile-flash-receipt-ocr-scanner-app（默认：保留；删除本行即可移除）

以下「页面与区块」中的示例文案按默认值编写。若你的变量值不同，请按相同长度、语气与结构重写所有标题、段落、标签与画面文案。布局、配色、字体与动效保持不变。
请将全部文案、素材路径与链接集中放在单一内容文件（如 `src/content.ts`）中并按区块索引，方便后续在不改组件代码的前提下替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/mobile-flash-receipt-ocr-scanner-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
