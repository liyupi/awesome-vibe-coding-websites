> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 机械翻页式出发信息板

请严格按照以下规范构建此网站。将其中的 [VARIABLES] 替换为你自己的内容；其余部分保持不变。

## 简介
一款富有触感的复古 3D 机械翻页式出发与公告信息板（[BRAND]，默认预设「[DEFAULT_STATION]」，外壳饰面「[DEFAULT_FRAME]」）。具备逼真的级联 3D 铰链字符滚筒翻页动画、程序化 Web Audio 机械叶片哒哒声效、6 套精选动态信息板主题、带彩色色块的自定义 6×22 编排器、`localStorage` 本地收藏板以及全屏展陈模式。

- 受众：工业设计爱好者、创意工作室、咖啡馆、创意技术专家以及钟爱经典动态字体展示的前端爱好者。
- 目标：打造一块瞬间令人着迷的机械翻页信息板，让访客在点击预设、聆听并观看 132 枚铰链叶片如浪潮般依次翻落就位的刹那会心一笑。
- 调性：中世纪欧洲铁路总站工业硬件美学——精铣深色阳极氧化铝边框、精密中缝铰链间隙、暖象牙白窄体交通字体，以及清脆的阳极氧化拨动开关。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/oswald (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要求：
  - 务必在 `vite.config.ts` 中设置 `base: './'` 和 `build.sourcemap: false`，确保 `dist/index.html` 加载相对路径 `./assets/...` 脚本和样式表（绝不使用绝对路径 `/assets/...`）。
  - 在 `src/main.tsx` 中引入 `@fontsource/oswald`（500、600、700）、`@fontsource/inter`（400、500、600）和 `@fontsource/jetbrains-mono`（400、500、600），使翻页叶片呈现原汁原味的修长窄体欧式交通字形。
  - 构建真正的 3D CSS 透视翻页叶片组件（`src/components/SplitFlapTile.tsx`），将每个单元拆分为静止上半叶（下一字符）、静止下半叶（当前字符）与带中央机械接缝和阴影渐变的动态折叠铰链叶片，按真实滚筒字符序列（` ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789:-/.!?#` + 纯色状态色块）依次步进，并呈现自然的自左向右波浪交错感。
  - 通过 Web Audio API 滤波噪声脉冲合成逼真柔和的塑料机械叶片翻页清脆声（`src/lib/flapAudio.ts`），做好合理节流控制，使 132 枚同时翻转的叶片奏出饱满真实的火车站翻页浪潮而绝不破音；仅在用户点击后优雅解锁音频上下文。

## 变量
- [BRAND] — 机械翻页硬件信息板名称（默认：「翻格 FlapGrid」）。虚构的动态显示硬件品牌
- [DEFAULT_STATION] — 默认激活的信息板预设标题（默认：「中央快线总站 GRAND CENTRAL EXPRESS」）。首屏加载的初始信息板
- [DEFAULT_FRAME] — 初始铝合金边框饰面（默认：「哑光阳极黑曜石」）。默认机身外壳美学选项
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/mechanical-split-flap-departure-board 的小号「Template by VibeFather」链接（默认：保留；删除此行即可移除）

「页面与区块」中的文案均按默认值编写。如果你的变量值不同，请相应重写每处标题、段落、标签和图像说明——保持相同篇幅、调性与结构。布局、配色、字体与动效保持原样。
请将所有文案、图像路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，以便后续替换内容时无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/mechanical-split-flap-departure-board?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
