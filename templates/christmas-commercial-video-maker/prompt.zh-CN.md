> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 圣诞商业视频制作器

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 '[BRAND_NAME]' 打造一个旗舰级、商业级的 **6-Scene 60fps Christmas Promo Video & Kinetic Holiday Commercial Studio**，包含动感钩子 '[HERO_HOOK]'、优惠券代码 '[OFFER_CODE]' 和结尾祝福 '[CLOSING_WISH]'。风格仿照简洁的 Apple Pro-App / DaVinci 节日动态工作站（`#080A10` 广播炭黑桌面、`#121622` NLE 检查器与时间线轨道、`#E11D48` Velvet Crimson 节日冲击色、`#F5C451` 24K 动感箔金、`#10B981` Emerald Gold 点缀、`#93C5FD` Nordic Ice 光泽、`#F8FAFC` 清晰广播显示白），架构 24+ 个模块化 TypeScript 文件：(1) **确定性 60fps 多场景 Canvas2D 广播动态引擎** — 全部 6 个编排场景的每一个像素都在实时 `<canvas>` 内以 `t ∈ [0, 20.0s]` 逐帧精确渲染（支持在 `16:9 Cinema 1920x1080` 与 `9:16 Social Vertical 1080x1920` 之间即时切换！）：场景 1（`0.0–3.2s`）金色粒子漩涡与品牌徽章揭示（`[BRAND_NAME]`），场景 2（`3.2–6.8s`）Apple 风格快切动感文字重击（`[HERO_HOOK]` 随音乐节拍 snapping，带有微妙的色差泛光与景深雪花！），场景 3（`6.8–10.8s`）3 张悬浮玻璃拟态节日优惠/功能卡片以 2.5D 透视翻转，带镜面光泽，场景 4（`10.8–14.2s`）发光丝带扫过与节日数据/感恩标注，场景 5（`14.2–17.2s`）剥落金箔优惠券揭示（`[OFFER_CODE]`），场景 6（`17.2–20.0s`）签名品牌锁定与温暖散景终章（`[CLOSING_WISH]`）；(2) **交互式专业 NLE 时间线拖拽器** — 简洁的底部多轨时间线，显示全部 6 个颜色编码的场景块、音乐节拍刻度、实时可拖拽播放头（`00:00.00 / 00:20.00`）、播放/暂停、循环、逐帧步进，以及一键场景跳转按钮；(3) **实时脚本、优惠与奢华调色板工作室** — 左侧检查器可编辑 `[BRAND_NAME]`、`[HERO_HOOK]`、全部 3 张功能/礼物卡片、`[OFFER_CODE]`、`[CLOSING_WISH]`、`4 Luxury Commercial Palettes`（`Velvet Crimson`、`Champagne Obsidian`、`Nordic Ice`、`Emerald Gold`）、`Snow & Sparkle Density` 和 `Aspect Ratio (16:9 / 9:16)`，画布更新零延迟；(4) **节拍同步的程序化节日电子管弦配乐** — 清脆的 Web Audio 节奏雪橇铃脉冲、闪耀的钢片琴琶音、温暖的模拟铜管铺底、深沉有力的节拍 drop，以及电影感 whoosh/chime 场景过渡，与 20s 时间线播放头紧密同步！；以及 (5) **一键同步音频 60fps `.webm` 商业视频渲染器、2x 高 DPI 缩略图 PNG 与 `#gift=` 项目链接**！

- 受众：需要即时获得机构级圣诞商业视频的创始人、SaaS 营销人员、电商店主、代理机构和内容创作者。
- 目标：用如黄油般顺滑的 Apple 主题演讲式动感效果在画布上实时运行来震撼访客——编辑你自己的品牌名称，并在几秒内渲染出真实的 20s 60fps 节日宣传视频。
- 基调：高能量奢华广播工艺：锐利无比的动感排版、温暖的金色粒子扫过、令人满足的节拍同步剪辑，以及干净的专业应用控制。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/fraunces（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → 静态文件输出到 `dist/`。无后端、无服务端代码、无外部 API。
- 配置：
  - 在 vite.config.ts 中配置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包纯拉丁字符的 @fontsource/fraunces（600、700）、@fontsource/plus-jakarta-sans（500、600、700、800）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/engine/ 下构建 24+ 个模块化 TypeScript 文件（easingAndMath.ts 包含 cubic-bezier、spring、smoothstep 与 beat-pulse 辅助函数，palettes.ts 包含 4 套奢华商业主题，particleLayer.ts 实现确定性雪花、金色散景与爆发拖尾，由时间 t 作为种子，因此向前/向后拖动时间轴可 100% 平滑！，scenes1to3.ts 包含 Scene 1 Brand Spark Opener、Scene 2 Fast-Cut Kinetic Word-Stomp 与 Scene 3 Orbiting 2.5D Offer Cards，scenes4to6.ts 包含 Scene 4 Ribbon Callout、Scene 5 Gold-Foil Code Peel 与 Scene 6 Brand Finale，compositor.ts 为统一的 16:9 / 9:16 高 DPI Canvas2D 渲染器，带电影级交叉淡入淡出与细腻胶片颗粒），src/audio/（commercialScoreAudio.ts 为时间轴同步的程序化 Web Audio 节日电子管弦配乐 + 转场呼啸声/铃声 + MediaStreamDestination），src/store/（videoStore.ts 带 #gift= 项目分享编解码），src/exporters/（renderCommercial.ts 为实时 60fps MediaRecorder 同步音频 WebM 导出器 + 2x 封面缩略图 PNG），以及 src/components/（NleHeader.tsx、StagePreviewCanvas.tsx、ScriptInspectorRail.tsx、MultiTrackTimeline.tsx、RenderExportModal.tsx）。
  - 打开后立即自动流畅播放（或在 6 个动态场景间优雅循环），默认处于 'Velvet Crimson' 16:9 影院模式，展示丰富发光的动态排版、漂浮散景，以及一条清晰的 NLE 时间轴播放头在 6 个场景块上滑动。
  - 优雅地遵循 prefers-reduced-motion（在场景中段的精彩帧上暂停自动播放），零控制台错误、零日历年份、零 `<a href='./'>` 链接。
  - 在 Playwright 中于 1440x900、1920x1080、390x844 移动端以及 prefers-reduced-motion 下彻底验证：通过时间轴跳转全部 6 个场景，切换 16:9 与 9:16 竖屏宽高比，切换全部 4 套商业配色，编辑品牌名称与代码并验证画布实时更新，并测试 Render Modal。

## 变量
- [BRAND_NAME] — 特色品牌名称（默认："Lumina"）。在所有 6 个商业场景中重点展示的品牌
- [HERO_HOOK] — 动态主标题钩子（默认："GIFT PURE WINTER WONDER"）。高冲击力的 3-5 词动态词跺式主标题
- [OFFER_CODE] — 节日优惠券代码（默认："HOLIDAY30"）。在 Scene 5 的剥开金箔卡片中揭晓
- [CLOSING_WISH] — 终场问候语（默认："Warmest Holiday Wishes from the Lumina Studio"）。显示在 Scene 6 的品牌终场锁定画面中
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/christmas-commercial-video-maker（默认：是；删除此行即可移除）

Pages & Sections 下的文案是按默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/christmas-commercial-video-maker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
