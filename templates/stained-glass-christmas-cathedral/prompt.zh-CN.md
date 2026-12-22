> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 彩绘玻璃圣诞大教堂

严格按照以下说明构建本网站。请将 [VARIABLES] 替换为你自己的内容；其余设计、结构与交互保持原样。

## 简介
由 [SANCTUM_NAME] 打造的令人叹为观止的 **交互式 GLSL 哥特彩绘玻璃圣诞玫瑰花窗与圣殿祝福礼遇**，专为 [RECIPIENT_NAME] 题献、寄赠人署名为 [SENDER_NAME]（「[BLESSING_TITLE]」）。整体以大教堂般庄严瑰丽的视觉定调（`#08070B` 穹顶圣殿曜石岩、`#14121C` 雕花石棂炭灰、`#C81D3A` 彩绘红宝石玻璃、`#1D4ED8` 澄澈钴蓝玻璃、`#E6A832` 鎏金琥珀光、`#1E8A5B` 宝石祖母绿、`#F5EFE4` 温润羊皮纸墨白），匠心构筑一场 WebGL2/GLSL 与 Web Audio 的视听盛宴：（1）**程序化 12 瓣哥特玫瑰花窗与自定义 GLSL 古法彩玻着色器**——锐利的放射状石雕花棂、倒角铅条嵌框、带随机种子的手工吹制玻璃肌理变化（微涟漪、边缘厚薄光衰减、璀璨辉光）、12 枚可交互外层三叶草花瓣 + 12 枚内层尖拱窗，以及可自由切换的**中央徽章**（`冬日启明星`、`冬青花环`、`和平白鸽`、`天界竖琴`），全部由背后的动态**体积丁达尔神光（God-Ray）着色器通道**穿透照亮，向薄雾弥漫的圣殿中殿斜射出红宝石、钴蓝与鎏金交织的彩色光柱，光束中悬浮着缓缓飘动的微尘光点；（2）**实时日光至月色仰角滑杆与摇曳祈愿烛台**——从`冬日金色黎明` → `正午灿烂圣光` → `琥珀晚祷暮色` → `银白子夜月光`平滑滑动，实时观赏彩色丁达尔光束流转偏转与色温演变；下方雕刻石窗台上静立着 **7 支可交互祈愿蜡烛**（每支皆可单独点击点亮或熄灭，呈现温暖径向石壁光晕与轻柔摇曳烛火！）；（3）**12 枚可点击祝福花瓣与圣殿管风琴/钟声和声引擎**——点击 12 枚彩玻花瓣中的任意一枚，即可将其宝石透光度推升至璀璨峰值，在精致的鎏金丝带卡片上展现永恒冬日祝福（例如*暗夜之光*、*归家暖意*、*静谧奇境*、*长明希冀*，并支持自定义私语！），同时奏响丰润浑厚的 **Web Audio 教堂管风琴 + 泛音编钟 + 圣咏合唱垫音**和弦（12 组和声彼此协和，沿花窗随意点击即可即兴谱写一段神圣交响！另内置「自动演奏光影颂歌」编排巡演模式）；（4）**4 套彩玻宝石色板与祝福献词工坊**——自由切换色板（`哥特宝石红蓝`、`北欧冰晶鎏金`、`冬至流金`、`翡翠修道院`），个性化定制收件人、寄赠人、`[BLESSING_TITLE]` 及私人祝福寄语，零后端一键生成**可分享的 `#gift=` 圣殿专属链接**；（5）**2x 彩绘鎏金贺卡 PNG 与 15 秒神光圣殿 WebM 视频导出**——一键导出可珍藏打印的 2x 哥特彩绘祝福卡，或录制 60fps 流动神光 `.webm` 影像（同步录入宏伟管风琴与钟声和弦！）。

- 目标受众：节日送礼人、古典音乐爱好者、艺术鉴赏家、教堂与合唱团成员，以及寻求深情动人、流光溢彩圣诞数字珍藏的创意人士。
- 核心目标：在第一帧即以令人屏息的宝石级彩绘玻璃与流动体积光束令观者驻足赞叹，继而引导其沉浸于花瓣圣音和弦与烛光寄语的仪式体验之中。
- 整体基调：庄重虔诚、流光溢彩、宏伟圣殿气象：熔融宝石彩釉、划破冬日的斜射光柱、温润摇曳烛火与直抵心灵的声学共鸣。

## 技术栈
- 前端框架：Vite 5 + React 18 + TypeScript
- 样式方案：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/cinzel-decorative (OFL-1.1)、@fontsource/lora (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建产物：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }，并将 three 单独拆分为独立 vendor chunk。
  - 在 src/main.tsx 中本地打包纯拉丁字符集 @fontsource/cinzel-decorative（400、700）、@fontsource/lora（400、500、600、400-italic）与 @fontsource/jetbrains-mono（400、500）。
  - 架构 16 个以上模块化 TypeScript 源码文件，分布于 src/shader/（roseGeometry.ts 参数化 12 瓣哥特玫瑰花窗铅条与彩玻区块坐标映射及精准命中检测；stainedGlassShader.ts 自定义 GLSL 片元着色器，渲染随机种子古法玻璃透射、铅条倒角环境光遮蔽、星徽/花环/白鸽/竖琴中央徽章 SDF 图形及单瓣激活辉光；godRaysShader.ts 叠加式体积彩色丁达尔光束与飘动微尘粒子；candleSill.ts 7 支带暖光晕的可交互摇曳祈愿蜡烛；cathedralRenderer.ts Three.js/WebGL2 及优雅 Canvas2D 降级渲染控制器）、src/audio/（organChoirAudio.ts 程序化 Web Audio 管风琴加法音栓、温润圣咏合唱垫音、教堂管钟、12 瓣协和花瓣和弦、自动颂歌序列及 MediaStreamDestination 捕获）、src/data/（blessings.ts 12 句璀璨冬日祝福、palettes.ts 4 套彩绘玻璃色板）、src/store/（sanctumStore.ts 负责 `#gift=` URL 编解码）、src/exporters/（exportSanctum.ts 2x 彩绘贺卡 PNG 与 60fps 神光 WebM 导出）以及 src/components/（SanctumHeader.tsx、RoseWindowStage.tsx、BlessingRibbon.tsx、LightAndCandleDock.tsx、DedicationDrawer.tsx、ExportModal.tsx）。
  - 首屏默认即刻呈现「琥珀晚祷暮色」下的「哥特宝石红蓝」全盛亮度玫瑰花窗：斜射的金红钴蓝体积神光穿透漂浮尘粒，下方石台 7 支祈愿蜡烛尽数摇曳点亮，第 01 枚花瓣柔和泛光，并雅致呈现献给「[RECIPIENT_NAME]」的「[BLESSING_TITLE]」。
  - 严格确保零控制台报错、零公历年份、零真实教堂商标声称、零 `<a href='./'>` 链接。
  - 在 Playwright 下针对 1440x900、1920x1080、390x844 移动端及 prefers-reduced-motion 全面验证：点击花瓣、拖动日月光影仰角、点亮/熄灭祈愿蜡烛、切换全部 4 套徽章与 4 套彩玻色板、自动颂歌模式、`#gift=` 链接分享及 PNG/WebM 导出。

## 变量
- [SANCTUM_NAME] — 彩玻圣殿工坊名称（默认值：「琉璃圣殿工坊」）。虚构的彩绘玻璃艺术工坊名称
- [RECIPIENT_NAME] — 礼遇收件人（默认值：「沈恩宁」）。镌刻于鎏金献词中的珍视收礼人
- [SENDER_NAME] — 礼遇寄赠人（默认值：「婉清与子墨」）。圣诞祝福末尾的署名寄赠者
- [BLESSING_TITLE] — 彩绘祝福主标题（默认值：「冬光玫瑰颂」）。核心神圣/节日祝福标题
- [CREDIT] — 在页脚保留一行小号「Template by VibeFather」链接并指向 https://vibefather.ai/t/stained-glass-christmas-cathedral（默认：是；删除本行即可移除）

下方「页面与区块」中的文案均基于默认值撰写。若你替换了变量值，请按相同的长度、语气与结构重写每一处标题、段落、标签与配图说明；布局、色彩、字体与动效保持不变。
请将所有文案、图片路径与链接集中存放在单一内容文件中（例如 `src/content.ts`），并按区块建立键值索引，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/stained-glass-christmas-cathedral?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
