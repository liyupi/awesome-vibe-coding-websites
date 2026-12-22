> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 视频缩略图横幅工作室

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值，其余部分保持不变。

## 简介
一款高流速视觉资产创作工作室 [BRAND]，帮助内容创作者与独立开发者在浏览器中完全离线制作锐利的 16:9 视频缩略图（1280x720）、1:1 播客封面（1200x1200）以及 Open Graph 分享横幅（1200x630）。在 1440x900 首屏即刻进入利落的分屏工作台：（1）吸顶 56px 顶部创作者工具栏，包含播放框几何徽标与 [BRAND]、画幅切换胶囊（16:9 视频缩略图 / 1:1 播客封面 / 1200x630 OG 横幅）、安全区网格开关（仅在预览中标示右下角时长角标区与标题裁切参考线，不写入导出成图）、「导出高清 PNG」主按钮（通过无污染 HTML5 Canvas 2D 配合本地打包字体精确渲染高 DPI 成图并立即下载）以及「预设库 (N)」`localStorage` 抽屉开关；（2）左侧实时美术指导栏（桌面端 410px，390px 移动端切换为编辑/预览双标签），提供 6 套高点击率视觉风格预设（数据对决分屏 / 编辑风粗体大字 / 终端代码揭秘 / 霓虹渐变 / 纪录片色带 / 极简工作室）、6 组精选配色主题，支持编辑眉题徽章（[DEFAULT_BADGE]）、主吸睛标题（[DEFAULT_HEADLINE]）、高亮强调词、对比指标胶囊（如「420ms -> 38ms」或「$0 -> $18K MRR」）、主讲人/频道标签（[CHANNEL_NAME]），以及可选的本地照片上传拖放区（通过 `FileReader` 读取本地图片，支持在画布上干净切换圆形/画框抠图或背景融合效果——默认采用代码绘制的锐利几何/UI 视觉锚点，未上传图片时首屏同样惊艳）；（3）右侧实时画板预览舞台，呈现精准等比缩放画作，并附带迷你「信息流场景预览」开关（在深色/浅色信息流卡片尺寸下即时检验小图辨识度）；（4）侧滑已存预设抽屉，预置 4 套风格鲜明的示例设计并持久化至 `localStorage`。

- 受众：需要脱离笨重设计软件、持续高效产出高点击率视频封面与 OG 分享卡片的视频创作者、技术讲师、播客主播、开发者布道师及独立开发者。
- 目标：提供一款响应迅捷、手感利落的缩略图与社交横幅生成器，确保实时画布预览与离线导出的高 DPI PNG 像素级一致。
- 调性：冲击力强、高点击率导向、工作室级利落感、创作者优先——专为速度与缩略图小尺寸下的瞬间可读性而生。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/bricolage-grotesque (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中导入 `@fontsource/bricolage-grotesque`（600、700、800）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（500、700）。
  - 实现 `src/lib/renderBannerCanvas.ts`，直接通过 HTML5 Canvas 2D 在 1280x720、1200x1200 与 1200x630 三种画幅下绘制全部 6 套视觉风格（通过 `document.fonts.ready` 调用本地打包字体并支持 `FileReader` 本地照片），确保页面预览与下载 PNG 100% 一致且零画布污染。
  - 将 6 套风格配置、6 组配色主题与 4 套示例预设集中存放于 `src/content.ts`；将已保存的横幅持久化至 `localStorage`。

## 变量
- [BRAND] — 缩略图工作室名称（默认：「钩帧工坊」）。虚构的创作者缩略图工作室名称
- [CHANNEL_NAME] — 默认创作者或节目名称（默认：「系统架构周刊」）。虚构的频道或播客名称
- [DEFAULT_BADGE] — 默认缩略图眉题徽章（默认：「深度实测 · 性能基准」）。简短醒目的大写吸睛徽章
- [DEFAULT_HEADLINE] — 默认高点击率主标题（默认：「为什么单文件 SQLite 跑赢集群」）。简短有力的高点击率视频标题
- [DEFAULT_METRIC] — 默认对比指标胶囊（默认：「420ms -> 19ms」）。极具冲击力的前后对比或差值指标胶囊
- [CREDIT] — 在页脚保留一个低调的「Template by VibeFather」链接，指向 https://vibefather.ai/t/video-thumbnail-banner-studio（默认：是；删除此行即可移除）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步重写所有标题、段落、标签与配图，保持相同的篇幅、语气与结构。布局、配色、字体与动效保持不变。
请将所有文案、图片路径与链接集中存放在单个内容文件中（例如 `src/content.ts`），按区块键名索引，方便日后直接替换内容而无需改动组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/video-thumbnail-banner-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
