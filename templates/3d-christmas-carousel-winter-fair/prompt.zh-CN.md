> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 圣诞旋转木马冬季游乐园

请严格按照下方说明构建此网站。将所有 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
打造一座灯火璀璨、洋溢欢笑的 **Three.js 3D 维多利亚风音乐圣诞旋转木马与冬季游乐园工作室**（“[FAIR_NAME]”），代表 [SENDER_NAME] 向 [RIDER_NAME] 签发一张黄金乘骑纪念票，并印刻寄语“[TICKET_WISH]”。整体配色唤起温暖灯火下的冬日游园怀旧记忆（`#080B16` 冬夜游园暮蓝、`#191322` 丝绒售票亭 HUD、`#B91C2E` 扇贝边华盖绯红、`#F6EBD4` 奶油色帐篷幕布与彩绘骏马、`#F3C45A` 追逐爱迪生灯泡与螺旋黄铜立杆、`#1F5E45` 节日常青松枝花环、`#EBF4FF` 广场新雪），架构 24+ 模块化 TypeScript 文件：(1) **华丽双层维多利亚旋转木马亭与 160+ 追逐爱迪生灯泡**——八角形鎏金花边檐口配暖光节日浮雕饰板、绯红与奶油色扇贝边尖顶帐篷加冕发光金星顶饰、折射温暖串灯的多面镜面中柱、旋木橡木转台甲板，以及由 4 种实时追逐算法驱动的 160+ 实例化爱迪生跑马灯泡（“霓虹追逐”、“星光闪烁”、“金色波浪”、“暖光常亮”）；(2) **12 座精雕动态驯鹿、跃起骏马与丝绒雪橇车厢**——辨识度极高的程序化 3D 木马雕塑（昂扬颈线、飘逸鬃毛、彩绘鎏金鞍座）、佩戴绯红缎带的鹿角圣诞驯鹿，以及 2 座双人绯红雪橇华车，沿垂直黄铜立杆按交错谐波正弦曲线轻盈起伏；(3) **积雪游园广场与 4 组奇幻机位（含“驯鹿骑士第一视角”！）**——四周环绕覆霜松树、温暖点亮的黄金售票亭、发光路灯与 700+ 飘落雪花；在“游乐园全景环绕”、**“驯鹿骑士第一视角”**（稳坐于上下起伏的鎏金驯鹿鞍后，饱览旋转流光的雪夜游乐园！）、“华盖灯饰微距”与“星光俯瞰全景”间丝滑切换；(4) **实时游园操控台与程序化蒸汽风琴音频**——自由调节“旋转速度”（`0–2x`）、“灯光追逐”、“降雪量”与“曲目”（“冬日华尔兹”、“驯鹿波尔卡”、“星光摇篮曲”），采用温润地道的 **Web Audio 蒸汽风琴音管、黄铜铁琴与雪橇铃铛** 实时合成；(5) **齿孔黄金乘骑纪念票（`#gift=`）、2x 纪念票 PNG 与 20 秒游乐园 `.webm` 影像导出**！

- 受众：亲子家庭、复古怀旧爱好者、主题艺术迷及渴望传递纯粹欢愉与暖金光辉的节日送礼者。
- 目标：瞬间点燃童真惊叹——在漫天雪花中凝望 160 盏暖灯沿红金旋转木马追逐流转，随后纵身跃上起伏的鎏金驯鹿畅享奇幻乘骑。
- 调性：欢快复古游园暖意：闪耀爱迪生跑马灯金、漆面绯红丝绒、明快蒸汽风琴圆舞曲与轻舞的暮色飞雪。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }，并将 three 拆分为独立 vendor chunk。
  - 在 src/main.tsx 中本地打包纯拉丁字符集的 @fontsource/fraunces (600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 架构 24+ 模块化 TypeScript 文件，分布于 src/fair/（pavilionBuilder.ts 扇贝边红白顶棚、鎏金浮雕檐口、镜面中央立柱、橡木转台与黄铜护栏；edisonBulbs.ts 160+ 实例化发光跑马灯泡与 4 种动态追逐算法；carouselSteeds.ts 装于黄铜立杆上并伴随交错谐波起伏的程序化 3D 跃起骏马、鹿角驯鹿与丝绒雪橇车厢；winterPlaza.ts 积雪游园地面、覆霜云杉、售票亭、暖光路灯与 700+ 雪花；carouselEngine.ts Three.js 主控制器，含 pixelRatio <= 1.5、OrbitControls、含实时移动驯鹿骑士第一视角在内的 4 组机位及 20 秒自动导演运镜）、src/audio/（calliopeAudio.ts 带柔和颤音的 Web Audio 蒸汽风琴音管、铁琴与雪橇铃，演奏 3 首原创节日旋律 + MediaStreamDestination）、src/store/（fairStore.ts 含 #gift= 编解码）、src/exporters/（exportFairFilm.ts 20 秒游乐园 WebM + 2x 齿孔黄金乘骑纪念票 PNG）以及 src/components/（FairHeader.tsx、CarouselViewport.tsx、OperatorDock.tsx、RideTicketModal.tsx、ExportModal.tsx）。
  - 打开即默认以“游乐园全景环绕”视角呈现欢快旋转的木马，160 盏爱迪生灯泡在雪夜广场上追逐暖金光芒，并醒目呈现“跃上驯鹿 · 骑士视角”按钮。
  - 当 WebGL2 不可用时提供精美插画风 Canvas2D 降级方案，确保零控制台报错、零日历年份、零 <a href='./'> 链接。
  - 在 Playwright 中针对 1440x900、1920x1080、390x844 移动端及 prefers-reduced-motion 全面验证全部 4 组机位（含驯鹿骑士第一视角）、全部 4 种灯光追逐模式、旋转速度、黄金乘骑纪念票自定义与 `#gift=` 链接以及导出弹窗。

## 变量
- [FAIR_NAME] — 冬季游乐园名称（默认：“冬日奇幻游园会”）。虚构的复古节日游乐园
- [RIDER_NAME] — 黄金车票乘骑贵宾（默认：“苏菲”）。印制于黄金乘骑纪念票上的宾客姓名
- [SENDER_NAME] — 赠票人署名（默认：“爸爸和妈妈”）。签署于旋转木马纪念票上的落款
- [TICKET_WISH] — 黄金车票寄语（默认：“愿每个季节都在奇遇、欢笑与暖灯中旋转不息。”）。印制于齿孔黄金乘骑纪念票上的祝福
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/3d-christmas-carousel-winter-fair 的小型 “Template by VibeFather” 链接（默认：yes；删除此行可移除）

下方「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请相应重写所有标题、段落、标签与配图，保持相同篇幅、语气与结构。布局、配色、字体与动效保持如下规范。
请将所有文案、图片路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，便于后续替换内容而无需修改组件。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-christmas-carousel-winter-fair?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
