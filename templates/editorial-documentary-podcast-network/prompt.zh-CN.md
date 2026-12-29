> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 纪实播客与深度音频期刊官网

请严格按照以下规范构建此网站。仅将 `[VARIABLES]` 替换为你自己的内容，其余设计、结构与交互保持不变。

## 简介
为独立纪实音频与深度调查播客厂牌 [BRAND]（「[NETWORK_TAGLINE]」，编辑部位于 [BUREAU_CITY]）打造馆藏级编辑部旗舰官网。全站铺陈于温润典藏米纸画布之上，配以深松烟墨黑、陶土朱印强调色与矿物松石青几何版画插图，核心由底部常驻的 Web Audio 合成音频迷你播放器驱动——内置可拖拽交互的高 DPI HTML5 Canvas 波形、倍速切换与章节快进快退。首屏将旗舰节目 [FEATURED_SHOW] 的深度专题报道与实时同步高亮逐字稿阅读器并列呈现；向下依次展开覆盖建筑、设计、科学、历史四大品类的原创节目目录（配独立定制版画风 SVG 专辑封套）、可将任意单集直接载入全局播放器与逐字稿的交互式分季单集台账、三档无广告听友赞助会员方案（含 [ARCHIVIST_PRICE]/月 典藏家档位与私人 RSS 开通弹窗），以及支持交互封套预览的实体黑胶唱片与线装出版物展陈。

- 目标受众：独立纪实音频创作者、播客厂牌、文化期刊编辑部、声音设计师，以及追求无广告深度非虚构叙事的高黏性听众。
- 核心目标：营造极具辨识度的独立纸本期刊与模拟磁带录音室氛围，让访客通过常驻 Web Audio 播放器与同步逐字稿顺畅边听边读，并将深度读者转化为长期无广告赞助会员或实体版画/黑胶藏家。
- 语气风格：文学感、温润、从容、富有纸张触感且恪守新闻纪实克制——如同收藏级纸质杂志与便携开盘磁带录音机的结合体。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/newsreader (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 初始化与工程配置：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build: { sourcemap: false }`，保证打包资源在任意相对静态路径下稳定加载且不输出 source map。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字体：`@fontsource/newsreader/400.css`、`400-italic.css`、`500.css`、`600.css`、`700.css`，`@fontsource/plus-jakarta-sans/400.css`、`500.css`、`600.css`、`700.css`，以及 `@fontsource/ibm-plex-mono/400.css`、`500.css`、`600.css`。
  - 在 `tailwind.config.js` 中配置自定义主题令牌，映射衬线体（`Newsreader`）、无衬线体（`Plus Jakarta Sans`）、等宽体（`IBM Plex Mono`），以及温润典藏米纸（`#F4EFE6`）、压纹象牙纸页（`#FBF8F2`）、松烟墨黑（`#181715`）、陶土朱砂印（`#B8442A`）、矿物松石青（`#1F5B53`）与古铜赭黄（`#B6862C`）。
  - 将全部品牌变量、4 档原创节目（含多分季单集列表、独立波形柱数组、6 段带时间戳同步逐字稿与音频合成预设）、赞助会员方案与 3 款实体黑胶/纸本出版物统一存放在单文件 `src/content.ts` 中。
  - 使用纯 Web Audio API 编写 `src/lib/audioEngine.ts`，为四大品类分别合成温润悦耳、低音量不刺耳的纪实声景（建筑类：温暖木质马林巴与厅堂共鸣；设计类：柔波电钢琴和弦与机械节拍；科学类：低通海风基底与清透泛音钟鸣；历史类：温暖大提琴五度长音与柔和模拟底噪），并叠加与当前逐字稿段落同步的轻柔语流律动包络。绝不自动播放，仅在点击播放后初始化 AudioContext，并完整支持暂停、拖拽跳转、倍速调节与音量静音。
  - 页面主容器底部预留充足安全间距（`pb-28 sm:pb-24`），确保底部常驻迷你播放器永不遮挡页脚版权与链接，并启用 `overflow-x-clip` 确保 1440x900 桌面端与 390x844 移动端零横向溢出。

## 变量
- [BRAND] — 播客厂牌名称（默认：「田野声志 Fieldnote」）。虚构独立纪实播客与音频期刊品牌。
- [NETWORK_TAGLINE] — 编辑部报头副标（默认：「独立纪实音频与田野非虚构期刊」）。刊印于厂牌报头下方的精炼大报体副标题。
- [FEATURED_SHOW] — 旗舰纪实节目名（默认：「木构与回响」）。首屏重点推介的核心音频剧集名称。
- [ARCHIVIST_PRICE] — 主推赞助会员月费（默认：「$14」）。主推典藏家会员档位的按月赞助金额。
- [BUREAU_CITY] — 编辑部驻地城市（默认：「蒙特利尔 · 京都」）。印于页脚版本说明中的虚构制作驻地。
- [CREDIT] — 在页脚保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/editorial-documentary-podcast-network（默认：yes；删除本行即可移除）。

以下「页面与区块」中的示例文案按默认值撰写。若你修改了变量值，请同步改写每一处标题、段落、标签与画面语义，保持相同的篇幅、语气与结构，布局、色彩、排版与动效保持不变。
将全部文案、素材路径与链接集中保存在单一内容文件（例如 `src/content.ts`）中并按区块索引，方便后续只改内容不动组件。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/editorial-documentary-podcast-network?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
