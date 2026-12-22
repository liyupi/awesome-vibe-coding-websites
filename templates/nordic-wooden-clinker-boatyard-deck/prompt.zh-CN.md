> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 北欧木制搭接船坞提案演示

严格按照以下说明构建本网站。将 `[VARIABLES]` 替换为你自己的内容；其余所有规范保持不变。

## 简介
为 [BRAND]（'[FJORD_SITE]'、'[CRAFT_SPEC]'、'[BUILD_SLOT]'）打造一套 10 页 16:9 实景摄影北欧木制搭接（Clinker）传统船坞与定制建造提案演示文稿。将 4 张极具氛围感的峡湾木造船坞实景摄影与完整键盘翻页导航、交互式搭接船体（Lapstrake）与流体阻力 SVG 探索器，以及实时定制船体造价与木材风干建模器融为一体。

- 目标受众：海事文化遗产赞助人、高端定制木质游艇买家、北欧精品酒店渡船船队以及传统工艺保护投资人。
- 目标：呈现一份隽永的海洋编辑风提案演示，将绵延数个世纪的橡木搭接造船技艺与零排放静谧电力峡湾推进系统紧密相连。
- 语气与格调：沉静克制的北欧海事精密感——海风浸润的落叶松、薄雾缭绕的峡湾亚麻、手锻红铜的温润光泽与船舶工程式的优雅克制。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 输出静态文件。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 务必在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保 `dist/index.html` 始终加载相对路径 `./assets/...` 脚本与样式（严禁绝对路径 `/assets/...`）。
  - 从 https://media.vibefather.ai/assets/cd6c4d67-a7a5-4dd1-9c6e-e5de45ae6599/ 下载全部 4 张托管实景摄影图版至 `public/images/`，并通过相对路径 `./images/...` 引用。
  - 在 `src/main.tsx` 中导入 `@fontsource/cormorant-garamond`（500、600、700）、`@fontsource/plus-jakarta-sans`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500、600）。
  - 在 1440x900 桌面端构建严格锁定 16:9 比例的演示舞台（支持 Left/Right/Space/Home/End、按 G 打开网格总览、按 N 展开演讲者备注），并在 390x844 移动端切换为清爽的纵向堆叠幻灯片。

## 变量
- [BRAND] — 北欧木船坞品牌名（默认：「盾峡木船坞」）。虚构的传统搭接木船制造厂
- [BRAND_SLUG] — 小写域名标识（默认：「skjoldfjord」）。用于船坞联络邮箱
- [FJORD_SITE] — 船坞峡湾坐标（默认：「松恩峡湾 · 三号船台木屋」）。封面坐标眉标
- [CRAFT_SPEC] — 核心木材与工艺规格（默认：「蒸汽弯制北欧落叶松 · 手锻红铜铆钉」）。封面副标题
- [BUILD_SLOT] — 年度定制建造产能（默认：「每季限造 5 艘 · 40 年船体质保」）。不带公历年份的稀缺度规格
- [CREDIT] — 在页脚保留一处小巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/nordic-wooden-clinker-boatyard-deck（默认：是；删除此行即可移除）

「页面与区块」下的文案按上述默认值撰写。如果你的变量值不同，请相应重写所有标题、段落、标签与图片说明——保持相近长度、语气与结构；布局、色彩、字体与动效严格按规范保留。
将所有文案、图片路径与链接集中存放在同一内容文件中（例如 `src/content.ts`），按区块键值索引，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/nordic-wooden-clinker-boatyard-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
