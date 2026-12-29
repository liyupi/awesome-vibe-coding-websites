> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 黏土拟物疗愈应用风格标本

严格按照以下规范构建该网站。将 `[VARIABLES]` 替换为你自己的内容，其余设计、布局与交互保持不变。

## 简介
为虚构的正念习惯与呼吸疗愈工作室 [BRAND] 打造的博物馆级 3D Claymorphism（黏土拟物）设计风格标本网站。全站以柔雾马卡龙哑光黏土表面为核心——暖奶油黏土（`#FBF6F0`）、开心果绿黏土（`#A7E3C2`）、珊瑚粉黏土（`#FF9F89`）、晴空丁香紫（`#C4B5FD`）与奶油黄（`#FDE68A`），每张卡片、呼吸球、胶囊按钮与开关都呈现真实的雕塑黏土光影（多层柔和暖调外投影 + 左上角锐利内高光 + 右下角温润环境内阴影 + 32px 蓬松圆角）。内置可按住互动的 3D 黏土呼吸球计时器、支持 `localStorage` 持久化的软弹心情与每日正念习惯磁贴、实时可调并可一键复制 CSS 变量的黏土景深 Design Token 实验台、可交互黏土组件解剖与可弹奏马林巴琴键区，以及基于 Web Audio API 的轻柔木质马林巴音效（顶部配备显眼静音切换开关）。

- 目标受众：寻找立体触感、轻盈愉悦黏土拟物设计语言与交互标本的产品设计师、创意前端工程师、独立应用开发者与疗愈品牌主理人。
- 目标：通过即刻可感的物理交互魅力展现 3D 黏土拟物美学——邀请访客按压呼吸球、轻点软弹习惯磁贴、实时调试黏土阴影与高光 Token，并聆听温润木质马林巴反馈。
- 语气：温暖、轻柔、轻盈且富有触感——具体的正念仪式、呼吸节拍与明确的光影参数，保持克制童趣，严禁出现任何公历年份或夸张营销词。

## 技术栈
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS v4
- Libraries: @tailwindcss/vite (MIT), lucide-react (ISC), @fontsource/fredoka (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- Setup:
  - 配置 `vite.config.ts`：`base: './'`、`build: { sourcemap: false }`，并同时启用 `@tailwindcss/vite` 与 `@vitejs/plugin-react`。
  - 在 `src/main.tsx` 中直接引入 `@fontsource/fredoka`（500, 600, 700）、`@fontsource/plus-jakarta-sans`（400, 500, 600, 700）与 `@fontsource/jetbrains-mono`（400, 500, 600），确保所有字体自托管打包进 `dist/`，零外部 CDN 请求。
  - 在 `src/index.css` 中定义可复用黏土表面样式类（`.clay-card`、`.clay-card-pistachio`、`.clay-card-coral`、`.clay-card-lilac`、`.clay-card-butter`、`.clay-pill`、`.clay-inset`），采用多层暖色外投影、左上角纯白内高光、右下角同色系环境内阴影，以及真实的按压回弹阻尼（`translateY(3px) scale(0.975)`）。
  - 使用内联程序化 SVG `feTurbulence` 添加极其细腻的哑光黏土微颗粒纹理层（透明度 3%，`pointer-events: none`），让界面呈现温润素烧/软陶手感而非扁平塑料感。
  - 在 `src/lib/marimba.ts` 中基于 Web Audio API 合成轻柔木质马林巴音色（正弦基频 + 4 倍泛音，短促木槌起音与柔和指数衰减），严格仅在用户首次手势交互后启动，并受顶部显眼的马林巴静音开关控制。
  - 将工作室品牌文案、呼吸节拍方案、心情反思语、默认每日正念习惯、周节律数据、黏土 Token 预设与页脚信息集中存放在 `src/content.ts` 中并按区块索引，勾选状态、自定义仪式、完成呼吸轮次与心情选择持久化至 `localStorage`。

## 变量
- [BRAND] — 正念工作室与疗愈应用名称（默认值：「揉云慢作室」）。显示在悬浮胶囊导航栏、首屏与工作室页脚中的虚构正念习惯与呼吸工作室名称。
- [TAGLINE] — 温暖的工作室核心副标题（默认值：「揉进日常的软弹呼吸停顿与轻柔习惯，陪思绪慢慢落回当下。」）。显示在首屏主标题下方的一句话说明。
- [PRIMARY_CTA] — 首屏与导航主行动按钮文案（默认值：「体验呼吸黏土球」）。平滑滚动至并高亮交互式呼吸球的短行动文案。
- [STUDIO_ADDRESS] — 虚构工作室街道地址（默认值：「晴坡街区椴树里 48 号」）。展示在工作室页脚中的虚构街道与街区地址。
- [CONTACT_EMAIL] — 虚构工作室联系邮箱（默认值：「care@mellowcraft-studio.example」）。使用虚构的 `.example` 域名。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/claymorphism-3d-wellness-app-specimen（默认：保留；删除本行即可移除）

以下「页面与区块」中的示例文案按默认值编写。如果你的变量值不同，请按相同字数、语气与结构重写每一处标题、段落、标签与画面说明；布局、配色、字体与动效保持不变。
请将所有文案、资源路径与链接集中在单个内容文件（如 `src/content.ts`）中并按区块组织，方便后续替换内容而无需改动组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/claymorphism-3d-wellness-app-specimen?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
