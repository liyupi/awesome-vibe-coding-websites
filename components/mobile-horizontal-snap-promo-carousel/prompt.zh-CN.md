> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 移动端横向吸附轮播推广卡片组件

严格按照以下说明构建本网站。将 [VARIABLES] 替换为你自己的内容；其余全部保持不变。

## 简介
面向 [BRAND] 打造的纯净无多余界面独立移动端横向滚动吸附（Scroll-Snap）推广轮播 UI 组件，单独居中陈列于通透的 #F5F7FA 浅色棚拍画布之上并保持舒展展示尺度。支持鼠标指针与触控顺滑拖拽吸附切换 5 张原创表现力色调 SVG 特性卡片、随滚动实时联动的中心缩放与插画视差、带自动轮播开关的变形胶囊指示点条，以及严格固定于 fixed bottom-4 right-4 且带 data-vf-stage-chrome 属性的紧凑 Controls 与 Code 胶囊。

- 受众：UI/UX 工程师、设计系统团队、移动 Web 开发者，以及需要开箱即用高质感触控与指针拖拽推广轮播组件的独立制作人。
- 目标：在零外围网页干扰的纯净展台上交付一款可即插即用、触觉干脆的横向吸附轮播组件，附带实时互动参数面板与清爽可复制的 TSX 源码。
- 语气：表现力色调日光棚拍明净感——轻盈、雕塑感、弹性吸附且极简克制。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/outfit (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build.sourcemap: false，确保任意子路径静态托管下正常运行且不产出 source map。
  - 在 src/main.tsx 中本地引入 @fontsource/outfit (500, 600, 700)、@fontsource/plus-jakarta-sans (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500, 600)。
  - 将可复用的 PromoSnapCarousel 组件独立封装于 src/components/PromoSnapCarousel.tsx，并将 5 张卡片数据、变量默认值与可复制代码片段字符串集中维护在 src/content.ts。
  - 在 src/utils/audio.ts 中实现轻量 Web Audio 触觉定位刻度音（仅在首次用户交互后懒加载解锁 AudioContext，吸附切换新卡片时播放 35ms 柔和木质/玻璃轻嗒声，开关置于 Controls 抽屉内）。
  - 为右下角悬浮 Controls & Code 胶囊容器及其弹出抽屉均添加 data-vf-stage-chrome 属性，确保自动缩略图与视频录制可无痕隐藏展台控件，同时实时预览中保持 100% 可交互。

## 变量
- [BRAND] — 产品套件名称（默认：「微岚」）。用于卡片轻量化标识与代码示例中的虚构移动应用套件名。
- [HERO_CARD_TITLE] — 默认居中主推卡片标题（默认：「自适应专注计时」）。首次加载时位于中心位的第 2 张卡片标题。
- [HERO_CARD_BADGE] — 默认居中卡片胶囊标签（默认：「编辑精选」）。显示在默认居中卡片左上角的短徽章文字。
- [AUTOPLAY_MS] — 默认自动轮播间隔（毫秒）（默认：「3800」）。开启自动轮播时每张卡片的停留毫秒数。
- [CREDIT] — 在页脚保留一行小号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/mobile-horizontal-snap-promo-carousel（默认：保留；删除本行即可移除）

以下「页面与区块」中的示例文案按默认值编写。若你的变量值不同，请按相同长度、语气与结构重写所有标题、段落、标签与画面文案。布局、配色、字体与动效保持不变。
请将全部文案、素材路径与链接集中放在单一内容文件（如 `src/content.ts`）中并按区块索引，方便后续在不改组件代码的前提下替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/mobile-horizontal-snap-promo-carousel?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
