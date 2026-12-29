> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 中古现代胡桃木高保真音箱展厅

严格按照以下规范构建该网站。将 `[VARIABLES]` 替换为你自己的内容，其余设计、布局与交互保持不变。

## 简介
为位于 [SHOWROOM_DISTRICT] 的虚构黄金年代现代主义声学家具与高保真音响展厅 [BRAND] 打造的温暖中古现代风格标本网站。全站以暖亚麻奶白（`#F6F1E5`）、胡桃柚木（`#5C3D2E`）、芥末赭黄（`#D99B26`）、牛油果橄榄绿（`#556B2F`）与焦陶土橙（`#D45B2A`）为视觉基石，将锐利的内联 SVG 原子星芒、回旋镖弧线与外八字锥形柜腿家具立面图，与一台真正可交互的木质高保真黑胶唱机柜相结合——支持唱臂落针动画、黑胶唱片沟槽旋转、基于 Web Audio API 的温暖爵士和弦与模拟黑胶炒豆声合成（附顶栏显眼静音开关）、实时实木饰面切换、可筛选声学矮柜图录以及交互式试听室频响调音台。

- 目标受众：寻求原汁原味、温暖明快的中古现代主义编辑排版与展厅美学的声学家具工坊、工业设计工作室、模拟音频藏家与前端设计师。
- 目标：将建筑感现代主义配色和谐与实木手作工艺，与浏览器中立即可玩的高保真唱机控制台体验融为一体。
- 语气：温润、克制、建筑感且平易近人——专注于木纹肌理、声学共鸣、织布音箱网罩与静谧试听空间，严禁出现任何公历年份或具体年代数字。

## 技术栈
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS v4
- Libraries: @tailwindcss/vite (MIT), lucide-react (ISC), @fontsource/jost (OFL-1.1), @fontsource/fraunces (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- Build: `npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- Setup:
  - 配置 `vite.config.ts`：`base: './'`、`build: { sourcemap: false }`，并同时启用 `@tailwindcss/vite` 与 `@vitejs/plugin-react`。
  - 在 `src/main.tsx` 中直接引入 `@fontsource/jost`（400, 500, 600, 700）、`@fontsource/fraunces`（500, 600, 700）与 `@fontsource/ibm-plex-mono`（400, 500, 600），确保所有字体自托管打包进 `dist/`，零外部网络请求。
  - 在 `src/index.css` 中定义可复用的中古现代建筑细线、程序化胡桃木/柚木/烟熏白蜡木木纹 SVG 图案与 CSS 肌理、声学织布网罩纹理，以及顺滑的转盘与唱臂关键帧动画。
  - 在 `src/lib/vinylAudio.ts` 中纯用 Web Audio API（零外部 `.mp3`/`.wav` 文件）合成温暖滤波电钢/风琴爵士和弦进行（3 张可选黑胶唱片：「丝绒夜色 Maj9」「京都沙龙 Min9」「日曜波萨 6/9」），混合柔和的程序化黑胶表面微噪炒豆声与轻柔落针声；严格在用户手势后初始化，并与顶栏显眼的音频开关完全同步。
  - 将全部展厅家具目录、实木饰面定义、黑胶音轨配色、试听室声学预设与品牌文案集中存放于 `src/content.ts`，并将当前木皮选择、选中唱片与试听预约记录持久化至 `localStorage`。

## 变量
- [BRAND] — 虚构中古现代高保真音响与声学家具展厅名称（默认值：「奥瑞利声学木柜」）。虚构的现代主义高保真音箱与实木柜工坊名称。
- [TAGLINE] — 首屏展厅工艺宣言句（默认值：「雕塑感胡桃木声学边柜、编织透声网罩与温润模拟高保真主机，为生活建筑而生。」）。置于几何展示主标题下方的建筑感短句。
- [SHOWROOM_DISTRICT] — 虚构展厅街区与展馆地址（默认值：「峡谷建筑展馆 · 04 号展室」）。用于眉标与页脚尾注的虚构展厅区位。
- [PRIMARY_CTA] — 顶栏与首屏主操作按钮文案（默认值：「启动高保真唱机」）。平滑滚动至或直接唤醒交互式木质高保真黑胶唱机控制台。
- [SHOWROOM_EMAIL] — 虚构展厅联络邮箱（默认值：「showroom@aurelius-hifi.example」）。使用虚构的 `.example` 域名。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/mid-century-modern-hi-fi-showroom（默认：保留；删除本行即可移除）

以下「页面与区块」中的示例文案按默认值编写。如果你的变量值不同，请按相同字数、语气与结构重写每一处标题、段落、标签与画面说明；布局、配色、字体与动效保持不变。
请将所有文案、资源路径与链接集中在单个内容文件（如 `src/content.ts`）中并按区块组织，方便后续替换内容而无需改动组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/mid-century-modern-hi-fi-showroom?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
