> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 探险超级游艇船舶 CAD

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
为 [YARD_NAME] 打造一款惊艳夺目的船厂旗舰级 3D 探险超级游艇船舶 CAD，展示「[VESSEL_NAME]」（「[NAVAL_SPEC]」、「[OCEAN_TAG]」）。将这艘 48 米探险艇置于通透的自定义着色深海海面之上（`#0B121E` 深海藏青控制台框架、温润拉丝柚木香槟金 `#D4B483` 点缀、利落的瑞士航海遥测界面），核心包含七大体系：（1）**精细程序化 48m 探险超级游艇几何体**——高工艺多截面放样钢制排水船体，配外飘破冰级船艏、球鼻艏、舷窗玻璃、嵌入式锚穴、阶梯式柚木铺板艉部海滩俱乐部（含**可动液压折叠海上阳台**）、落地染色沙龙幕墙、带前倾驾驶室窗的悬挑探险舰桥甲板、带旋转 X 波段雷达扫描器的雷达/卫通桅杆、水下艉部氛围 LED 灯，以及可切换艉部功能模块（`探险直升机停机坪 + 载具`、`艉部无边玻璃泳池`或`双探险接驳艇舱`）；（2）**平滑多甲板右舷剖切与精装内舱**——可切换`完整船体`、`右舷剖切`或`甲板爆炸分层`模式，一览全部 3 层带暖光照明的内舱结构：下层甲板（双柴电混合动力机舱 + 4 间客舱套房）、主甲板（全景餐叙沙龙、休闲沙发区、厨房与艉部海滩俱乐部）及上层甲板（探险舰桥驾驶台 + 船东全景套房，含温润橡木细木作与暖色暗槽灯带）；（3）**实时自定义 GLSL Gerstner 海浪着色器与物理浮力耦合**——真实多向 Gerstner 波浪顶点着色 + 菲涅尔镜面反射片元着色，配动态艉流白沫带与船艏飞沫粒子，驱动 48m 船体在 **4 级海况**（`蒲福 1 级平静海湾`、`蒲福 3 级近海巡航`、`蒲福 5 级信风涌浪`、`蒲福 7 级北大西洋狂风`）与`巡航航速（0–16 节）`油门滑块下呈现真实水动力纵摇、横摇与垂荡！外加 4 种大气天空氛围（`地中海黄金时刻`、`北极峡湾薄雾`、`正午蔚蓝`、`星夜甲板照明`）；（4）**5 款船厂典藏涂装预设**（`北极冰蓝探险版`、`黑曜隐秘远征版`、`蔚蓝海岸珍珠柚木版`、`冰川银混动版`、`午夜钴蓝经典版`）+ 实时船体涂装、水线彩条、柚木饰面及液压海上露台展开开关；（5）**真实静水力与船舶工程仪表盘**——实时计算排水量（吨）、船体理论航速与傅汝德数（Froude Number）、每小时油耗（L/hr）、跨洋续航曲线（8–16 节海里 SVG 曲线图）、稳心高（`GM m`）、混动电池静音锚泊时长与预估建造分项报价；（6）**海洋声景系统（Web Audio）**——逼真的船艏破浪声、柔和海风、随航速变化的低频混动涡轮嗡鸣及清脆的黄铜舵铃（附静音开关）；（7）**真正离线多格式导出**——20 秒航拍试航宣传片 `.webm`（4 镜头无人机环绕 + 剖切掠过 + 海洋声景）、2x 奢华船厂画册 `.png`、3D `.obj` 船体网格及船舶规格书 JSON 导出。

- 受众：船舶架构师、豪华游艇经纪人、海洋工业设计师、3D 视觉工作室及船舶工程爱好者。
- 目标：交付一款令人震撼的写实级 3D 船舶 CAD 与海洋物理配置器，展示顶尖 WebGL 着色器水体、可动多甲板室内建筑架构与实时船舶力学计算。
- 语调：北欧超级游艇船厂奢华格调：利落的航海精密感、冷峻钢材与温润柚木的碰撞、宏伟的远洋尺度。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包引入 @fontsource/cormorant-garamond (500, 600, 700)、@fontsource/inter (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500, 600)。
  - 规划 28–36+ 个职责清晰分离的 TypeScript 模块，涵盖 src/naval/（vesselTypes.ts、editions.ts 含 5 套船厂涂装/甲板预设、hydrostatics.ts 精确傅汝德航速、功率曲线、油耗 L/hr、续航 nm、排水量与 GM 稳性公式、store.ts 50 步撤销/重做状态）、src/scene/（gerstnerOcean.ts 自定义 GLSL 多波海浪着色器 + 同步船体浮力的 JS 波高求值器 + 艉流白沫与船艏飞沫粒子、hullBuilder.ts 放样 48m 探险船体、球鼻艏、折叠式艉部海上露台、栏杆与旋转雷达桅杆、interiorDecks.ts 含暖舱照明的精装 3 甲板右舷剖切与爆炸分层几何体、aftModules.ts 可切换直升机坪/泳池/接驳艇艉部甲板模块、teakTextures.ts 程序化柚木拼缝嵌胶与拉丝船漆 PBR 贴图、marineSky.ts 4 套大气穹顶天空、yachtEngine.ts Three.js 60fps 浮力循环、20 秒试航相机样条曲线、OrbitControls 与 preserveDrawingBuffer）、src/audio/（oceanAudio.ts 程序化船艏破浪声、海风与航速映射混动引擎嗡鸣，接入 MediaStreamDestination）、src/exporters/（objExporter.ts、webmSeaTrial.ts、specExporter.ts）以及 src/components/（TopBar.tsx、OceanViewport.tsx、NavalInspector.tsx、HydrostaticChart.tsx、SeaTrialTimeline.tsx、ExportModal.tsx）。
  - 初始打开即呈现令人屏息的 3/4 直升机航拍试航主视角：在地中海黄金时刻光线中，48m 冰蓝/珍珠白探险超级游艇劈开粼粼 GLSL Gerstner 涌浪，身后拖曳清冽白色艉流泡沫，雷达扫描器匀速旋转，沙龙内透出温润金色灯光，辅以利落的航海 HUD 遥测数据！
  - 在 1440x900、1920x1080 与 390x844 移动端执行全面 Playwright 校验，逐一测试全部 5 套船厂典藏版、完整船体 / 右舷剖切 / 甲板爆炸分层、3 种艉部模块、液压海上露台展开、蒲福 1→7 级海况、0→16 节航速、4 种天空氛围、20 秒试航影片回放以及 OBJ/PNG/WebM 导出弹窗，确保零控制台与 WebGL 错误。

## 变量
- [YARD_NAME] — 船厂品牌名称（默认：「北基尔海工」）。虚构的豪华游艇船厂名称
- [VESSEL_NAME] — 默认游艇型号（默认：「极光 48 号 · 探险级超级游艇」）。初始加载的超级游艇项目名称
- [NAVAL_SPEC] — 主尺度参数（默认：「总长 48.0m · 498 总吨 · 5,200 海里续航」）。核心船舶规格徽章
- [OCEAN_TAG] — 仿真能力标签（默认：「Gerstner 海浪物理 · 多甲板剖切」）。技术亮点徽章
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/3d-explorer-superyacht-naval-cad 的小字「Template by VibeFather」链接（默认：是；删除此行即可移除）

「页面与区块」中的文案均针对默认值编写。如果你的变量值不同，请相应重写所有标题、段落、标签与画面内容——保持相同的字数长度、语调与结构。布局、色彩、字体与动效保持原描述不变。
将所有文案、图片路径与链接集中存放在同一个内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-explorer-superyacht-naval-cad?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
