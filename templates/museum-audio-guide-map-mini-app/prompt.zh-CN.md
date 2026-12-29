> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 美术馆语音导览与展厅地图小程序

请严格按照下方规范构建本应用。将 `[VARIABLES]` 替换为你自己的内容，其余布局、配色、字体与交互保持不变。

## 简介
构建 `[BRAND]`，一款面向移动端的交互式美术馆语音导览、三位展品编号键盘与建筑展厅平面图小程序，服务于主题特展「`[EXHIBITION_TITLE]`」，涵盖四大虚构展翼（`[WING_SUITE]`）与八件虚构馆藏展品（101–108）。在移动端视口（<= 640px，按 390x844 验证）下，应用全屏无框铺满视口，呈现沉静典雅的文化小程序外壳，保证零横向溢出，配有顶部小程序胶囊栏、底部常驻迷你播控条以及 4 标签原生底部导航栏（「地图」「拨号」「导览」「路线」）。在桌面端视口（> 640px，按 1440x900 验证）下，呈现温润的石灰岩工作室策展舞台：左侧为交互式场景与展翼控制台，居中偏右为无商业硬件特征的哑光石材外框移动视口容器（402x812px，严禁出现任何商业手机硬件外观轮廓）。

- 目标用户：美术馆观众、展览策展人、文化场馆团队，以及设计文化类移动端小程序的交互设计师。
- 核心目标：营造静谧且富有触感的看展陪伴体验——轻点平面图朱砂导视针、在数字键盘输入三位展签编号（101–108）、拖动带同步字幕的 Web Audio 环境声导览播放器，或追踪 45 分钟精选路线进度，均可在 100% 离线状态下丝滑响应。
- 视觉与文案气质：宁静、学术、克制的新中式暖纸建筑美学——不疾不徐的展签叙事、考究的衬线层级、明晰的导视体系，零商业喧嚣。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`，确保静态文件在任意子路径下无误加载且不生成 source map。
  - 在 `src/main.tsx` 中导入 `@fontsource/cormorant-garamond`（500、600、700）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500）；严禁加载外部字体 CDN。
  - 在 `tailwind.config.js` 中配置 `fontFamily` 变量：`serif`（'Cormorant Garamond', Georgia, serif）、`sans`（'Inter', sans-serif）与 `mono`（'JetBrains Mono', monospace），并为展品编号与音频时间码启用 `tabular-nums` 等宽数字。
  - 将全部场馆身份文案、四大展翼元信息、8 件虚构展品（101–108）的分段同步字幕时间轴、展厅坐标与 45 分钟精选路线步骤集中存放在 `src/content.ts`。
  - 在 `src/lib/galleryAudio.ts` 中实现零外部依赖的 Web Audio API 展厅环境声导览与音色合成引擎（为每件展品生成舒缓五声调式和声声景与柔和语流律动包络，并附带温润木鱼/陶瓷感按键轻响），在 `src/lib/guideStore.ts` 中实现基于 `localStorage` 的已看展品与收藏持久化。

## 变量
- [BRAND] — 美术馆或艺术馆名称（默认值：「形器馆」）。显示在小程序顶栏、平面图图例与桌面策展控制台中的虚构美术馆名称。
- [EXHIBITION_TITLE] — 当前特展标题（默认值：「静器与刻光」）。显示在馆名下方的当前虚构策展主题副标题。
- [ROUTE_LABEL] — 精选路线名称（默认值：「45 分钟精选导览路线」）。贯穿 101–108 号展品的策展导览路线标题。
- [WING_SUITE] — 馆内四大展翼名称（默认值：「东院回廊 · 陶铜雅厅 · 石影圆厅 · 纸墨轩」）。以中点分隔的四处虚构建筑展翼，展示于平面图与展翼筛选胶囊。
- [STAGE_SUBTITLE] — 桌面端展示副标题（默认值：「交互式展厅平面导览、三位展品编号键盘与环境声同步字幕导览。」）。显示在桌面控制台场景切换按钮上方的精炼说明。
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」并链接至 https://vibefather.ai/t/museum-audio-guide-map-mini-app（默认：开启；删除本行即可移除）

下方「页面与区块」中的示例文案按默认值编写。若你修改了变量，请按同等篇幅、语气与结构重写各处标题、说明、标签与视觉内容；布局、配色、字体与动效规范保持不变。
请将全部文案、素材路径与链接集中维护在单一内容文件（例如 `src/content.ts`）中并按区块组织，方便后续更换内容而不改动组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/museum-audio-guide-map-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
