> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 亭阁雪景延时工作室

严格按照以下说明构建本网站。请将 [VARIABLES] 替换为你自己的内容；其余设计、结构与交互保持原样。

## 简介
为 [BRAND] 打造一座令人屏息、电影级水准的纯代码 Three.js 3D 宏伟古典宫殿日落至雪夜航拍延时工作室，聚焦呈现「[LANDMARK_TITLE]」（「[SEQUENCE_SPEC]」，「[ELEVATION_TAG]」）。整体视觉秉持静谧的博物馆影像美学（`#0D1017` 深邃暮光板岩界面、御用鎏金 `#D9A441`、宫廷朱漆红 `#B83227`、霜雪珍珠白 `#E6EEF8`），以纯代码精雕一座对称矗立于三层汉白玉须弥座台基之上的古典东亚重檐大殿，配以丹陛御道石阶、汉白玉望柱栏板、青铜香炉、侧翼配殿与庭院苍松：（1）**考究的多部件程序化古典建筑**——三层阶梯式汉白玉台基配雕栏望柱与中央丹陛石阶、朱红廊柱列阵、层叠繁复的斗拱（`dougong` 式飞檐托架）、透出暖光的木质隔扇菱花窗门，以及气势恢宏的弯曲**重檐金黄琉璃瓦屋顶**，兼具昂扬起翘的翼角脊兽与程序化筒瓦沟槽 CanvasTexture，更可在每一片坡面屋檐与汉白玉栏杆边缘动态叠加洁白**积雪覆盖**！（2）**20 秒连续「日落 → 蓝调暮色 → 灯火雪夜」延时引擎**——无缝插值程序化渐变天空穹顶着色器、太阳/月亮定向方位与色温、大气指数暮雾、渐进式**屋顶与广场积雪深度（`0% → 100%`）**、**2,500+ 枚随风飘舞的 3D 雪花粒子**，以及随夕阳西沉自动点亮的**殿内暖琥珀灯火与檐下宫灯**（在初雪表面映照出温润流金反光！）；（3）**编排精致的四幕航拍无人机运镜轨迹**（`0–5 秒：落日熔金低空丹陛仪仗推进`、`5–10 秒：蓝调时刻抬升大角度环绕`、`10–15 秒：落雪燃灯高空全景航拍弧线`、`15–20 秒：子夜雪宫庄严宏伟拉远定格`），支持一键切换自由航拍轨道、5 个快捷机位预设（`航拍主视觉`、`丹陛仰望`、`斗拱飞檐特写`、`雪夜中庭`、`正顶对称`），以及可交互的**时刻（`16:30 → 23:45`）、降雪强度、积雪百分比与宫灯色温**滑杆；（4）**程序化 Web Audio 氛围配乐**——在轻柔滤波冬风声中实时生成空灵五声音阶古筝/编钟拨弦音色（严格遵循浏览器自动播放策略、支持一键静音，并同步录入导出的 WebM 视频！）；（5）**真正的离线成片导出**——通过 `MediaRecorder` 录制真实的 **20 秒 60fps `.webm` 航拍延时成片**、导出 2x 高 DPI 壁纸 `.png`（可选无边框纯净版或电影遮幅配典雅标题卡版），并支持导演预设 JSON 保存与加载。

- 目标受众：建筑可视化艺术家、文化遗产博物馆、影视导演、动态图形设计师与 3D 创意技术专家。
- 核心目标：证明浏览器纯代码 3D 同样能够呈现令人起鸡皮疙瘩的大气电影质感——将夕照汉白玉、朱漆廊柱、翘角琉璃檐、暖融宫灯与漫天飞雪凝练成一段难忘的交互式延时影像。
- 整体基调：史诗级建筑诗意：宁静庄严的暮色敬畏感、靛蓝雪夜与暖琥珀灯火的强烈对比，以及分毫不差的宏大轴线对称。

## 技术栈
- 前端框架：Vite 5 + React 18 + TypeScript
- 样式方案：Tailwind CSS 3.4
- 依赖库：three (MIT)、lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建产物：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包纯拉丁字符集 @fontsource/cormorant-garamond（500、600、700）、@fontsource/plus-jakarta-sans（400、500、600）与 @fontsource/jetbrains-mono（400、500）。
  - 架构 14 个以上模块化 TypeScript 源码文件，分布于 src/engine/（timelapseTypes.ts；palaceTextures.ts 程序化 CanvasTexture 金黄琉璃瓦动态融雪材质、汉白玉石纹、朱红大漆木纹、暖光透映格栅窗棂与庭院条石地面；palaceGeometry.ts 构建对称三层汉白玉台基、御道石阶与栏板、朱柱大殿、层叠斗拱飞檐、起翘重檐庑殿顶与脊兽装饰、青铜鼎炉、石灯笼及覆雪古松；skyAtmosphere.ts 自定义 Three.js ShaderMaterial 程序化天空穹顶，平滑演绎落日熔金 -> 玫瑰暮霭 -> 深靛雪夜并点缀微星与地平线余晖；snowSystem.ts 2,500 粒子 3D 飘雪与风场湍流；timelapseDirector.ts 20 秒四幕无人机样条运镜与时间/积雪/灯火曲线；ambientScore.ts Web Audio 五声音阶磬音/古筝与柔和冬风音景；webmRecorder.ts 真实 MediaRecorder 60fps 录屏捕获）、src/presets/（acts.ts 4 套大气预设：落日熔金、蓝调初雪、雪夜宫灯、完整 20 秒延时）、src/store/（cinemaStore.ts）、src/components/（TopBar.tsx、AerialViewport3D.tsx、AtmosphereControls.tsx、TimelapseTimeline.tsx、ExportModal.tsx）以及 src/exporters/（exportTimelapse.ts）。
  - 首屏默认预定位在最具戏剧张力的暮雪交汇高光帧（`t = 12.8s`，`20:15 · 暮雪燃灯`——深邃靛蓝暮空伴随地平线残余的绯金晚霞，初雪勾勒出飞翘金瓦檐角与汉白玉台阶，空中雪花轻盈飞舞，大殿窗棂与檐下宫灯正散发璀璨暖琥珀光华！），令第一帧即刻惊艳全场！
  - 在 Playwright 下针对 1440x900、1920x1080、390x844 移动端及 prefers-reduced-motion 全面验证全部 4 套大气预设、时刻拖动、积雪深度滑杆、机位预设、20 秒延时播放与导出弹窗，确保零 WebGL 与控制台错误。

## 变量
- [BRAND] — 影像工作室名称（默认值：「纪年三维影室」）。虚构的建筑可视化影像品牌
- [LANDMARK_TITLE] — 古典地标建筑标题（默认值：「太和重檐雪夜研究」）。核心展示的古典宫殿亭阁名称
- [SEQUENCE_SPEC] — 延时规格徽标（默认值：「20 秒航拍延时 · 60fps」）。时长与帧率参数标识
- [ELEVATION_TAG] — 建筑形制副标题（默认值：「三层汉白玉须弥座 · 重檐庑殿顶」）。建筑结构概述标语
- [CREDIT] — 在页脚保留一行小号「Template by VibeFather」链接并指向 https://vibefather.ai/t/3d-pavilion-snow-timelapse-studio（默认：是；删除本行即可移除）

下方「页面与区块」中的文案均基于默认值撰写。若你替换了变量值，请按相同的长度、语气与结构重写每一处标题、段落、标签与配图说明；布局、色彩、字体与动效保持不变。
请将所有文案、图片路径与链接集中存放在单一内容文件中（例如 `src/content.ts`），并按区块建立键值索引，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-pavilion-snow-timelapse-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
