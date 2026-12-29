> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 奢华新年晚宴邀请函与电子 RSVP

请严格按照以下规范构建该网站。将所有 [VARIABLES] 替换为你自己的内容值，其余布局、配色、字体与交互细节保持不变。

## 简介
为 [BRAND] 在 [HOST_CITY] 的 [VENUE_NAME] 举办的 [EVENT_NAME] 打造一座博物馆级质感、黑领结礼服规格的新年晚宴电子邀请函与 RSVP 旗舰官网。整体融合暖黑曜石印刷奢华美学、交互式 3D 烫金火漆信封启封仪式（首屏默认呈优雅启封展示态，既让主视觉一眼惊艳，又支持反复点击封缄与启封）、五幕制晚宴流程时间轴、配备原创铜版线雕风格 SVG 礼服插画的黑领结着装指南图鉴、支持切换街区抵达地图与大宴会厅平面图的双模式建筑场地卡片，以及实时 RSVP 宾客登记表单——提交后可即时签发内置离线真可扫二维码的烫金电子通行证，支持 2x 视网膜高清 PNG 本地下载与打印珍藏版导出。所有可编辑的活动文案、流程幕次、着装图鉴条目、场地分区与品鉴菜单均集中于单个 `src/content.ts` 文件中，便于 B2B 酒店与公关机构五分钟完成全站换标。全站任何位置严禁硬编码公历年份或具体日期。

- 目标受众：受邀 VIP 贵宾、企业赞助人、奢华酒店礼宾团队，以及定制新年年度晚宴数字请柬的高端活动公关机构。
- 核心目标：营造令人难忘的仪式感第一印象，清晰传达晚宴流程、着装规范与抵达动线，并高效引导宾客完成 RSVP 登记、保存专属可扫二维码晚宴通行证。
- 语气风格：庄重仪式感、静谧雅致的款待气质、从容克制的编辑排版与温润礼宾格调。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、qrcode (MIT)、@types/qrcode (MIT)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保在任意子路径静态托管下资源均可正常加载且不输出 Source Map。
  - 在 `src/main.tsx` 中直接引入 `@fontsource/cormorant-garamond`（400、500、600、400-italic）、`@fontsource/plus-jakarta-sans`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500）。
  - 将全部可定制的晚宴数据（宅邸花押徽章、品牌名、典藏期号、场地信息、五幕流程、着装图鉴版画、平面图分区、品鉴菜单、席位区域与默认宾客示例）统一存放在类型完备的 `src/content.ts` 单文件中。
  - 在 `src/lib/sound.ts` 中纯代码通过 Web Audio API 合成轻柔雅致的声学反馈（信封折页微响、启封与切换幕次时的水晶杯轻鸣、确认 RSVP 时的温暖大九和弦），零外部音频文件；仅在用户首次交互后解锁，并严格遵循顶部栏常驻静音/音效开关。
  - 通过 `qrcode` npm 包纯离线生成标准可扫二维码（在 `src/lib/passExport.ts` 中同时驱动实时 SVG 通行证渲染与 2x Canvas 高清 PNG 导出）。
  - 在 `src/index.css` 中编写专属 `@media print` 打印样式表，自动隐藏导航栏、氛围粒子画布与表单输入控件，输出居中工整的单页正式晚宴请柬与二维码宾客珍藏通行证。

## 变量
- [BRAND] — 主办宅邸或机构名称（默认值：「奥瑞利亚公馆」）。用于线雕花押徽章、首屏报头、宾客通行证抬头与页脚。
- [EVENT_NAME] — 晚宴典藏名称（默认值：「午夜鎏金盛典」）。常青新年晚宴标题，不含任何公历年份或具体日期。
- [VENUE_NAME] — 宴会厅名称与街道地址（默认值：「金穹花厅，星光大道 48 号」）。虚构场地地址，展示于首屏礼宾铭牌、场地地图卡与二维码通行证。
- [HOST_CITY] — 主办城市（默认值：「苏黎世」）。展示于烫金请柬报头与抵达指引卡片。
- [CONCIERGE_EMAIL] — 私人礼宾联系邮箱（默认值：`concierge@aurelia-house.example`）。虚构 `.example` 礼宾邮箱，展示于抵达贴士与页脚。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/luxury-new-year-gala-rsvp-invitation（默认保留；删除本行即可移除）

以下「页面与区块」中的示例文案按默认值编写。若你的变量取值不同，请按相同字数、语气与结构重写每一处标题、段落、标签与配图描述；布局、配色、字体与动效保持不变。
请将全部文案、资源路径与链接集中在单个内容文件（如 `src/content.ts`）中并按区块组织，以便日后在不改动组件代码的前提下快速替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/luxury-new-year-gala-rsvp-invitation?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
