> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 品牌规范网站

严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值；其余部分保持不变。

## 简介
为一家虚构企业打造一套鲜活的在线品牌手册：标志规范（含安全留白与误用反例）；支持一键复制色值与对比度评级的色彩系统；带实时字样预览的字体字阶；图标体系；插画与摄影准则；带可播放缓动曲线演示的动效规范；附正反例对比的品牌语调；组件预览；常用模板；以及文件下载中心。配备侧边栏导航、站内搜索与明暗主题切换。视觉采用深海蓝 #0D1B3D 与信号电光黄 #FFE14D。

- 目标受众：需要一份单一权威、持续更新的品牌规范文档的设计师、市场人员与工程师团队。
- 核心目标：让任何人都能在几秒内查到对应规范、复制色值或代码、实时查看字样演示并下载可用素材文件。
- 语调风格：精准务实，宛如一份写得极好的技术文档——简明条文、具体正反例，杜绝玄乎的品牌空话。

## 技术栈
- 框架：Vite 6 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：motion (MIT), lucide-react (ISC), @fontsource-variable/unbounded (OFL-1.1), @fontsource-variable/outfit (OFL-1.1), @fontsource/space-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 生成静态文件。无后端、无服务端代码、无外部 API。
- 项目配置：
  - vite.config.ts：base 设为 './'，build.sourcemap 设为 false，不得将 src/ 中的任何文件复制到 dist/。
  - tailwind.config.js：设置 darkMode 为 'class'；扩展颜色 ink #0D1B3D、signal #FFE14D、harbor #1F4E8C、white #FFFFFF、mist #F4F6FA、cloud #DDE3EE、steel #5B6478；所有主题色彩通过 src/index.css 中定义的 CSS 变量使用，以便通过切换 `<html>` 的 class 实现明暗主题无缝切换。
  - src/components/Mark.tsx 以内联 SVG 路径绘制品牌图形标志；src/components/Wordmark.tsx 使用展示字体排印品牌字标，不使用任何 Logo 图片文件。
  - 自写轻量哈希路由读取 location.hash：#/（总览）、#/logo、#/colour、#/type、#/icons、#/imagery、#/motion、#/voice、#/components、#/templates、#/downloads；路由可附带二级锚点（如 #/colour:contrast），跳转后平滑滚至该子区块并闪烁高亮；其余路由切换自动滚回顶部。不引入第三方路由库。
  - src/lib/contrast.ts 导出基于 WCAG 公式实现的 relativeLuminance(hex) 与 contrastRatio(a, b)；src/lib/download.ts 导出工具函数，在浏览器端直接将 SVG 节点、Canvas 或纯文本生成可下载文件。
  - src/search.ts 从 content.ts 构建搜索索引：涵盖每个章节与子区块的标题、关键词与路由。
  - 所有文案、章节、规则、色板、字阶样式、图标列表、缓动曲线、语调正反例、组件与下载项均以强类型对象存于 src/content.ts，组件绝不硬编码文案。

## 变量
- [BRAND] — 企业名称（默认：「柳编科技」）。用于字标、封面以及通过 [BRAND_SLUG] 生成的所有下载文件名。
- [TAGLINE] — 企业一句话简介（默认：「专为繁忙诊所打造的排班软件」）
- [VERSION] — 规范手册版本号（默认：「3.2」）
- [CREDIT] — 在页脚保留一个轻量的「Template by VibeFather」链接，指向 https://vibefather.ai/t/brand-guidelines-website（默认：保留；删除此行即可移除）

「页面与区块」中的文案基于默认值编写。如果你的变量值不同，请按相同长度、语调与结构重写所有标题、段落、标签与配图说明。布局、配色、字体与动效保持原样。
将所有文案、图片路径和链接集中存放在同一个内容文件（例如 `src/content.ts`）中并按区块索引，以便日后无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/brand-guidelines-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
