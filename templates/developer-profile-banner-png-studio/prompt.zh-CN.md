> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 开发者个人资料横幅 PNG 工作室

请严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的值；其余所有内容均保持不变。

## 简介
一个纯客户端离线的 2x PNG 与矢量 SVG 开发者个人资料横幅生成器（[BRAND]，预加载「[SAMPLE_NAME]」、「[SAMPLE_ROLE]」、「[SAMPLE_HANDLE]」）。支持创作者在 GitHub README（1280x320）、X Header（1500x500）与 LinkedIn Cover（1584x396）画布之间切换，微调瑞士网格 / 终端 / 蓝图主题与几何纹样，编排技术栈胶囊标签，并离线导出高清 2x PNG 与独立 `.svg` 文件。

- 目标受众：希望打磨 GitHub 与社交主页视觉呈现的软件工程师、独立开发者、开源维护者、DevRel 创作者与技术创始人。
- 核心目标：在 30 秒内产出设计机构水准的开发者主页横幅，提供实时比例安全区辅助线（精准标出 X / LinkedIn 圆形头像的遮挡区域），并确保导出清晰锐利的 2x PNG 与 SVG 文件。
- 视觉调性：犀利克制的瑞士平面设计工具——无干扰的实时画布主视觉、清晰的等宽参数遥测，以及即点即得的触感式导出体验。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)、@fontsource/fraunces (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 务必在 vite.config.ts 中设置 base: './' 与 build.sourcemap: false，以确保 dist/index.html 通过相对路径 ./assets/... 加载脚本与样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/inter (400, 500, 600, 700)、@fontsource/jetbrains-mono (400, 500, 600) 与 @fontsource/fraunces (500, 600, 700)。
  - 构建共享的确定性 SVG/Canvas 渲染器（`src/lib/renderBanner.ts`），确保实时预览、下载的独立 `.svg` 文件以及导出的 2x Retina `.png`（通过离屏 HTML5 Canvas 以 `2 * width x 2 * height` 清晰栅格化）实现 100% 像素级一致，绝不依赖脆弱的第三方截图库。
  - 内置可切换的**个人头像安全区叠加层**（标示 X / LinkedIn 左下角圆形头像的叠加位置，但绝不烘焙进导出的 PNG/SVG 文件），并将保存的横幅预设持久化至 localStorage。

## 变量
- [BRAND] — 主页横幅工作室名称（默认值：「头图工坊」）。虚构的视觉资产生成工具品牌
- [BRAND_SLUG] — 小写域名标识（默认值：「headerforge」）。用于导出的 PNG/SVG 文件名
- [SAMPLE_NAME] — 横幅默认开发者姓名（默认值：「林致远」）。可编辑的示例创作者姓名
- [SAMPLE_ROLE] — 横幅默认身份主标题（默认值：「资深前端架构师 · 动效工具开发者」）。可编辑的副标题
- [SAMPLE_HANDLE] — 横幅默认账号 / 网址行（默认值：「github.com/linzy · linzhiyuan.dev」）。横幅底部的可编辑元信息
- [CREDIT] — 在页脚保留一个小巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/developer-profile-banner-png-studio（默认值：yes；删除此行即可移除）

「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请按相同的长度、语气和结构重写每一处标题、段落、标签和图像描述。布局、色彩、字体与动效保持不变。
请将所有文案、图像路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/developer-profile-banner-png-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
