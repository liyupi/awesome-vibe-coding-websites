> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 黑胶唱片收藏目录应用

请严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的值；其余所有内容均保持不变。

## 简介
一款无边框日间档案风的黑胶唱片收藏目录 PWA 应用（[BRAND]，唱片箱副标题「[DEFAULT_SHELF]」，唱头「[DEFAULT_CARTRIDGE]」）。将原创中世纪现代主义几何 SVG 唱片封套与转速 / 品相筛选、交互式黑胶抽出抽屉、「随机点播」转盘轮盘、实时唱针损耗小时仪表盘以及 localStorage 本地持久化融为一体。

- 目标受众：黑胶唱片藏家、Hi-Fi 试听室发烧友、淘碟爱好者与模拟音乐拥趸。
- 核心目标：让翻阅个人黑胶架、挑选今夜聆听曲目以及记录唱头唱针使用时长，如同指尖拂过厚实纸板唱片封套般温润有质感。
- 视觉调性：中世纪唱片封套档案馆——温暖的未涂布博物馆纸张、深邃的黑胶纹槽炭黑、焦赭与钴蓝包豪斯封面强调色，以及富有触感的目录排版。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 务必在 vite.config.ts 中设置 base: './' 与 build.sourcemap: false，以确保 dist/index.html 通过相对路径 ./assets/... 加载脚本与样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk (500, 600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500, 600)。
  - 渲染纯粹的无边框移动 PWA 布局（在桌面端于沉静的 `#ECE8DF` 纸面背景上呈现 `max-w-[430px] min-h-screen mx-auto`，在 390x844 移动端原生贴边铺满——绝不绘制假 iPhone 边框、刘海、灵动岛或假系统状态栏）。
  - 创建程序化中世纪现代主义几何 SVG 专辑封面生成器（`src/components/ModernistSleeve.tsx`），为虚构唱片生成 12 张以上辨识度鲜明、堪比画廊展品的瑞士 / 构成主义 / 爵士海报风黑胶封套；并实现点击滑出黑胶盘面预览、「随机点播」轮盘、实时唱针损耗时长追踪器（`localStorage`）、新增压片抽屉与 CSV 导出功能。

## 变量
- [BRAND] — 黑胶目录应用名称（默认值：「纹匣」）。虚构的模拟音乐藏家 PWA 品牌
- [DEFAULT_SHELF] — 收藏顶栏副标题（默认值：「试听室 · 16 张压片收藏」）。不含公历年份的唱片箱摘要标签
- [DEFAULT_CARTRIDGE] — 默认唱机唱头标签（默认值：「裸钻柴田动圈唱头」）。不含真实品牌名的通用唱头类型
- [CREDIT] — 在页脚保留一个小巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/vinyl-record-collection-catalog-app（默认值：yes；删除此行即可移除）

「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请按相同的长度、语气和结构重写每一处标题、段落、标签和图像描述。布局、色彩、字体与动效保持不变。
请将所有文案、图像路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/vinyl-record-collection-catalog-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
