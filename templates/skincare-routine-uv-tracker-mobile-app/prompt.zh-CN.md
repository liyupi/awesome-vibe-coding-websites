> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 护肤日程与紫外线追踪移动应用

严格按照以下规范构建该网站。将所有 [VARIABLES] 替换为你自己的内容，其余结构、视觉与交互规范保持不变。

## 简介
一款面向虚构植萃护肤品牌 [BRAND] 的透亮移动优先护肤日程规划、活性成分冲突检测、PAO 开封保质期产品架管理与实时紫外线补涂伴侣应用。在移动端视口（<= 640px）下，应用全屏铺满边缘，配有 4 标签磨砂底部导航栏与上滑面板；在桌面端视口（>= 641px）下，则呈现精致的建筑感磨砂玻璃移动展示舞台，并在旁侧配有实时场景控制面板。

- 目标受众：注重日常护肤流程的消费者、关注成分配伍的护肤爱好者，以及正在构建健康美学移动应用的开发者与设计师。
- 核心目标：帮助用户安全叠涂早晚护肤步骤并规避活性成分冲突、直观掌握产品开封后保质期（PAO）、追踪肌肤水润与屏障舒缓趋势，并精准把握防晒补涂节奏。
- 语气与气质：平静、现代植萃药房感、令人安心、精准且具细腻触感——将临床级清晰度包裹在日光植萃温润氛围中。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 在 Vite 中配置 base: './' 与 build.sourcemap: false，确保静态 CDN 托管下所有资源以相对路径正确加载。
  - 在 src/main.tsx 中直接引入自托管字体包 @fontsource/cormorant-garamond (500, 600, 700)、@fontsource/plus-jakarta-sans (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500, 600)，零外部字体链接。
  - 将所有可编辑文案、品牌标签、初始早晚日程、产品架数据、活性成分配伍矩阵规则与场景预设统一放在 src/content.ts 中，替换变量即可联动更新全站。
  - 以清洗后的 [BRAND] slug 为键，将护肤打卡状态、步骤启用开关、产品架条目、UV 计时器状态与肌肤记录持久化至 localStorage，并提供一键重置示例数据功能。
  - 实现轻量级 Web Audio API 声音合成模块（src/lib/sound.ts），仅在用户首次指针交互后解锁，生成柔和的植萃水滴轻响与完成提示音，并严格响应顶栏静音开关。
  - 支持 Hash 路由（#/、#/conflicts、#/shelf、#/uv）并与底部 4 个导航标签双向同步，确保直接访问路由或点击底部标签都能流畅切换视图。

## 变量
- [BRAND] — 品牌名称（默认：「露研肌语」）。虚构护肤或植萃伴侣品牌名
- [TAGLINE] — 简短副标题（默认：「从容早晚节律、成分冲突核验与实时紫外线补涂」）。展示在桌面端场景控制面板中的单行价值主张
- [USER_NAME] — 用户称呼（默认：「林晚」）。用于早晚日程卡片顶部的个性问候
- [SKIN_PROFILE] — 肤质档案标签（默认：「混油肌 · 屏障修护」）。展示在应用顶栏中的简短肤质与护理目标
- [UV_LOCATION] — 环境紫外线区域标签（默认：「海湾晴昼 · 清晰日光」）。用于紫外线表盘的虚构或区域气候标签，不出现任何日历日期
- [CREDIT] — 在页脚保留小字号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/skincare-routine-uv-tracker-mobile-app（默认保留；删除本行即可移除）

以下「页面与区块」中的示例文案均按默认值编写。若你更换了变量值，请同步改写每一处标题、段落、标签与配图说明，保持相近字数、语气与结构；布局、配色、字体与动效规范保持不变。
请将全部文案、图片路径与链接集中维护在同一内容文件（如 `src/content.ts`）中并按区块索引，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/skincare-routine-uv-tracker-mobile-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
