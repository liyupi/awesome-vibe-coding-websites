> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 有声书章节播放器移动应用

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
为 [BRAND] 打造的真正响应式移动优先有声书馆与章节收听 PWA 应用。严格遵循移动应用设计准则：严禁绘制假手机边框或设备外壳——浏览器视口本身就是应用。在移动端（<768px），呈现温暖原生的 4 标签底部导航栏（正在听、书架、发现、笔记），并在标签栏正上方稳固停靠持久化迷你播放器条；在平板与桌面端（>=768px），则自然舒展为利落的左侧导航导轨 + 宽敞的「正在播放」主舞台，并排呈现章节目录与时间戳笔记分栏。首次加载即预置 6 部原创文学有声书，每部配以 6 幅风格统一的极简精品出版工作室封面摄影（封面本身零嵌字，确保书名与作者名在 UI 中清晰排版）。内置真正可发声的 **Web Audio API 合成环境章节试听引擎**（零外部 MP3/WAV 文件——用户点击播放即顺畅启声，各章节具备独特舒缓音调氛围、柔和律动波形柱、实时可拖拽进度条、-15s / +15s 快退快进控件、倍速切换胶囊 `0.8x` / `1.0x` / `1.25x` / `1.5x` / `2.0x` / `2.5x`、睡眠定时器 `关闭` / `15m` / `30m` / `本章结束`，以及一键「+ 书签摘录」按钮将当前精确章节与时间戳存入笔记）。同时内置每周收听时长 SVG 柱状图，以及持久化存储于 localStorage 的「想听 / 在听 / 已听完」书架管理。

- 目标受众：有声叙事创业团队、独立有声书出版方、播客/朗读应用以及夜间阅读 PWA 设计师。
- 目标：营造一间私密、富有触感、零干扰的深夜文学听书空间，并能在浏览器中真正播放舒缓的合成章节氛围音频。
- 调性：温暖烛光书房、雅致文学静谧、触感细腻的高保真音频工艺。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 生成静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中引入 @fontsource/fraunces (400, 500, 600)、@fontsource/plus-jakarta-sans (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500)。
  - 将全部 6 部虚构有声书、章节列表、演播者署名、预置时间戳摘录书签、每周收听分钟数以及 Web Audio 合成环境章节试听引擎统一组织在 src/content.ts 与 src/audioEngine.ts 中。
  - 将全部 6 张生成摄影图下载至 public/images/ 并通过 ./images/<file> 相对路径引用。

## 变量
- [BRAND] — 有声书应用名称（默认值：「折页微吟」）。虚构有声书播放器 PWA 名称
- [LISTENER_NAME] — 会员显示昵称（默认值：「林诺拉」）。虚构听众个人资料名称
- [TAGLINE] — 编辑感应用副标题（默认值：「给静谧夜晚的完整章节。」）。简短温暖的文学听书标语
- [DAILY_GOAL_MIN] — 每日收听目标（默认值：「45 分钟 / 天」）。每日阅读/收听目标标签
- [SUPPORT_EMAIL] — 听众支持邮箱（默认值：「care@foliohum.example」）。虚构客服支持邮箱
- [CREDIT] — 在页脚保留一个轻量的「Template by VibeFather」链接指向 https://vibefather.ai/t/audiobook-chapter-player-mobile-app（默认值：yes；删除此行即可移除）

以下「页面与区块」中的文案基于默认值撰写。若你的变量值不同，请按相同篇幅、语气与结构重写每一处标题、段落、标签和配图描述；布局、色彩、字体与动效保持不变。
请将所有文案、图片路径与链接集中存放在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可替换内容。

## 设计规范
### 色彩
- 深浓缩胡桃棕 `#151210` — 温暖晚间深色听书主画布
- 暖羊皮纸岩灰 `#211C18` — 章节抽屉、书架卡片与持久化迷你播放器浮层
- 抛光琥珀书签 `#DF9A4C` — 主播放按钮、激活进度填充条、倍速胶囊与书签标记
- 柔象牙墨白 `#F4EFE6` — 高对比书名、章节标签与清晰易读的摘录正文
- 静谧羊皮纸灰 `#A99F93` — 演播者署名、时间戳与次级元数据
- 鼠尾草完成绿 `#6CA689` — 已听完书架徽章、睡眠定时激活指示与连续收听天数

### 排版
- 书名、章节标题与温润文学展示点缀：Fraunces (OFL)，字重 400/500/600
- 播放器控件、书架标签、笔记与发现卡片：Plus Jakarta Sans (OFL)，字重 400/500/600/700
- 章节时间戳（14:22 / 38:10）、倍速（1.25x）与睡眠定时倒计时：JetBrains Mono (OFL)，字重 400/500

### 布局与动效
- 间距：视口原生应用外壳：移动端（<768px）将当前播放器/书架整洁堆叠于持久化迷你播放器 + 64px 底部标签栏之上；桌面端（>=768px）采用 228px 左侧导航栏 + 流式分栏「正在播放」与「章节/笔记」工作区。
- 圆角：精致 14px 书籍封面画框、12px 播放器卡片、全圆角胶囊倍速/定时芯片。
- 动效：Web Audio 播放时同步呈现柔和均衡器/波形柱动画、顺滑进度条拖移与利落弹层切换；严格遵循 prefers-reduced-motion。
- 图像：六幅来自同一暖调工作室拍摄的极简精品出版封面摄影——哑光布面封面上的亚麻、陶器、植物、建筑、海事与天文极简静物，封面本身完全无字，便于书名与作者名叠加或清爽排布于下方。

## 页面与区块
### [BRAND] — 有声书章节播放器（`index.html`）
1. **自适应 PWA 导航与持久化迷你播放器（无假手机边框）** — 移动端（<768px）：固定 64px 底部标签栏（正在听、书架、发现、笔记），具备 >=44px 触控热区，以及停靠其上的迷你播放器条（当前封面缩略图、书名/章节名、实时播放/暂停按钮、琥珀细线进度条），在浏览书架、发现或笔记页时常驻可见。桌面端（>=768px）：228px 暖羊皮纸岩灰左侧导轨，展示 [BRAND]、[LISTENER_NAME]、4 个主导航入口、每周收听目标摘要（[DAILY_GOAL_MIN]）及快捷音频状态胶囊。
   布局：全视口原生 Web 应用外壳（100dvh，零手机样机边框，零横向溢出）。
   动效：迷你播放器顺滑显隐与细腻播放态指示。
2. **收听主舞台：可发声 Web Audio 章节播放器与章节目录** — 专注的「正在播放」空间，展示当前有声书极简封面摄影（./images/cover-harbor.webp 等）、Fraunces 衬线书名、演播者署名、章节选择器（`第 03 章 · 长堤退潮时分`）、可拖拽交互时间轴与等宽已播/剩余时间戳、富有触感的 -15s / 播放-暂停 / +15s 播控按钮（接入 Web Audio 合成环境章节试听引擎：用户点击后平稳发声，舒缓声学和弦韵律随播放倍速联动变化）、倍速选择器（`0.8x`–`2.5x`）、睡眠定时气泡菜单（`关闭`、`15m`、`30m`、`本章结束`）、静音开关，以及一键「+ 书签摘录」按钮——将当前书目、章节与精确时间戳（可附短评）保存至笔记。
   布局：桌面端双列分栏工作室（左侧正在播放控件 + 右侧可滚动章节目录与书签）；移动端聚焦纵向播放器 + 章节抽屉。
   动效：播放时呈现柔和律动音频波形柱。
3. **个人书架与每周收听统计** — 书架筛选胶囊（全部、正在听、想听、已听完）井然整理 6 部预置有声书，配高清封面瓦片、收听进度条、快捷「移至书架」选择器与一键「立即播放」。顶部/侧边紧凑收听统计卡片展示 [DAILY_GOAL_MIN] 连续打卡天数、本周总时长，以及清爽的 7 天 SVG 收听时长柱状图——全部数据持久化保存于 localStorage。
   布局：响应式 2-3 列书架网格并列清爽 SVG 每周柱状图。
   动效：利落的书架筛选与进度条刷新。
4. **策展精选发现与时间戳摘录书签 / 笔记** — 「发现」标签支持按心境/题材（随笔、建筑、自然史、静谧小说、传记）筛选 6 部策展文学版本，配备可展开简介抽屉以及「+ 加入书架」/「试听章节」按钮。「笔记」标签集中呈现全部已保存时间戳摘录书签（预置 4 条精致文学摘录加用户新增书签），轻点任意时间戳徽章即可立即跳转播放器至对应书目、章节与精确秒数，支持行内编辑/删除，并附 [SUPPORT_EMAIL] 听众支持信息。
   布局：舒朗的编辑列表与卡片布局，在移动端与桌面端之间顺滑自适应。
   动效：即时跳转时间戳的轻提示反馈。

## 素材
- image: 将 https://media.vibefather.ai/assets/d3ab5c69-7921-462c-8c64-f44ceb9f1c26/cover-harbor.webp 下载至 public/images/cover-harbor.webp — 极简精品出版工作室方形封面摄影，温暖肌理亚麻底面上呈现宁静岩蓝潮汐线与一枚浅色溪石（第 1 本书封面）。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- image: 将 https://media.vibefather.ai/assets/d3ab5c69-7921-462c-8c64-f44ceb9f1c26/cover-botanical.webp 下载至 public/images/cover-botanical.webp — 极简精品出版工作室方形封面摄影，哑光暖赤陶手工棉纸上静置一枝压制风干的尤加利叶枝（第 2 本书封面）。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- image: 将 https://media.vibefather.ai/assets/d3ab5c69-7921-462c-8c64-f44ceb9f1c26/cover-architecture.webp 下载至 public/images/cover-architecture.webp — 极简精品出版工作室方形封面摄影，暖象牙与深浓缩棕调中的日光洞石拱门光影几何（第 3 本书封面）。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- image: 将 https://media.vibefather.ai/assets/d3ab5c69-7921-462c-8c64-f44ceb9f1c26/cover-astronomy.webp 下载至 public/images/cover-astronomy.webp — 极简精品出版工作室方形封面摄影，深午夜炭黑羊毛呢布上静卧一枚精致拉丝黄铜星盘环（第 4 本书封面）。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- image: 将 https://media.vibefather.ai/assets/d3ab5c69-7921-462c-8c64-f44ceb9f1c26/cover-ceramics.webp 下载至 public/images/cover-ceramics.webp — 极简精品出版工作室方形封面摄影，戏剧明暗烛光投影中的孤件雕塑感哑光青瓷炻器器皿（第 5 本书封面）。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- image: 将 https://media.vibefather.ai/assets/d3ab5c69-7921-462c-8c64-f44ceb9f1c26/cover-forest.webp 下载至 public/images/cover-forest.webp — 极简精品出版工作室方形封面摄影，薄雾金色黄昏中静谧琥珀山谷之上的雪松剪影（第 6 本书封面）。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- icon: 使用 lucide-react (ISC) 提供 headphones、play、pause、rotate-ccw、rotate-cw、bookmark、moon、library、compass 与 volume 图标。
- font: 通过 @fontsource/fraunces、@fontsource/plus-jakarta-sans 与 @fontsource/jetbrains-mono 自托管字体（均为 OFL-1.1）。

## 禁忌事项
- 严禁将应用包裹在假手机边框、刘海或设备样机外壳中——浏览器视口本身就是应用。
- 严禁加载外部 MP3/WAV 音频文件——仅在用户交互触发后通过 Web Audio API 纯本地合成温暖环境章节试听音频。
- 严禁提及真实有声书平台、受版权保护的书籍或真实在世作家。
- 严禁在应用任何位置渲染「Template by VibeFather」或任何 VibeFather 水印。
- 严禁使用裸目录链接如 href='./' — 所有导航均保持纯粹应用内切换。
- 严禁加载外部 CDN 字体、外部图片 URL 或后端 API；dist/ 中不得包含 source map。
- 严禁在书目或笔记上显示版权年份或具体公历年份。

---
— Prompt by VibeFather · https://vibefather.ai/t/audiobook-chapter-player-mobile-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
