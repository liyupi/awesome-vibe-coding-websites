> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 新年时间胶囊信件密匣

严格按照以下规格构建本网站。将文中的 `[VARIABLES]` 替换为你自己的内容；其余设计、布局、色彩、字体与交互保持不变。

## 简介
构建 `[BRAND]`，一座博物馆级典藏机械黄铜密码盘新年时间胶囊与致未来书信密匣工坊。访客可在仿手工纯棉毛边信笺上撰写走心书信、三条年度承诺与珍藏意象标签，挑选流金或朱红火漆蜡印与专属浮雕纹章，拨动带 Web Audio 真实机械棘轮声效的交互式旋钮黄铜密码盘完成封缄上锁，并将完整密匣编码为独立自包含的 `#capsule=` URL 哈希链接分享给收信人（内置实时动态解锁倒计时与仪式感碎蜡启封动效），同时支持导出打印级 2x PNG 典藏信笺卡片与干净的 `@media print` 实体打印版信件。

- 目标用户：重视仪式感的送礼者、手账记录者、伴侣、家人与创意工作室，用于制作难忘的数字新年致未来书信珍藏或互动定时问候。
- 产品目标：打造触手可及的静奢文房与制表工坊书桌体验——首屏即呈现排布考究的纯棉书信折页与精致的旋转黄铜密码盘，顺畅串联「撰写书信 → 封缄密匣 → 碎蜡启封」完整仪式，零后端还原 `#capsule=` 分享链接，并输出高清典藏 PNG 与可直接保存 PDF 的打印信笺。
- 品牌语气：克制优雅的欧式精装书房与古典钟表工坊——暖阳纯棉纸、明线暗胡桃木皮桌垫、放射拉丝黄铜五金、温润熔融火漆，以及真挚从容的书信文风。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build.sourcemap: false`，确保静态产物可在任意子路径下无损部署且不输出 source maps。
  - 在 `src/main.tsx` 中引入自托管字体 `@fontsource/cormorant-garamond`（400、500、600、700、400-italic、600-italic）、`@fontsource/plus-jakarta-sans`（400、500、600、700）与 `@fontsource/ibm-plex-mono`（400、500、600），保证 DOM 排版与 2x 离线 HTML5 Canvas 典藏 PNG 导出均能离线渲染一致字形。
  - 将所有默认品牌变量、3 套预写典藏书信预设、默认年度承诺、珍藏意象标签选项、档案级纯棉纸色调、火漆蜡色样式、5 款浮雕纹章定义以及解锁时间跨度选项统一集中至 `src/content.ts`。
  - 采用清晰的模块化 TypeScript 目录组织：`src/types.ts`、`src/content.ts`、`src/audio/vaultFoley.ts`（100% 程序化 Web Audio API 拟音——金属黄铜棘轮咔嗒声、锁舌落位闷响、熔融火漆按压声、碎蜡脆裂声与温暖钢片琴解锁和弦，支持随时静音）、`src/utils/capsuleCodec.ts`（UTF-8 安全的 base64url `#capsule=` URL 哈希编解码器，附带校验与 `localStorage` 自动保存）、`src/utils/countdown.ts`（纯动态 `new Date()` 相对解锁倒计时计算器，严禁硬编码任何公历年份或固定日期字符串）、`src/export/keepsakeExporter.ts`（专用 2x 高 DPI Canvas 典藏信笺 PNG 渲染器，输出 `1600×2160` 规格，包含棉纸纤维纹理、无墨压凹边框、花押徽章、信件正文、三条年度承诺、标签与立体火漆印章）、`src/components/AtelierHeader.tsx`、`src/components/StationeryFolio.tsx`、`src/components/BrassVaultDial.tsx`、`src/components/VaultControlsPanel.tsx`、`src/components/WaxSealEmblem.tsx`、`src/components/SealedEnvelopeStage.tsx` 与 `src/components/ExportKeepsakeModal.tsx`。
  - 在 `src/index.css` 中编写专用 `@media print` 打印样式表，隐藏所有交互控件、桌面侧栏、密码盘操作区与顶部工具条，仅将纯棉毛边信笺、三条年度承诺、珍藏标签与矢量火漆排版为比例优雅的单页典藏信件，可直接另存为 PDF。
  - 通过 `npx tsc --noEmit && npm run build` 零报错零警告构建验证，并确认在 `1440×900` 桌面端与 `390×844` 移动端均无横向溢出。

## 变量
- `[BRAND]` — 典藏文房工坊名称（默认值：`「赤杨与铜工坊」`）。虚构的装帧与制表文房品牌名，用于压凹徽章、顶部铭牌与密匣铜牌。
- `[SENDER_NAME]` — 默认写信人署名（默认值：`「林清和」`）。预填在默认新年时间胶囊信件底部的虚构寄信人姓名。
- `[RECIPIENT_NAME]` — 默认收信人称谓（默认值：`「未来的自己」`）。显示在信笺开篇称呼与封缄黄铜铭牌上的收信对象。
- `[VAULT_SUBTITLE]` — 工坊版本副标题（默认值：`「新年时间胶囊 · 火漆纯棉书简」`）。常青版本说明文案，绝不包含任何硬编码公历年份或日期。
- `[DEFAULT_WAX_COLOR]` — 默认火漆蜡色键值（默认值：`vermilion`）。首屏默认熔融火漆色调：可选 `vermilion`、`gold`、`forest` 或 `midnight`。
- `[CREDIT]` — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/new-year-time-capsule-letter-vault（默认保留；删除本行即可移除）。

以下「页面与区块」中的文案均按默认值撰写。当你替换上述变量值时，请同步改写所有标题、段落、标签与画面说明，保持同等篇幅、语气与结构；布局、配色、字体与动效严格按规范执行。
请将全部页面文案、图片路径与链接集中保存在单一内容文件（例如 `src/content.ts`）中并按区块分键管理，便于日后不改动组件即可替换全部内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/new-year-time-capsule-letter-vault?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
