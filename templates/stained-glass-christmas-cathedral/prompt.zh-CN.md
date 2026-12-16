> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 彩色玻璃圣诞大教堂

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
由 [SANCTUM_NAME] 打造一场令人惊叹的**交互式 GLSL 哥特式彩绘玻璃圣诞玫瑰窗与圣所问候**，献给 [RECIPIENT_NAME]，来自 [SENDER_NAME]（'[BLESSING_TITLE]'）。以教堂级的庄严辉煌为风格（`#08070B` 拱顶圣所黑曜石、`#14121C` 雕琢窗花炭黑、`#C81D3A` 彩绘红宝石玻璃、`#1D4ED8` 明亮钴蓝玻璃、`#E6A832` 辉光琥珀金、`#1E8A5B` 宝石祖母绿、`#F5EFE4` 温暖犊皮纸墨色），打造一场 WebGL2/GLSL 与 Web Audio 的杰作体验：(1) **程序化 12 瓣哥特式玫瑰窗，搭配自定义 GLSL 古董玻璃着色器**——清晰的放射状石质窗花、带斜面的深色铅条几何结构、带种子的手工吹制玻璃纹理变化（波纹、微妙的厚度衰减、明亮泛光）、12 片可交互的外层三叶花瓣 + 12 片内层尖拱窗 + 可自定义的**中央圆章**（`Star of Winter`、`Holly Wreath`、`Peace Dove`、`Celestial Harp`），全部由动态的**体积神圣光束着色器通道**从背后照亮，将红宝石色/钴蓝色/金色的彩色光束斜射入雾气弥漫的中殿空气中，并伴有缓慢飘动的发光尘埃微粒；(2) **实时太阳至月亮高度滑块与闪烁的许愿烛台**——从 `Golden Winter Dawn` → `High Sunbeams` → `Amber Vespers` → `Silver Midnight Moon` 平滑拖动，实时观看体积神圣光束的枢转与色温变化；下方雕琢的石台上摆放着 **7 支可交互许愿蜡烛**（每支均可单独点击以点亮/熄灭，伴随温暖的径向墙面辉光和轻柔的火焰摇曳！）；(3) **12 片可点击祝福花瓣与谐波大教堂管风琴/钟琴引擎**——点击任意一片玻璃花瓣，其宝石辉光将燃至峰值亮度，在精致的镀金缎带卡片上显现其永恒祝福（例如 *Light in the Dark*、*Warmth of Home*、*Quiet Wonder*、*Enduring Hope*，以及可自定义的个人留言！），并奏响一段丰富的 **Web Audio 大教堂管风琴 + 谐波钟琴 + 闪烁合唱铺底**和弦（具有 12 个谐波相关的声部配置，让您在玫瑰窗周围点击即可轻松谱写一曲神圣交响乐！，外加一个 `Auto-Play Illuminated Carol` 编排模式）；(4) **4 套玻璃调色板与赠礼题献工作室**——切换调色板（`Jewel Gothic`、`Nordic Ice & Gold`、`Golden Solstice`、`Emerald Abbey`），自定义收礼人、送礼人、`[BLESSING_TITLE]` 和个人祝福留言，生成零后端的**可分享 `#gift=` 圣所 URL**；以及 (5) **2x 发光贺卡 PNG 与 15 秒神圣光束圣所 WebM 影片导出**——导出一张可打印的 2x 哥特式发光贺卡，或录制一段 60fps 扫掠神圣光束的 `.webm` 视频，配以共鸣的管风琴与钟琴和弦！

- 受众：节日送礼者、古典音乐爱好者、艺术爱好者、教堂、合唱团，以及寻求一份深切动人、光辉璀璨的圣诞数字纪念品的创意人士。
- 目标：在第一帧就以令人瞠目结舌的宝石色调彩绘玻璃和流动的体积光束让访客驻足，然后让他们沉浸在发光的瓣片钟声与烛光赠礼之中。
- 基调：虔诚、光辉、大教堂般的庄严：熔融的宝石颜料、扫掠的冬日光束、温暖的烛焰，以及超凡的声学共鸣。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、@types/three（MIT）、lucide-react（ISC）、@fontsource/cinzel-decorative（OFL-1.1）、@fontsource/lora（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → 静态文件输出到 `dist/`。无后端、无服务端代码、无外部 API。
- 配置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。将 three 拆分为独立的 vendor chunk。
  - 在 src/main.tsx 中本地打包纯拉丁字符的 @fontsource/cinzel-decorative（400、700）、@fontsource/lora（400、500、600、400-italic）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/shader/ 下架构 16+ 个模块化 TypeScript 文件（roseGeometry.ts：参数化 12 重哥特式玫瑰窗铅条与玻璃分段坐标映射 + 命中测试；stainedGlassShader.ts：自定义 GLSL 片元着色器，渲染带种子的古董玻璃透射、铅条斜面 AO、中央徽章艺术 SDF（Star/Wreath/Dove/Harp）及逐花瓣激活辉光；godRaysShader.ts：加性体积彩色光束 + 漂浮阳光尘埃粒子；candleSill.ts：7 支可交互闪烁许愿蜡烛，带暖光辉光环；cathedralRenderer.ts：Three.js/WebGL2 + 优雅降级的 Canvas2D 回退控制器）、src/audio/（organChoirAudio.ts：程序化 Web Audio 管风琴加性音栓 + 温暖合唱团铺底 + 管状大教堂钟声 + 12 个谐波花瓣和弦 + Auto-Carol 序列 + MediaStreamDestination）、src/data/（blessings.ts：12 条明亮冬日祝福；palettes.ts：4 套彩绘玻璃配色）、src/store/（sanctumStore.ts，含 #gift= URL 编码/解码）、src/exporters/（exportSanctum.ts：2x 发光卡片 PNG + 60fps 神光 WebM）以及 src/components/（SanctumHeader.tsx、RoseWindowStage.tsx、BlessingRibbon.tsx、LightAndCandleDock.tsx、DedicationDrawer.tsx、ExportModal.tsx）。
  - 立即以 'Amber Vespers' 打开，Jewel Gothic 玫瑰窗以全亮度闪耀，对角金色/红宝石色/钴蓝色神光扫过漂浮尘埃微粒，全部 7 支许愿蜡烛沿下方石质窗台发光，Petal 01 以 '[BLESSING_TITLE]' 为 '[RECIPIENT_NAME]' 柔和高亮。
  - 保证零控制台错误、零日历年、零真实大教堂商标声明，以及零 <a href='./'> 链接。
  - 在 Playwright 中于 1440x900、1920x1080、390x844 移动端和 prefers-reduced-motion 下彻底验证：点击花瓣、拖动太阳/月亮高度、切换许愿蜡烛、切换全部 4 个徽章与 4 套玻璃配色、auto-carol 模式、#gift= 分享，以及 PNG/WebM 导出。

## 变量
- [SANCTUM_NAME] — 圣所工作室名称（默认：“Vitrail Sanctum”）。虚构的彩绘玻璃工坊名称
- [RECIPIENT_NAME] — 礼物收件人（默认：“Grace”）。在彩绘奉献题词中致敬的收件人
- [SENDER_NAME] — 礼物寄件人（默认：“Evelyn & Mark”）。签署圣诞祝福的寄件人
- [BLESSING_TITLE] — 彩绘标题（默认：“Rose of Winter Light”）。主要神圣/节庆祝福标题
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/stained-glass-christmas-cathedral（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/stained-glass-christmas-cathedral?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
