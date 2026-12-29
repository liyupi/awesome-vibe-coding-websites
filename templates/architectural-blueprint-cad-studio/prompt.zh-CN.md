> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 建筑蓝图 CAD 制图工作室

请严格按照下方规范构建本网站。将文中的 [VARIABLES] 替换为你自己的内容值，其余设计、布局、色彩与交互规范保持不变。

## 简介
为 [BRAND] 打造的博物馆级建筑蓝图与 CAD 制图工作室标杆示范网站：以深邃的氰版普鲁士蓝制图桌面为视觉基调，沿视口边缘布设外露毫米级坐标标尺，首屏即呈现可实时切换多套结构图层的交互式 CAD 制图视口与实时两点测距游标卡尺，并配以多比例正交图纸典藏库、结构荷载规范明细表、离线 ISO 图纸规格导出工作台，以及带明确静音开关的 Web Audio 机械继电器微声反馈。

- 受众：建筑结构设计师、土木工程师、市政基础设施委托方、工业设计师以及注重工程美学的创意技术团队。
- 目标：通过开箱即用的氰版 CAD 交互工作台展现结构制图权威感，将专业访客高效转化为结构顾问委托或图纸规格下载。
- 语气：精确、克制、仪器级、冷静而权威——如同资深结构总工在签发正式蓝图图板时写下的技术批注。

## 技术栈
- 框架：React 18 + Vite 5 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/ibm-plex-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API 请求。
- 环境与工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`，确保静态资源在任意子路径稳定加载且不输出 Source Map。
  - 在 `src/main.tsx` 中直接引入 `@fontsource/space-grotesk`（400/500/600/700）、`@fontsource/ibm-plex-sans`（400/500/600）与 `@fontsource/jetbrains-mono`（400/500/600），彻底杜绝外部 CDN 字体请求。
  - 在 `src/index.css` 与 `tailwind.config.ts` 中为普鲁士蓝、白垩粉线、制图青、钴蓝网格与校准琥珀等全部色彩 Token 定义 CSS 自定义变量与 Tailwind 主题色。
  - 在 `src/lib/audio.ts` 中实现轻量级程序化 Web Audio 合成器：仅在用户显式交互后初始化，默认静音并在顶栏提供醒目开关，合成清脆的 18ms 机械继电器轻响、40ms 游标卡尺吸附声及 120ms 双音导出确认提示音。
  - 将全部页面文案、结构图层数据、正交比例图板、材料明细表、工作室委任信息与图纸规格元数据集中维护在 `src/content.ts` 中，替换 [VARIABLES] 即可同步更新全站。
  - 编写干净的 `@media print` 打印样式表，将当前激活的 ISO 制图图板与结构规范表整洁排版至横向纸张。

## 变量
- [BRAND] — 建筑结构与制图工作室名称（默认值：「北穹结构制图所」）。虚构的建筑工程或结构制图事务所名称。
- [STUDIO_LOCATION] — 制图室坐标与所在片区（默认值：「奥斯陆木构船坞 · 网格 59.91°N 10.75°E」）。印制于 ISO 图签栏的虚构地址与地理坐标。
- [FEATURED_PROJECT] — 旗舰交互式蓝图建筑项目名称（默认值：「峡湾悬挑结构展馆」）。展示于首屏交互式 CAD 视口中的核心建筑作品名。
- [PRIMARY_CTA] — 顶栏与首屏主操作按钮文案（默认值：「导出图纸规格」）。用于打开图纸规格导出工作台的精炼行动号召。
- [CONTACT_EMAIL] — 技术咨询与委托邮箱（默认值：「plates@nordvault-atelier.example」）。展示于 ISO 图签栏与委托表单中的虚构制图台邮箱。
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」并链接至 https://vibefather.ai/t/architectural-blueprint-cad-studio（默认开启；删除此行可移除署名）

下方「页面与区块」中的文案均按默认值编写。若你的变量值不同，请按相同字数篇幅、专业语气与信息结构重写每一处标题、段落、标签与图示说明；整体布局、配色、字体与动效保持不变。
请将全部文案、资源路径与链接统一放入单一内容文件（如 `src/content.ts`）并按区块分组，方便日后直接替换内容而无需改动组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/architectural-blueprint-cad-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
