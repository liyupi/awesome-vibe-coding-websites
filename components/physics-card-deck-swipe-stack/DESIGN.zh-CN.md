---
name: "弹簧物理卡组滑动叠层"
name_en: "Physics Card Deck Swipe Stack"
rounded: "full"
colors:
  warm_alabaster_studio: "#F5F2EC"
  archival_card_ivory: "#FFFDF9"
  stone_hairline: "#E5DFD5"
  espresso_ink: "#1C1917"
  warm_peat_muted: "#6B645C"
  forest_save_stamp: "#1E7E5A"
  terracotta_skip_stamp: "#C84B31"
  ochre_daylight: "#B87D28"
typography:
  editorial_card_titles_and_empty_deck_completion_heading: { family: "Fraunces", weights: [500, 600, 700] }
  card_descriptions_location_metadata_stamp_badges_and_compact_ui_controls: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  card_deck_index_counter_01_07_metric_tags_and_tsx_code_drawer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全视口弹性居中画布（min-h-dvh w-screen bg-[#F5F2EC] flex flex-col items-center justify-center px-4 py-6 overflow-hidden）。堆叠卡组主框（桌面端 356px x 468px，移动端 min(340px, calc(100vw - 2.25rem)) x 436px）居中呈现，与下方紧凑触感操作栏保持 24px 垂直间距。卡内插画区在象牙卡纸内缩 12px，底部编辑排版区采用 18px 内边距。角落浮标严格固定在 fixed bottom-4 right-4（距边缘 16px）。"
radius: "舒展温润的画册几何规范：卡片外圆角 26px，卡内 SVG 插画框圆角 18px，油墨印章圆角 10px，触感跳过/撤销/洗牌/收藏圆形按钮与角落 Controls/Code 胶囊采用 9999px 全圆角，悬浮气泡面板圆角 20px。"
---

# 弹簧物理卡组滑动叠层 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖雪花石膏舞台** `#F5F2EC` — 纯净均匀的零冗余边框温暖摄影棚底色
- **典藏象牙卡纸** `#FFFDF9` — 立体触感卡纸主体与紧凑触感操作按钮底色
- **暖石细边** `#E5DFD5` — 锐利 1px 卡纸边缘高光与内嵌操作坞边框色
- **浓缩墨棕** `#1C1917` — 主 Fraunces 卡片标题、激活图标与高对比度标签色
- **暖泥炭灰** `#6B645C` — 地点副标题、建筑材质标签与卡片索引读数色
- **森林收藏印章** `#1E7E5A` — 右滑收藏印章、收藏按钮强调色与方向边框微光
- **赤陶跳过印章** `#C84B31` — 左滑跳过印章、跳过按钮强调色与温暖建筑日光点缀
- **赭石日光** `#B87D28` — 次级建筑几何插画高光与温暖画册徽章色

## 字体排版
- **编辑卡片主标题与滑完收尾页标题** — Fraunces（OFL），字重 500/600/700。请自托管字体文件。
- **卡片简介、地点信息、印章徽标与紧凑界面控件** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **卡组序号计数（01 / 07）、空间指标标签与 TSX 代码抽屉** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全视口弹性居中画布（min-h-dvh w-screen bg-[#F5F2EC] flex flex-col items-center justify-center px-4 py-6 overflow-hidden）。堆叠卡组主框（桌面端 356px x 468px，移动端 min(340px, calc(100vw - 2.25rem)) x 436px）居中呈现，与下方紧凑触感操作栏保持 24px 垂直间距。卡内插画区在象牙卡纸内缩 12px，底部编辑排版区采用 18px 内边距。角落浮标严格固定在 fixed bottom-4 right-4（距边缘 16px）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 原创内联程序化 SVG 建筑插画——零外部照片、零图库图片、零商业硬件轮廓。7 张卡片各自拥有独立的多层几何建筑版画与细腻 SVG feTurbulence 纸纹质感：(1) 夏至浴堂（Solstice Bathhouse）——映照在静谧峡湾水面的日光木构柱廊；(2) 暮光天文台（Vesper Observatory）——荒漠暮色下的夯土抛物面穹顶；(3) 椴木玻璃温室（Linden Glasshouse）——弧形铸铁肋骨与日光植物剪影；(4) 隼崖图书馆（Kestrel Cliff Library）——悬挑于海平层叠波纹之上的巨石阅览露台；(5) 炭木静院（Cinder Courtyard）——烧杉木圆形月洞门与镜面水池；(6) 雪花石膏画室（Alabaster Studio）——斜射天窗光柱穿透的拱顶灰泥工坊；(7) 赭石风亭（Ochre Wind Pavilion）——投下锐利正午几何影子的弧形洞石风墙。

## 形状与圆角
- 圆角规范：舒展温润的画册几何规范：卡片外圆角 26px，卡内 SVG 插画框圆角 18px，油墨印章圆角 10px，触感跳过/撤销/洗牌/收藏圆形按钮与角落 Controls/Code 胶囊采用 9999px 全圆角，悬浮气泡面板圆角 20px。（规范档位：`full`）

## 动效语言
- 通过 MotionValue dragX/dragY 对顶层卡片进行 60fps 直接指针追踪（配合 touch-action: none 与禁用文本选中），根据水平位移产生自然动态倾角（默认最大 ±16deg）并叠加细腻纵向握持俯仰。
- 方向性收藏与跳过印章随水平拖拽进度（22px -> throwThreshold）连续插值透明度（0 -> 1）与缩放（0.82 -> 1.04），同时在顶层卡片边缘点亮柔和的森林绿或赤陶环光。
- 动量甩出退场：松手时若水平位移 |dx| 超过 throwThreshold（默认 115px）或指针瞬时甩动速度 |vx| 超过 420px/s，卡片将顺沿拖拽轨迹与自然旋转角动量滑出画幅并渐隐，同时触发轻柔 Web Audio 纸卡弹动声。
- 轻盈弹簧回弹：未达阈值松手时卡片以 stiffness: 400、damping: 28 的弹性物理干脆利落回弹归位（x: 0, y: 0, rotate: 0）。
- 底层卡组连续景深插值：第 1、2、3 层底卡以阶梯缩放（0.955、0.91、0.865）、纵向错位（12px、24px、36px）与有机微交替倾角（-2.6deg、+3.1deg、-1.9deg）层叠显现，并随顶层卡片 |dragX| 增大实时向上平稳抬升、舒展归正。
- 按钮与键盘触发（跳过/收藏）均呈现带印章闪显的真实弧线甩出动画，绝非生硬删除；撤销（Undo）将上一张滑走卡片从退场边缘沿反向弧线飞回牌顶；洗牌（Shuffle）呈现 320ms 利落扇形散开再合拢的实体理牌动效。
- 完整遵循 prefers-reduced-motion：将大幅抛甩旋转与扇形散开降级为干净的 150ms 柔和淡换，同时保持拖拽、按钮滑动、撤销与洗牌全部功能完整可用。

## 品牌语气
温暖人文编辑触感工艺：雪花石膏摄影棚画布（#F5F2EC）、典藏象牙卡纸（#FFFDF9）、锐利赤陶与森林绿油墨印章、丝滑 60fps 物理动量反馈。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/physics-card-deck-swipe-stack · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
