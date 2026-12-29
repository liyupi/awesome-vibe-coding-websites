> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 普拉提与瑜伽场馆约课小程序

请严格按照下方规范构建本应用。将 [VARIABLES] 替换为你自己的内容，其余所有布局、视觉与交互细节保持不变。

## 简介
一款面向 [BRAND]（位于 [STUDIO_LOCATION]）的移动优先核心床普拉提与精品瑜伽约课小程序，以 [STUDIO_ROOM] 为主教室，服务会员 [MEMBER_NAME]。会员可通过横向一周日期栏浏览课程表，在建筑感 SVG 教室平面图上挑选具体编号的普拉提核心床，为满员课程开启优先候补，浏览导师专长档案，管理课包课时钱包，并使用带柔和扫光动效的电子签到二维码核销入场。

- 目标受众：在手机端预约每周核心床普拉提与瑜伽课程的精品运动场馆会员，以及在桌面端检视完整预约与签到流程的场馆主理人和产品设计师。
- 核心目标：依托纯前端确定性状态管理，打造宁静、从容的轻奢约课体验，涵盖可视化选床、透明课包管理、一键候补与即时签到入场。
- 整体基调：宁静、细腻、克制且富有建筑感——如同雪花石膏质感的静谧美学空间与高端印刷画册的融合。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 初始化配置：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保任意子路径静态托管均产出干净压缩包且不包含 source map。
  - 在 `src/main.tsx` 中引入 `@fontsource/cormorant-garamond`（500、600、700）、`@fontsource/plus-jakarta-sans`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500、600）。
  - 在 `src/index.css` 中定义雪花石膏与鼠尾草色变量、轻柔缓动曲线（`--ease-calm: cubic-bezier(0.22, 1, 0.36, 1)`）、签到二维码扫光关键帧以及 `prefers-reduced-motion` 降级规则。
  - 将场馆品牌信息、周一至周日课程表、10 张核心床平面图坐标、4 位导师专长档案、课包档位、初始预约记录与桌面端演示场景预设集中存放在 `src/content.ts`。
  - 将已约课程、所选核心床位号、优先候补及自动补位开关、课时钱包余额、课时流水日志、防滑袜加购项与已签到状态持久化至以品牌名派生的 `localStorage` 键中，并提供一键「重置场馆」选项。
  - 将哈希路由（`#/`、`#/instructors`、`#/wallet`、`#/pass`）与 React 状态双向同步，确保标签页切换与桌面端场景预设均能同步更新 URL。

## 变量
- [BRAND] — 场馆名称（默认值：「夏至律动空间」）。显示在顶栏、教室平面图与签到凭证中的虚构精品普拉提与瑜伽场馆名称。
- [STUDIO_LOCATION] — 场馆地址（默认值：「静安橡树坊 248 号顶层」）。显示在课表顶栏与电子入场券上的虚构街道地址。
- [STUDIO_ROOM] — 主教室名称（默认值：「日光 A 厅 · 核心床」）。显示在交互式核心床平面图顶部的教室标题。
- [MEMBER_NAME] — 会员姓名（默认值：「沈清岚」）。显示在课时钱包会员卡与签到二维码凭证上的虚构会员姓名。
- [CURRENCY] — 货币符号（默认值：「¥」）。用于课包价格与场馆加购项的货币前缀。
- [CREDIT] — 在页脚保留低调的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/pilates-yoga-studio-booking-mini-app（默认值：yes；删除此行可移除署名）

下方「页面与区块」中的示例文案按默认值编写。若你替换了变量值，请同步重写对应的标题、文案、标签与插画说明——保持相近长度、语气与结构；布局、配色、字体与动效严格沿用下文规范。
将全部文案、素材路径与链接集中放在单一内容文件（例如 `src/content.ts`）中并按区块索引，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/pilates-yoga-studio-booking-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
