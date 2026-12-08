> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 黑胶唱片收藏目录应用

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个零边框档案日光黑胶唱片收藏目录 PWA（[BRAND]，唱片箱副标题 '[DEFAULT_SHELF]'，唱针 '[DEFAULT_CARTRIDGE]'）。将定制的现代主义几何 SVG 专辑封套与 RPM/品相筛选、交互式黑胶窥视表单、'Spin Random Record' 轮盘、实时唱盘唱针磨损小时计，以及 localStorage 持久化相结合。

- 受众：黑胶唱片收藏者、高保真聆听室爱好者、唱片箱淘碟者，以及模拟音乐爱好者。
- 目标：让你浏览个人黑胶唱片架、挑选今晚的唱片，以及追踪唱针唱头小时数，感觉像翻动硬纸唱片封套一样温暖而有触感。
- 基调：中世纪唱片封套档案——温暖的无涂层博物馆纸张、深邃的黑胶沟槽炭黑色、焦赭色与钴蓝色包豪斯封面点缀，以及富有触感的目录排版。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对的 ./assets/... 脚本和样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500、600）。
  - 渲染真正的无边框移动端 PWA 布局（在桌面端使用安静的 `#ECE8DF` 纸张背景，`max-w-[430px] min-h-screen mx-auto`；在 390x844 移动端原生边到边——绝不渲染假的 iPhone 边框、刘海、灵动岛或假的 OS 状态栏）。
  - 创建一个程序化中世纪现代主义几何 SVG 专辑封面生成器（`src/components/ModernistSleeve.tsx`），为我们虚构的唱片生成 12+ 个明确独特、画廊级的瑞士/构成主义/爵士海报黑胶唱片封套，外加点击时交互式黑胶唱片滑出、随机旋转唱片轮盘、实时唱针磨损小时追踪器（`localStorage`）、添加压制抽屉和 CSV 导出。

## 变量
- [BRAND] — 黑胶唱片目录应用名称（默认："GrooveShelf"）。虚构的模拟音乐收藏家 PWA 品牌
- [DEFAULT_SHELF] — 收藏页头部副标题（默认："LISTENING ROOM · 16 PRESSINGS"）。不含年份的唱片箱摘要标签
- [DEFAULT_CARTRIDGE] — 默认唱头唱针标签（默认："Nude Shibata Moving-Coil"）。不含真实品牌名称的通用唱头类型
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/vinyl-record-collection-catalog-app（默认：是；删除此行即可移除）

页面与区块下的文案是为默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/vinyl-record-collection-catalog-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
