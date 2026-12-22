> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 电子通讯报头横幅工作室

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的内容；其余一切保持不变。

## 简介
一款纯客户端离线 2x PNG 与矢量 SVG 编辑风电子通讯报头及单期封面工作室（[BRAND]，示例刊物「[SAMPLE_PUB]」，期号「[SAMPLE_ISSUE]」，标题「[SAMPLE_HEADLINE]」）。支持 5 款报刊/专著印刷主题，像素级精准生成 2400×800 邮件报头、2400×1260 单期 OG 分享封面与 2160×2160 方形摘要卡。

- 受众：独立电子通讯作者、技术专栏作家、媒体创始人以及发布周度通讯的研究分析师。
- 目标：让独立作者在离线状态下 20 秒内即可制作出极具辨识度的报刊级视觉报头与风格统一的周刊封面横幅。
- 基调：典藏大报印刷工作室——温润的无涂布新闻纸质感、利落的双线编辑几何框、庄重宏阔的衬线体报头，以及轻松无感的离线导出体验。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 生成静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置：
  - 务必在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保 `dist/index.html` 加载相对路径 `./assets/...` 脚本与样式表（绝不使用绝对路径 `/assets/...`）。
  - 在 `src/main.tsx` 中引入 `@fontsource/cormorant-garamond`（500、600、700）、`@fontsource/plus-jakarta-sans`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500、600）。
  - 构建共享的确定性 SVG 生成器（`src/lib/mastheadRenderer.ts`），统一处理经典报纸双细线、居中与非对称编辑报头、智能多行标题换行与精致刊尾徽标，确保实时校样预览、独立 `.svg` 下载与离屏 2x HTML5 Canvas `.png` 导出在全部 3 种宽高比下实现 100% 严丝合缝的一致性。
  - 使用 localStorage 持久化已保存的刊物报头，并内置 6 款精选初始刊物风格预设。

## 变量
- [BRAND] — 电子通讯报头工作室名称（默认值：「印报台」）。虚构的编辑视觉资产工作室
- [BRAND_SLUG] — 小写域名标识（默认值：「gazettehead」）。用于导出的 PNG/SVG 文件名前缀
- [SAMPLE_PUB] — 默认刊物报头名称（默认值：「静默编译器」）。可编辑的报刊报头铭牌
- [SAMPLE_ISSUE] — 默认期号元数据缎带（默认值：「第 38 期 · 每周随笔 · 预计阅读 6 分钟」）。不含具体年份的可编辑刊期栏
- [SAMPLE_HEADLINE] — 默认主打文章标题（默认值：「设计真正尊重人类注意力的工具」）。可编辑的单期封面主标题
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/newsletter-masthead-banner-studio 的小号「Template by VibeFather」链接（默认：保留；删除此行即可移除）

「页面与区块」下的文案均按默认值编写。如果你的变量值不同，请按相同长度、基调与结构重写每一条标题、段落、标签与画面说明。布局、色彩、字体与动效保持原样。
请将所有文案、图片路径与链接集中存放在一个内容文件中（例如 `src/content.ts`），按区块键值索引，以便日后无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/newsletter-masthead-banner-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
