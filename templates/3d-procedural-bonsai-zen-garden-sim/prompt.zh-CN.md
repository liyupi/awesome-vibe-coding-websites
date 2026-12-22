> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 程序化盆景禅意庭院模拟器

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容全部保留。

## 简介
为 [STUDIO_NAME] 打造一款极致静谧且具备深度交互体验的 3D 程序化盆景禅意庭院模拟器，初始呈现“[GARDEN_TITLE]”（“[BOTANY_SPEC]”、“[CYCLE_LABEL]”）。场景设定于一处手工雪松木缘侧（Engawa）廊台，俯瞰精心耙制的白花岗岩枯山水（Karesansui）庭院，配以透出暖光的障子纸门、覆苔风化石块、汀步石与竹制添水惊鹿（Shishi-Odoshi）水钵：（1）**真正的 L-System 程序化 3D 盆景引擎** — 构建自然渐细的多阶 Catmull-Rom 样条树干、盘绕于绒绿苔藓土丘之上的外露根盘（Nebari）、程序化树皮凹凸/粗糙度贴图，以及数以千计的 `InstancedMesh` 枝叶簇（松针扇面、掌状红枫叶、五瓣樱花），涵盖 **4 大树种**（`秋焰红枫`、`古韵黑松`、`春樱花树`、`悬崖风吹桧`），可栽植于 5 款可定制粗陶盆器（`靛蓝织部釉`、`素烧赤陶`、`冰裂青瓷`、`炭黑页岩`、`象牙志野釉`），并支持树龄时间轴拖动（`5 年 → 120 年`，丝滑展现枝干舒展与树干增粗的生长历程！）；（2）**实时交互 3D 修剪、铝线塑形与枯山水耙沙工具** — 自由切换 `环绕赏景`、`修枝剪`（悬停即可用暖光高亮单根 3D 树枝；点击利落剪除枝条，伴随零落飘舞的叶片并实时更新树冠平衡度统计，支持 50 步撤销/重做！）、`铝线蟠扎`（雕塑树干走势、倾角与风吹不对称形态）以及 **`禅意耙沙`**（使用 3 齿 / 5 齿 / 波浪齿木耙直接在 3D 庭院砂砾上拖拽，实时绘制动态 GPU 高度图与法线沟槽场，真实承接午后斜阳在石块周遭投下的锐利阴影！另内置预设纹样：`同心涟漪`、`平行静波`、`流水曲纹`）；（3）**连续四季与天气编排** — 丝滑切换 `春樱飘雪`（粉色落瓣轻舞）、`盛夏微雨`（湿润光泽苔藓、晶莹雨滴与薄雾）、`深秋赤暮`（炽烈朱红与金黄叶冠、随风飘落的枫叶）以及 `静冬初雪`（积雪压枝、覆雪陶盆边沿、纷纷扬扬的雪花与温暖发光的障子纸灯室！）；（4）**物理动画竹制惊鹿水钵与锦鲤映月水池** — 物理倾覆式竹筒持续蓄水，重心前倾倾泻出闪烁水珠，随后回弹轻叩溪石并同步触发 Web Audio 清脆空灵的竹木叩击声！；（5）**冥想级程序化 Web Audio 声景** — 潺潺溪流、定时惊鹿竹叩、空灵五声音阶古筝/竖琴泛音拨弦、轻柔风铃以及清脆的剪枝声与砂砾耙动拟音（支持静音与分轨音量调节）；以及（6）**20 秒四季生长延时导演模式与纯离线真实导出** — 播放或录制全自动 20 秒电影环绕镜头，见证盆景跨越四季的成熟之美并导出真实 `.webm` 视频（含禅意环境配乐！）、2x 艺术庭院 `.png` 及可分享的植物基因组 `.json` 文件。

- 受众：创意程序员、正念与疗愈内容创作者、数字艺术家、氛围视频频道以及交互式网页爱好者。
- 目标：打造令人屏息、宛如美术馆般宁静的 3D 活态盆景与禅意庭院沙盒，让用户在修剪枝叶、耙制砂纹、流转四季与导出静谧 WebM 短片的过程中忘却时间。
- 调性：侘寂建筑级静谧美学：温润雪松木质、触感瓷釉与斑驳的庭院金色树影。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 配置要求：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }。重要提示：仅使用纯拉丁子集的 @fontsource/cormorant-garamond (500, 600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)，以确保 dist/ 保持轻巧（<3 MB）——切勿安装任何 CJK @fontsource 字体包！
  - 在以下目录中架构 28–36+ 个清晰拆分的 TypeScript 模块：src/botany/（lsystem.ts 确定性随机种子 3D 树图生成器，含枝干层级、修剪掩码、树龄插值与风吹曲率；species.ts 4 种真实树种叶片/树皮/季节配色方案；treeBuilder.ts 渐细样条树皮 TubeGeometry + 带分支 ID 射线拾取的 InstancedMesh 枝叶簇；potBuilder.ts 5 款带程序化开片/赤陶材质的 LatheGeometry/挤出釉面陶盆）、src/courtyard/（sandRakeField.ts 交互式 512x512 动态高度场转实时 normalMap CanvasTexture 及枯山水预设印章；bouldersAndVeranda.ts 苔石、雪松缘侧平台、发光障子纸门与汀步石；shishiOdoshi.ts 物理倾覆竹制惊鹿水钵与锦鲤水池；seasonParticles.ts GPU 花瓣/雨滴/秋叶/雪花粒子）、src/scene/（gardenEngine.ts Three.js 日光至暮色照明、阴影贴图、20 秒四季导演相机样条、工具射线拾取器与 preserveDrawingBuffer）、src/audio/（zenAudio.ts 程序化流水声、竹叩声、古筝拨弦、剪枝与耙沙拟音及 MediaStreamDestination）、src/exporters/（webmTimelapse.ts + genomeJson.ts）以及 src/components/（TopBar.tsx、GardenViewport.tsx、ToolRail.tsx、BotanyInspector.tsx、SeasonTimeline.tsx、ExportModal.tsx）。
  - 首次打开即预构于明媚的金色深秋午后取景：一株 85 年树龄的雕塑感秋焰红枫盆景静植于靛蓝织部釉陶盆中，坐落于雪松缘侧廊台之上，俯瞰利落耙制的同心白砂涟漪、覆苔庭石、飘落红枫与柔和的障子阳光！
  - 使用 Playwright 在 1440x900、1920x1080 与 390x844 移动端进行全面验证，逐一测试全部 4 大树种、4 大季节、树龄生长滑块、修枝工具点击与撤销、禅意耙沙拖拽与预设纹样、20 秒延时播放以及导出弹窗，确保零控制台或 WebGL 报错。

## 变量
- [STUDIO_NAME] — 工作室品牌名（默认值：「枯庭雅舍」）。虚构的禅意庭院工作室名称
- [GARDEN_TITLE] — 默认盆景品鉴名（默认值：「赤枫 · 缘侧枯山水庭」）。初始加载的盆景标本标题
- [BOTANY_SPEC] — 交互工具徽章（默认值：「L-System 生长 · 交互式耙沙」）。核心模拟能力标签
- [CYCLE_LABEL] — 季节轮回徽章（默认值：「四季流转 · 20 秒延时」）。延时时长徽章
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/3d-procedural-bonsai-zen-garden-sim 的小号「Template by VibeFather」署名链接（默认：是；删除此行即可移除）

「页面与区块」中的文案均按上述默认值编写。如果你替换了变量值，请同步改写每一处标题、段落、标签与画面文案，并保持相近的字数、语气与结构；布局、配色、字体与动效规范保持不变。
请将全部文案、图片路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块分键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-procedural-bonsai-zen-garden-sim?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
