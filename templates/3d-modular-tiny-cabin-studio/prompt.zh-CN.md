> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 模块化微型木屋工作室

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值；其余部分保持不变。

## 简介
为 [BRAND] 打造一座令人惊叹的、具备建筑专刊质感（Kinfolk monograph 级）的 Three.js 3D 模块化微型木屋建筑工作室，主推型号为「[CABIN_MODEL]」（「[ORIGIN_LINE]」，结算货币 [CURRENCY]）。整体采用温润北欧石灰岩亚麻（`#F3F0EA`）、云杉炭黑（`#191E1C`）、风化耐候钢余烬（`#B85532`）与松影鼠尾草绿（`#325849`）配色，将一座细节考究的离网装配式木构小屋安放于雕塑感地形台座之上，周围环绕建筑感常青松树、花岗岩巨石与砾石入户平台。用户可实时定制：(1) 4 种截然不同的建筑平面原型（28m² 独栋静思工作室、42m² 阿尔卑斯阁楼 A 字木屋、56m² 悬挑全景玻璃亭屋、68m² 双体庭院木屋配木质连廊）；(2) 外立面工艺与附加模块——4 种程序化 PBR 外墙包覆（烧杉板炭化雪松、原木西伯利亚落叶松、风化耐候钢、哑光立边咬合锌板）、屋顶造型（单坡斜顶 / 双坡人字顶 / 蝴蝶顶）、开窗比例（标准开窗 / 全景转角窗 / 落地玻璃幕墙并配可滑动露台玻璃门动画）、悬挑木露台（`无 / 前置 / 环绕式 + 雪松泡汤浴桶`）、屋顶双面太阳能阵列（`0–6.4 kW`），以及带温暖炉膛余烬与烟道暖光的燃木壁炉；(3) **4 种四季气候生态场景**，一键切换整套布光系统、地形材质、植被色系与室内暖光氛围（`高山黄金时刻`、`北欧雪松暮色`、`海岸花岗岩晨雾`、`秋日白桦清晨`），并附带即时**室内剖切视图开关**，将屋顶利落抬升以展露暖色桦木内装与家具（地台床、紧凑备餐台、壁炉、橡木餐桌）；(4) **实时建筑物理与交钥匙预制报价引擎**，动态计算墙体/屋面热阻 R 值、被动房气密等级、年采暖能耗 kWh、光伏离网自给率 %、吊装与运输就绪度，以及工厂预制 + 地基施工分项交钥匙报价；(5) 同步联动的 2D 建筑平面图与立面图视图 + 全离线导出（2x 建筑专刊 PNG 渲染图、2D 平面 SVG、JSON 配置存取，以及 `@media print` 预制委托方案 PDF）。

- 受众：预制木屋建造商、野奢露营与精品民宿开发商、住宅建筑师，以及计划定制离网林间居所的土地业主。
- 目标：打造一款富有情感感染力的 3D 建筑配置器，借由诗意气候光影与透明的建筑物理参数及交钥匙报价，促成买方即时咨询。
- 语气：北欧建筑专刊气质：静谧温润、充满诗意的日光与暮色微光，辅以严谨的建筑科学遥测数据。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT), lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包纯拉丁子集的 @fontsource/cormorant-garamond（500、600、700）、@fontsource/plus-jakarta-sans（400、500、600）与 @fontsource/jetbrains-mono（400、500）。
  - 规划 14 个以上模块化 TypeScript 文件，覆盖 src/engine/（cabinModel.ts；buildingPhysics.ts 精确计算围护表面积、基于保温等级与窗墙比的综合 U 值与 R 值、不同气候区年采暖负荷 kWh、屋顶光伏发电量 kWh 与离网自给率 % 以及分项交钥匙预制 BOM；pbrMaterials.ts 程序化 CanvasTexture 竖向炭化烧杉板、暖金落叶松、立边咬合锌板肋纹、耐候钢锈色、室内桦木胶合板及积雪/苔藓/花岗岩地形贴图；cabinGeometry.ts 构建全部 4 种建筑原型，含螺旋钢桩基、倒角木构框架、双层/三层反射玻璃、可滑动露台门、雪松露台与泡汤桶、屋顶光伏板、发光室内壁炉与暖桦木室内家具；scene3d.ts 含 4 套生态布光/天空/雾效系统、建筑感针叶/白桦树木、柔和阴影、平滑屋顶剖切抬升动画与机位预设）、src/presets/（editions.ts）、src/store/（cabinStore.ts，支持 50 步撤销/重做）、src/components/（TopBar.tsx、Viewport3D.tsx、FloorplanElevation2D.tsx、ConfiguratorRail.tsx、CommissionDossierView.tsx）及 src/exporters/（exportCabin.ts）。
  - 首屏默认载入标志性的「高山黄金时刻」下的 56m² 烧杉板与玻璃亭屋（低角度暖色日光斜掠竖向炭化木板，在悬挑雪松露台上投下利落松影，温暖琥珀室内灯光透过全景玻璃柔和透出）。
  - 实现完整离线导出能力：2x 建筑专刊 PNG 渲染图（附精致衬线图注及 m² / R 值 / 价格信息条）、2D 平面与立面 `.svg`、JSON 配置保存/载入，以及 `@media print` 预制委托方案 PDF。
  - 在 Playwright 中针对 1440x900、1920x1080、390x844 移动端及 prefers-reduced-motion 进行全面验证，覆盖全部 4 种平面原型、全部 4 种季节生态（含北欧雪松暮色）、屋顶剖切视图、滑动玻璃门开关与全部导出功能，确保零控制台报错。

## 变量
- [BRAND] — 木屋工作室品牌（默认值：「峡湾木舍」）。虚构装配式建筑木屋品牌
- [CABIN_MODEL] — 默认木屋系列（默认值：「索尔维克 56 亭屋」）。初始载入的模块化木屋型号标题
- [ORIGIN_LINE] — 工艺渊源副标（默认值：「工厂预制 · 北欧原木」）。顶栏副标题工艺说明
- [CURRENCY] — 报价货币（默认值：「USD」）。交钥匙报价使用的货币代码
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/3d-modular-tiny-cabin-studio 的小号「Template by VibeFather」链接（默认：保留；删除此行即可移除）

「页面与区块」中的文案均按默认值编写。若你的变量值不同，请相应重写所有标题、段落、标签与图片说明——保持相同篇幅、语气与结构。布局、色彩、排版与动效均保持所述不变。
将全部文案、图片路径与链接统一存放在单个内容文件（例如 `src/content.ts`）中并按区块分键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-modular-tiny-cabin-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
