> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 浮世绘冬雪问候

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
由 [PRESS_NAME] 打造、为 [RECIPIENT_NAME] 题赠、来自 [SENDER_NAME]、题为‘[POEM_TITLE]’的**值得装裱展出的互动浮世绘木版画冬雪与圣诞贺卡工作室**。风格呈现博物馆级版画 authenticity（`#F3ECE0` 温暖手工楮纸和纸装裱、`#162742` 普鲁士蓝 bokashi 夜空靛蓝、`#C43A2B` 矿物朱砂红桥与判子印章、`#241F1C` 墨炭黑、`#E8C478` 温暖油灯纸琥珀色、`#E9F1F7` 新雪白垩色），构建一件富有感染力、深度互动的程序化 Canvas2D/WebGL 艺术作品：(1) **多层木版画构图**——程序化生成纤维质和纸与细微水平木纹浮雕纹理，叠加于 8 个精心上墨的图层之上：带新月/光晕的 bokashi 渐变天空、远处雪覆山脊、霜冻雪松间的层叠塔楼剪影、悬挂纸灯笼的优雅拱形朱红木桥、被雪压弯的前景松枝与隐约的深红冬浆果，以及以经典木版画水平色带映照灯笼光的微微荡漾靛蓝河流；(2) **流动风雪与可点击漂浮许愿灯笼**——指针/触摸滑动向 2D 风场注入真实速度矢量，使 400+ 深度分层木版雪花与飘落花瓣偏转；点击河流任意位置即可放出一盏发光的**漂浮纸许愿灯笼**，承载自定义愿望词（如 `Peace`、`Warmth`、`Joy`、`Health`，或用户输入的愿望！），顺流平滑漂动并带涟漪倒影，同时触发一声细腻的五声音阶古筝拨弦；点击桥灯笼或神社铃铛会发出宁静的同心视觉钟声涟漪；(3) **4 种木版画配色版（色版印刷模式）**——在 `Prussian Midnight Snow`、`Dawn Plum Blossom`、`Crimson Solstice Dusk` 和 `Moonlit Silver Mist` 之间即时重新上墨调色，另有一个独特的 **`Woodblock Proof Layers`** 检查开关，展示各印刷图层（*Sumi Keyblock*、*Indigo Bokashi*、*Vermilion Seal*、*Full Print*）如何套准叠合！；(4) **程序化 Web Audio 古筝、尺八与寺钟音景**——地道的五声音阶 Hirajoshi/In-sen 古筝拨弦琶音、柔和气息感的竹笛渐强、轻柔风雪环境声，以及深沉青铜钟共鸣，均带独立推子；以及 (5) **贺词题签、自定义朱红判子印章、`#gift=` 分享链接与 2x 画廊版画 PNG / 风雪 WebM 导出**——个性化收件人、寄件人、标题、3 行英文圣诞/冬至祝福，以及雕刻红色判子徽记（`Crane`、`Pine`、`Snowflake`、`Moon`，或自定义 2 字母花押字），复制 `#gift=` 卷轴链接，导出 **2x 博物馆装裱木版画 PNG**，或录制一段带古筝音频的 **15s 宁静风雪与灯笼 WebM 视频**！

- 受众：艺术爱好者、设计师、用心的送礼者，以及任何寻求宁静、博物馆级替代浮华商业节日贺卡的人。
- 目标：在第一帧就呈现令人屏息的浮世绘视觉诗篇，然后邀请访客搅动冬风、让发光的许愿灯笼漂过河流，并赠出一幅签名的画廊版画。
- 基调：宁静、诗意、博物馆级工艺：矿物颜料、纤维质和纸触感、轻柔风物理，以及沉思般的古筝共鸣。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/cormorant-garamond（OFL-1.1）、@fontsource/dm-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中仅本地打包纯拉丁字符的 @fontsource/cormorant-garamond（500、600、700、600-italic）、@fontsource/dm-sans（400、500、600）和 @fontsource/jetbrains-mono（400、500）——绝不安装 CJK 字体包。
  - 在 src/woodblock/ 下架构 16+ 个模块化 TypeScript 文件（washiTexture.ts 程序化楮纸纤维与水平樱木纹离屏画布，palettes.ts 4 种矿物颜料木版调色板 + 校样层隔离标志，sceneLayers.ts 墨绘山峦、宝塔、积雪拱形朱红桥、悬挂发光灯笼、覆雪松枝与深红浆果，fluidSnow.ts 光标响应风场雪与梅花瓣物理，riverLanterns.ts 可点击漂浮许愿灯笼，带水波纹倒影与轻柔许愿标签，printRenderer.ts 统一 60fps Canvas2D 木版合成器 + 博物馆装裱 2x 画廊版画 PNG 与 60fps WebM 导出器），src/audio/（kotoAudio.ts 程序化五声音阶拨弦古筝 + 气声长笛泛音铺底 + 寺庙铜钟 + 雪风 + MediaStreamDestination），src/store/（printStore.ts 含 #gift= URL 编码/解码），以及 src/components/（GalleryHeader.tsx、WoodblockCanvas.tsx、EditionAndProofBar.tsx、GreetingCartouche.tsx、CustomizerDrawer.tsx、ExportModal.tsx）。
  - 立即打开全出血的 'Prussian Midnight Snow' 木版画，装裱在温暖楮纸上，靛蓝河面上已有 3 盏漂浮灯笼发光，右上角有优雅的竖版象牙色卡图什与雕刻朱红版画印章，轻柔雪花飘过朱红桥。
  - 保证零控制台错误、零日历年份、零真实艺术家/博物馆名称，以及零 <a href='./'> 链接。
  - 在 Playwright 中于 1440x900、1920x1080、390x844 移动端和 prefers-reduced-motion 下彻底验证：点击河流发射许愿灯笼、挥动风、切换全部 4 种版画版本与校样层、自定义卡图什与版画印章、#gift= 分享，以及 PNG/WebM 导出。

## 变量
- [PRESS_NAME] — 木版画工作室名称（默认："KiriHanga"）。虚构的版画工作室名称
- [RECIPIENT_NAME] — 版画收件人（默认："Hana"）。在竖排问候饰框中署名的收件人
- [SENDER_NAME] — 版画寄件人（默认："Kenji & Claire"）。在木版画版权页签名的寄件人
- [POEM_TITLE] — 冬季版画标题（默认："Lanterns Under First Snow"）。展示在竖排和纸饰框上的诗意标题
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/ukiyo-e-winter-snowfall-greeting（默认：是；删除此行即可移除）

页面与区块下的文案是为默认值撰写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/ukiyo-e-winter-snowfall-greeting?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
