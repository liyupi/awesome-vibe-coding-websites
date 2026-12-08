> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 开发者个人资料横幅 PNG 工作室

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个纯客户端、离线运行的 2x PNG 与矢量 SVG 开发者个人资料页头图生成器（[BRAND]，预置 '[SAMPLE_NAME]'、'[SAMPLE_ROLE]'、'[SAMPLE_HANDLE]'）。让开发者可在 GitHub README（1280x320）、X Header（1500x500）和 LinkedIn Cover（1584x396）画布之间切换，调整 Swiss/Terminal/Blueprint 主题与几何图案，精心挑选技术栈标签（stack pills），并离线导出清晰的 2x PNG 和独立 `.svg` 文件。

- 受众：软件工程师、独立开发者（indie hackers）、开源维护者、DevRel 创作者，以及打磨自己 GitHub 与社交资料的技术创始人。
- 目标：在 30 秒内产出机构级（agency-grade）开发者资料横幅，具备实时宽高比安全区（在 X/LinkedIn 上显示精确的头像重叠圆！），并保证清晰的 2x PNG + SVG 下载。
- 基调：锋利的 Swiss 图形工具——无干扰的实时画布主视觉、清晰的等宽字体遥测信息，以及即时的触感式导出。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)、@fontsource/fraunces (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/inter（400、500、600、700）、@fontsource/jetbrains-mono（400、500、600）和 @fontsource/fraunces（500、600、700）。
  - 构建一个共享的确定性 SVG/Canvas 渲染器（`src/lib/renderBanner.ts`），使实时预览、下载的独立 `.svg` 文件和导出的 2x Retina `.png`（通过离屏 HTML5 Canvas 以 `2 * width x 2 * height` 干净地栅格化）100% 像素级一致，且绝不依赖脆弱的第三方截图库。
  - 包含一个可选的可切换 **Profile Avatar Safe-Zone Overlay**（显示 X/LinkedIn 圆形头像在左下角的重叠位置，绝不烘焙进导出的 PNG/SVG），并将保存的横幅预设持久化到 localStorage 中。

## 变量
- [BRAND] — 个人资料横幅工作室名称（默认："HeaderForge"）。虚构的视觉资产生成器品牌
- [BRAND_SLUG] — 小写域名标识（默认："headerforge"）。用于导出的 PNG/SVG 文件名
- [SAMPLE_NAME] — 横幅上的默认开发者姓名（默认："Daniel Sato"）。可编辑的示例创作者姓名
- [SAMPLE_ROLE] — 横幅上的默认标题（默认："Staff Frontend Architect & Motion Tools"）。可编辑的副标题
- [SAMPLE_HANDLE] — 默认标识 / URL 行（默认："github.com/dsato · danielsato.dev"）。横幅上可编辑的页脚元数据
- [CREDIT] — 在页脚保留一个小的 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/developer-profile-banner-png-studio（默认：是；删除此行即可移除）

页面与区块（Pages & Sections）下的文案是按默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/developer-profile-banner-png-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
