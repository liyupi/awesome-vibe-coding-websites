> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 新年红金礼封盲盒工坊

严格按照以下规格构建本网站。将文中的 `[VARIABLES]` 替换为你自己的内容；其余设计、布局、色彩、字体与交互保持不变。

## 简介
构建 `[BRAND]`，一座融合新中式高定时装屋质感（零廉价剪贴画）的朱红烫香槟金数字新年及新春礼封与盲盒礼券工坊。访客可定制丝棉织纹礼封材质、浮雕金属烫金纹章、叠层金箔贺卡以及四张互动刮刮乐体验礼券（请你吃顿大餐、周末短途出逃、承包一月咖啡、神秘心愿兑现），在飘浮的暖琥珀灯影粒子与程序化 Web Audio 丝绳摩擦声、节庆编钟和弦中，拉动编织金丝抽绳或轻触破开浮雕金属封章触发弹簧物理开封，生成自包含的 `#gift=` 收件人分享链接，并离线导出高清 2x PNG 典藏贺礼卡。

- 目标用户：追求东方高定审美与真挚心意的送礼者、伴侣、亲友、创始人与创意工作室，用于制作兼具仪式感与互动趣味的新年及新春数字红金礼封与体验礼券。
- 产品目标：呈现令人过目难忘的新中式静奢送礼工坊——首屏即展现织纹细腻的朱红烫金礼封，融合丝绳抽拉弹簧物理、叠层烫金祝福展卷、真实 HTML5 Canvas 刮箔礼券、`#gift=` 链接完整还原、Web Audio 拟音与 2x PNG 典藏导出。
- 品牌语气：新中式高定纸品工坊——故宫朱砂丝棉纸、建筑感回纹与如意云纹几何、压凹香槟烫金箔、温润宣纸日光，以及克制真挚的岁末新春祝颂。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保静态产物在任意子路径下无损部署且不输出 source maps。
  - 在 `src/main.tsx` 中引入自托管字体 `@fontsource/cormorant-garamond`（400、500、600、700、400-italic、600-italic）、`@fontsource/plus-jakarta-sans`（400、500、600、700）与 `@fontsource/ibm-plex-mono`（400、500、600），保证 DOM 排版与 2x 离线 HTML5 Canvas 典藏 PNG 卡片导出均能离线渲染一致字形。
  - 将所有默认品牌变量、4 款高定礼封纸面材质、5 款建筑感烫金纹章规格、3 套诗意新年与新春祝颂预设、4 张默认刮刮乐体验礼券（请你吃顿大餐、周末短途出逃、承包一月咖啡、神秘心愿兑现）及备选替换礼券库、界面文案统一集中管理于 `src/content.ts`。
  - 按清晰职责拆分 TypeScript 模块：`src/types.ts`、`src/content.ts`、`src/audio/packetFoley.ts`（100% 程序化 Web Audio API 拟音——带滤波扫频的编织丝绳摩挲声、金属纹章开扣清响、五声音阶铜铃与钢片琴开封和弦、金属刮箔微沙声与礼券揭晓闪音，附即时静音开关）、`src/utils/giftCodec.ts`（UTF-8 安全的 base64url `#gift=` URL 哈希编解码器，附容错回退与 `localStorage` 自动保存）、`src/components/LanternEmbersCanvas.tsx`（轻量 60fps 暖琥珀灯火星火环境粒子画布，严格遵循 `prefers-reduced-motion`）、`src/components/FoilCrestEmblem.tsx`（5 款原创建筑感新中式 SVG 金属浮雕纹章，带微光高光层）、`src/components/GiftPacketStage.tsx`（触感朱红丝棉礼封，内置可拖拽编织金丝抽绳弹簧物理、点击破封纹章与 3D 如意云头翻盖展开）、`src/components/ScratchVoucherCard.tsx`（交互式 HTML5 Canvas 拉丝香槟金刮刮乐礼券卡片，支持指针/触控擦除、45% 自动完整揭晓、金粉微粒爆裂及无障碍一键揭晓按钮）、`src/components/PacketCraftPanel.tsx`（紧凑三标签工坊定制台）、`src/components/AtelierTopBar.tsx` 以及 `src/export/keepsakeCardExporter.ts`（专用 2x 高 DPI `1600×2160` Canvas PNG 典藏贺卡渲染器）。
  - 在 `src/index.css` 中提供干净的 `@media print` 打印样式，隐藏全部工坊操作栏并单页精致排布烫金贺词卡与礼券。
  - 验证 `npx tsc --noEmit && npm run build` 零报错通过，并在 `1440×900` 桌面端与 `390×844` 移动端保持精致比例与零横向溢出。

## 变量
- `[BRAND]` — 高定礼封纸品工坊名（默认值：`「朱砂织锦工坊」`）。虚构的新中式静奢纸品品牌，展示于工坊顶栏、礼封背印与典藏印章。
- `[SENDER_NAME]` — 默认送礼人署名（默认值：`「周美龄」`）。落款于烫金内页贺卡与刮刮乐体验礼券上的虚构赠礼人姓名。
- `[RECIPIENT_NAME]` — 默认收礼人称谓（默认值：`「大卫与汉娜」`）。印刻于朱红礼封铭牌与内页烫金题献处的收礼人姓名。
- `[BLESSING_HEADLINE]` — 主烫金祝颂标题（默认值：`「岁暖长安 · 万象晴明」`）。以香槟烫金压印的常青新年及新春主祝词（零公历年份）。
- `[PACKET_EDITION]` — 工坊节令副标题（默认值：`「新年与新春 · 丝锦烫金礼封」`）。常青节令版本标注，绝不硬编码任何公历年份或固定日期。
- `[CREDIT]` — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/new-year-red-gold-gift-packet-studio（默认保留；删除本行即可移除）。

以下「页面与区块」中的文案均按默认值撰写。当你替换上述变量值时，请同步改写所有标题、段落、标签与画面说明，保持同等篇幅、语气与结构；布局、配色、字体与动效严格按规范执行。
请将全部页面文案、图片路径与链接集中保存在单一内容文件（例如 `src/content.ts`）中并按区块分键管理，便于日后不改动组件即可替换全部内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/new-year-red-gold-gift-packet-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
