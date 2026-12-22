> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 天坛建筑

严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值，其余内容保持不变。

## 简介
打造一座令人叹为观止的博物馆级 **3D 天坛建筑与木构剖面工作室**（`[MONUMENT_TITLE]`，题记 `[INSCRIPTION]`，献词 `[DEDICATION]`），以极致的纯程序化 Three.js PBR 细节重现标志性的圆形祈年殿（*Qiniandian*）。标志性皇家色谱：天际钴蓝琉璃瓦（`#133B8C` 与 `#1D56B8`）、宫廷朱红漆柱（`#9E211D`）、汉白玉雕花坛石（`#EFECE4`）、皇家鎏金青铜与斗拱贴金（`#DFB454`）、孔雀石青绿彩画梁枋（`#1F6B68`）以及冬日暮色墨蓝（`#0F1827`）。架构 26 个以上模块化 TypeScript 文件：（1）**纯程序化 Three.js 3D 祈年殿与三层汉白玉祈谷坛**——三层同心退台式圆形汉白玉须弥座坛台，配有雕花望柱（`wangzhu`）、凹雕石栏板、探出式螭首排水龙头（`chishou`）、宽阔的中轴仪礼台阶、浮雕皇家云龙丹陛（`danbi`）及两侧栏板；圆形殿基配有朱红雕花隔扇门与描金裙板；**三重飞檐钴蓝琉璃瓦攒尖顶**，呈现优美的反宇曲面坡度、放射状筒瓦垄线、起翘飞檐与仪礼脊兽、每层檐下皆设青绿描金斗拱昂翘额枋，顶冠璀璨的多重鎏金莲花宝顶；四周环以开阔圆形石砌广场、虬曲苍劲的深绿古柏以及朱红院落牌楼剪影；（2）**丝滑交互式木构 X 光剖面滑块（0%–100%）**——拖动滑块可平滑收缩/裁切三重蓝瓦屋顶与外围隔扇门前侧 150° 扇区，显露内部纯正的无钉中国古典榫卯木构骨架：**4 根雄伟的中心描金龙井柱**（象征四季）、**12 根中圈金柱**（象征十二月）、**12 根外圈檐柱**（象征十二时辰）、同心圆形额枋梁架、放射状屋顶椽木，以及华丽凹陷的鎏金藻井穹顶（`zaojing`），并配有可点击的结构标注锚点；（3）**4 种戏剧性氛围与 5 个电影机位**——默认呈现晶莹通透的 **`冬日飞雪`**（清冽冬阳在钴蓝琉璃瓦上折射微光，汉白玉栏杆与屋檐轻覆积雪，900 片雪花轻柔飘落！），另含 **`落日鎏金`**、**`皇家蔚蓝`** 与 **`宫灯暮色`**（温暖摇曳的金色纸灯笼映亮朱红廊柱与白玉台阶！）；5 个阻尼电影机位（`中轴御道`、`三重飞檐`、`白玉丹陛`、`木构剖面`、`穹顶曼陀罗`）+ OrbitControls + 自动导览巡游；（4）**程序化古琴与皇家青铜编钟 Web Audio 音效 + `#gift=` 图志分享链接 + 2 倍高清建筑图版 PNG 与 20 秒 60fps 影片 `.webm` 导出**。

- 受众：建筑师、3D 图形鉴赏家、历史与文化遗产爱好者，以及展示前沿 AI 3D 建模能力的创作者。
- 目标：以 100% 纯程序化 Three.js 实现过目难忘的照片级建筑还原度与令人震撼的榫卯剖面清晰度。
- 语气：皇家博物馆建筑图志风格：严谨的仪礼对称感、深邃的钴蓝与朱红威仪、沉静典雅的象牙白排版，以及宁和空灵的声景氛围。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置与结构：
  - 在 `vite.config.ts` 中配置 `base: './'`、`build: { sourcemap: false }`，并将 `three` 拆分为独立的 `manualChunk`。
  - 在 `src/main.tsx` 中本地打包纯拉丁字集的 OFL 字体 `@fontsource/cormorant-garamond`（500、600、700）、`@fontsource/plus-jakarta-sans`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500）。
  - 规划 26 个以上 TypeScript 模块，分布在：`src/temple/`（`scene.ts`、`marbleAltar.ts` 三层圆形栏板/台阶/丹陛/螭首排水口、`tripleRoof.ts` 带平滑剖切弧面几何的钴蓝琉璃三重檐屋顶/瓦垄/飞檐/宝顶、`timberInterior.ts` 4 龙井柱 + 12 金柱 + 12 檐柱/梁枋/椽木/藻井穹顶、`dougongCornice.ts`、`courtyardAndPines.ts`、`atmosphereFx.ts` 飞雪/宫灯/天空穹顶、`proceduralTextures.ts` 钴蓝琉璃釉面/汉白玉/朱红大漆/彩画梁枋、`cameras.ts`、`annotations.ts`）、`src/audio/`（`imperialAudio.ts` 程序化古琴五声音阶乐句 + 共鸣青铜编钟 + 风雪环境音 + MediaStreamDestination）、`src/store/`（`templeStore.ts` 含 `#gift=` 编解码）、`src/exporters/`（`exportMonograph.ts` 2x 图版 PNG + 20s WebM），以及 `src/components/`（`TempleHeader.tsx`、`DirectorDock.tsx`、`StructureInspector.tsx`、`DedicationModal.tsx`、`ExportModal.tsx`）。
  - 打开即直接进入清冽冬雪（或晴日冬雪）氛围下的「中轴御道」主视角，使标志性的三重钴蓝琉璃顶、朱红漆柱、覆雪汉白玉三层坛台与飘落雪花占据 >=80% 视口画面且零杂乱遮挡！
  - 始终以标准方式干净初始化 Three.js WebGLRenderer（切勿因 `failIfMajorPerformanceCaveat` 或软件渲染器探测而拒绝 WebGL2）；将 `pixelRatio` 上限锁定为 `Math.min(window.devicePixelRatio, 1.5)`。

## 变量
- [MONUMENT_TITLE] — 古建标题（默认：「天坛」）。显示在顶栏与导出的建筑图版上
- [INSCRIPTION] — 建筑副题记（默认：「三重钴蓝琉璃檐与无钉榫卯木构天象。」）。印于建筑图版上的图志铭文
- [DEDICATION] — 珍藏献词（默认：「致知音 · 穹宇古建」）。用于 `#gift=` 分享链接的专属献词
- [CREDIT] — 在页脚保留一个低调的「Template by VibeFather」链接，指向 https://vibefather.ai/t/3d-temple-of-heaven-architecture（默认：保留；删除此行即可移除）

「页面与区块」中的文案均按默认值编写。如果你的变量值不同，请按相同长度、语气与结构重写每一处标题、段落、标签与画面文案。布局、色彩、字体与动效保持原样。
将所有文案、图片路径与链接集中存放在同一个内容文件（例如 `src/content.ts`）中并按区块索引，以便后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-temple-of-heaven-architecture?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
