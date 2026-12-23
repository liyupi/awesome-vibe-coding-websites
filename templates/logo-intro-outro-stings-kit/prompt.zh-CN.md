> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 品牌片头片尾动效套件

严格按照下方规范构建此网站。请使用你的实际内容替换所有 [VARIABLES]，其余设计与技术细节保持不变。

## 简介
打造一款建筑感十足的 **12 组品牌 Logo 片头与片尾动效工作室**，用于个性化演绎品牌名称「[BRAND_NAME]」、副标题「[TAGLINE]」与片尾网址「[DOMAIN_URL]」。内置交互式 **8 款几何徽标选择器**（棱镜菱形、光学光圈、轨道圆环、瑞士十字网格、动态丝带、独石拱门、双层折角、六边节点——全部为纯程序化矢量路径，零外部 Logo 素材），并结合 **12 组确定性 60fps 片头/片尾动画**：（1）**几何丝带展开**；（2）**光学光圈开启**；（3）**金属光泽扫光显影**；（4）**瑞士网格百叶分割**；（5）**动态字距收拢锁版**；（6）**极简墨滴晕染显影**；（7）**建筑线框向实体渐变**；（8）**轨道粒子汇聚成形**；（9）**独石压印与细线切分**；（10）**棱镜色散聚焦**；（11）**极简片尾 CTA 与网址渐显**（`[DOMAIN_URL]`）；（12）**编辑感电影倒计时片头**。支持同步可选的 Web Audio 和声品牌音效（程序合成温润马林巴/铺底合成音色/低频脉冲）、`16:9 / 9:16 / 1:1` 画幅切换、`曜石黑 / 瓷白 / 透明 Alpha` 背景切换、帧级时间轴拖动条、**导出 60fps WebM 与 2x PNG**，以及一键复制 **HTML+GSAP / Remotion TSX / AI Prompt**。

- 受众：制作高质感视频品牌片头的品牌设计师、视频创作者、SaaS 创始人与创意代理团队。
- 目标：零外部素材打造广播级 3–5 秒 Logo 片头与片尾，并输出确定性的 GSAP/Remotion 代码。
- 语气：精品动态品牌工作室质感：利落的几何比例、从容克制的金属光泽显影与细腻精准的声学打磨。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/syne (OFL)、@fontsource/inter (OFL)、@fontsource/jetbrains-mono (OFL)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中引入并自托管所有 `@fontsource` 字体包；零外部字体或 CDN 请求。
  - 规划 18+ 个模块化文件，分布于 `src/motion/`（`emblems.ts` 包含 8 款程序化几何矢量徽标绘制器、`stingRenderers.ts` 包含 12 组确定性 `renderStingAt(ctx, w, h, t, cfg)` Canvas 渲染器、`codeExport.ts` 负责 GSAP/Remotion 代码生成）、`src/audio/`（`sonicLogo.ts` 负责 Web Audio 和声提示音）、`src/export/`（`exportSting.ts`）以及 `src/components/`（`StingSidebar.tsx`、`IdentMonitor.tsx`、`BrandControls.tsx`）。
  - 将播放头初始位置设为 `t = 0.65`（徽标锁版完成并带有流动金属高光），确保首屏截帧即可清晰呈现完整的品牌片头效果。
  - 在任何可复制代码片段（HTML+GSAP / Remotion TSX / CSS）中，始终使用规范的 ESM 包导入语句（例如 `import gsap from 'gsap'` 或 `import { useCurrentFrame, interpolate } from 'remotion'`），严禁写入任何外部 CDN URL（源码中不得出现 jsdelivr、unpkg、cdnjs 或 fonts.googleapis 字符串）。
  - 零控制台报错、零公历年份、零真实注册商标名称、零 `<a href='./'>` 链接。确保在 1440x900 桌面端与 390x844 移动端视口下均具备清晰利落的响应式布局。

## 变量
- [BRAND_NAME] — 品牌字标（默认："曜石建构"）。贯穿全部 12 组 Logo 动效的品牌名称
- [TAGLINE] — 品牌副标题（默认："建筑级软件设计"）。简短精炼的副标语
- [DOMAIN_URL] — 片尾网址（默认："yaoshi.design"）。展示于片尾落版卡片的网站地址
- [CREDIT] — 在页脚保留一处小巧的 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/logo-intro-outro-stings-kit（默认：是；删除本行即可移除）

「页面与区块」中的示例文案均基于默认值编写。若你替换了自定义变量值，请同步改写所有标题、段落、标签与配图，保持相同的篇幅、语气与结构；布局、配色、字体与动效规范维持不变。
请将所有文案、图片路径与链接集中存放于单一内容文件（例如 `src/content.ts`）中并按区块分键管理，以便后续无需修改组件即可快速替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/logo-intro-outro-stings-kit?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
