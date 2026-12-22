> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 无限画布情绪板

请严格按照以下规范构建该网站。将 [VARIABLES] 替换为你自己的值，其余设计与实现细节保持不变。

## 简介
[BRAND] 为 [PROJECT] 铺开的工作室大桌面：一个全视口、可自由平移缩放的平面世界，打开时便已错落铺满五组具名情绪板。照片、便利贴与色卡带着微倾角度与叠压层次，静置于一块高饱和度绿色切割垫之上。没有可滚动的长页面，也没有营销落地区块：画布本身就是第一屏，也是全部产品。访客可带惯性拖拽任何物件、通过缓动镜头在各组情绪板间切换、查看实时小地图，并一键将所有素材按标签飞散归类，或再次原位归巢。如果变量值与默认值不同，请重写所有文案（板名、便签、图注、色卡名、alt 描述）以契合新主题，全部收纳于 src/content.ts 中，同时保持每个条目的 id、坐标、尺寸、旋转角度、图片文件名与标签槽位不变。

- 目标受众：创意工作室、艺术总监、室内与品牌设计师，以及希望把视觉调研成果以沉浸探索空间形式呈现给 [PROJECT] 团队的作品集创作者。
- 核心目标：在第一次拖拽的几秒内，便让网站手感宛如工作室日日使用的真实工具：平移桌面、拉近某块情绪板、顺手甩出一张照片、按标签聚类，再令所有物件精准飞回原位。
- 语气风格：真实工作台口吻：干练、具体、略带主见。便利贴读起来像同事隔着工作台互相商讨，带着确切的数量与报价；工具标签则简短平实。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT), react-dom (MIT), vite (MIT), @vitejs/plugin-react (MIT), typescript (Apache-2.0), tailwindcss (MIT), postcss (MIT), autoprefixer (MIT), gsap (GSAP Standard License，免费含商用), lucide-react (ISC), @fontsource-variable/bricolage-grotesque (OFL-1.1), @fontsource-variable/instrument-sans (OFL-1.1), @fontsource/dm-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 创建 Vite 5 + React 18 + TypeScript 项目，设置 base 为 './'、build.outDir 为 'dist'、build.sourcemap 为 false。单一入口 index.html，不引入路由库。
  - 在 Tailwind 主题中扩展下方精确色彩，并设置 fontFamily：display 为 'Bricolage Grotesque Variable'，body 为 'Instrument Sans Variable'，mono 为 'DM Mono'。
  - 在 src/main.tsx 中导入 Fontsource 字体包：Bricolage Grotesque 可变字体、Instrument Sans 可变字体，以及 DM Mono 400 与 500。
  - 文件结构：src/content.ts（全部文案与物件数据）、src/camera.ts（相机状态、屏幕与世界坐标换算、视口适配、惯性衰减）、src/items.ts（物件坐标、抛掷物理、弹簧回弹）、src/cluster.ts（聚类排版与贝塞尔弧线）、src/Minimap.tsx、src/Panels.tsx、src/App.tsx。
  - 手写相机与物理引擎。世界容器为单个绝对定位 div，设置 transform-origin 0 0、transform translate3d(x, y, 0) scale(k) 与 will-change transform。所有逐帧变换通过单个 requestAnimationFrame 循环结合 refs 直接写入 DOM 样式；React state 仅保存低频 UI 状态（当前选中项、聚类模式、当前情绪板、搜索词、取整后的缩放百分比）。
  - 将 html、body 与 #root 设为 height 100dvh、overflow hidden、overscroll-behavior none。画布根节点设置 touch-action none 与 user-select none。滚轮监听须配置 passive false 并调用 preventDefault。
  - 图片存放于 public/images 并以相对路径引用。为每张 img 设置 draggable false 与 pointer-events none。
  - 在项目根目录编写 ASSETS.md，列出全部下载的图片以及 Lucide 和字体包的署名与许可信息。

## 变量
- [BRAND] — 工作室名称（默认值："青桲院"）。虚构创意工作室名，显示在索引卡与页面标题中。
- [PROJECT] — 桌面项目名称（默认值："海蓬湾酒店"）。这组情绪板所服务的委托项目；便签、图注与色卡名称随之联动。
- [DIRECTION] — 创意方向简述（默认值："海盐、麻绳与低垂微光：一座宛如潮水刚刚退去的酒店。"）。置于项目名称下方的一句话定位。
- [BOARDS] — 五组情绪板名称（默认值："抵达, 客房, 潮汐酒吧, 印刷物, 制服"）。英文逗号分隔，严格五项，按 b1 至 b5 顺序对应。
- [TAGS] — 五个标签名称（默认值："肌理, 光线, 器物, 纹样, 色彩"）。英文逗号分隔，严格五项。五个槽位含义固定：材质表面、氛围光线、实体物件、重复纹样、色板体系。
- [CREDIT] — 在索引卡最底部保留一行小字「Template by VibeFather」链接至 https://vibefather.ai/t/infinite-canvas-moodboard（默认：保留；删除此行即可移除）

「页面与区块」中的文案基于默认值编写。如果你的变量值不同，请按相同的篇幅、语气与结构重写所有标题、段落、标签与图片说明；布局、色彩、字体与动效规范保持不变。
将全部文案、图片路径和链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块分键，以便日后无需改动组件即可替换内容。

## 设计规范
### 色彩
- 切割垫绿 `#0A5C4B` — 整张工作台：全视口自愈合切割垫背景，极具辨识度的核心记忆色。
- 深垫绿 `#074537` — 视口四周径向暗角，由 55% 处的透明平滑过渡至 100% 边缘的此色。
- 次级网格点 `#2F8B75` — 细密点阵网格。
- 主网格点 `#7CCDB5` — 每隔 8 格一颗略大的主定位点。
- 朱砂橙 `#FF4A1C` — 唯一行动强调色：主按钮底色（配墨绿字）、选中光环、小地图视口框、当前情绪板侧标、「器物」标签圆点。
- 暖纸白 `#FFF8E8` — 照片卡纸、色卡底纸、悬浮面板、桌面上的板名大字与裁切角标、「色彩」标签圆点。
- 墨绿 `#10231E` — 暖纸白、便利贴与朱砂橙上的主文字。
- 柔墨绿 `#4A5C55` — 仅用于暖纸白上的次要文字。
- 万寿菊黄 `#FFC21F` — 便利贴底色、70% 不透明度纸胶带条、「肌理」标签圆点。
- 泡泡糖粉 `#FF9CC7` — 便利贴底色、「纹样」标签圆点。
- 天青蓝 `#86D2FF` — 便利贴底色、「光线」标签圆点。

### 字体排印
- 展示字体：情绪板大标题、项目名、聚类组标题、便利贴正文（字重 500）：Bricolage Grotesque (OFL)，字重 500/700/800
- 界面文字：面板列表行、按钮、标签胶囊、搜索框：Instrument Sans (OFL)，字重 400/500/600
- 等宽字体：照片图注、十六进制色值、计数、缩放百分比、便签署名：DM Mono (OFL)，字重 400/500

### 布局与动效
- 间距规范：在 100% 缩放下，1 世界单位等于 1 CSS 像素。悬浮面板距视口边缘 16px，面板间距 8px；面板内边距 14px；列表行桌面端高 40px，768px 以下触控目标不低于 44px。
- 圆角规范：纸质物件近乎直角：照片卡纸与色卡 3px，便利贴 2px。悬浮面板 14px，按钮 9px，标签胶囊全圆角。
- 动效：平移惯性：松手时取最后 80ms 指针采样计算速度，上限 3 px/ms，每 16.67ms 乘以 0.94 衰减，低于 0.02 px/ms 时停止。
- 动效：缩放控制：缩放倍率 k 限制在 0.08 至 2.5 之间。滚轮与双指捏合始终锁定光标或双指中点所对应的世界坐标不动。
- 动效：物件拖拽：抓取时在 120ms 内抬起（放大至 1.035、旋转回正至 0、投影加深、置顶层级）。松手后按最后 80ms 速度惯性抛掷（上限 1.8 px/ms），每 16.67ms 乘以 0.90 摩擦减速，随后经弹簧回落至缩放 1 与初始倾角（stiffness 220, damping 18, mass 1），带有一丝清晰可见的轻微过冲。
- 动效：相机运镜（切板、适配全览、点击小地图、定位物件）：使用 GSAP 对进度 t 补间，缓动 power2.inOut，时长 0.6s + 0.5s * min(1, distance / 2500)（以世界单位计）。对世界中心线性插值、对 log(k) 线性插值，再将 k 乘以 1 - dip * sin(pi * t)（其中 dip = min(0.35, distance / 8000)），使长距离跳转在飞行中段自然略微拉远。画布上的任意指针或滚轮输入均立即中止当前补间。
- 动效：标签聚类：每件素材在 0.85s 内按 power3.inOut 沿二次贝塞尔曲线从当前位置飞向目标点。控制点取起终点中点沿法线偏移 120 + (index % 5) * 30 世界单位，正负方向随索引交替。旋转同步补间至目标角度。延迟 = groupIndex * 0.06s + itemIndexInGroup * 0.035s。归位时沿反方向偏移弧线在 0.7s 内飞回。
- 动效：初次加载：所有物件按数组顺序错峰 0.02s，自 opacity 0、scale 0.96 在 0.4s 内按 power2.out 显现。顶部操作提示胶囊延迟 1s 后淡入。
- 动效：prefers-reduced-motion：关闭惯性、抛掷、弹簧与错峰；相机跳转与聚类切换改为瞬间直切；抓取抬升仅改变投影深浅。
- 视觉与图像风格：18 张裱于暖纸白卡纸上的照片：6 张为本项目同一组视觉风格定制生成，12 张源自克利夫兰艺术博物馆开放获取（Cleveland Museum of Art Open Access）的 CC0 馆藏名作（海岸油画、日本浪花木版画、织物与陶碗）。它们与便利贴和色卡共同构成第一屏的核心视觉锚点。其余所有细节——网格点阵、裁切角标、纸胶带与便签卷角——均由纯 CSS 绘制。

## 页面与区块
### [BRAND]，[PROJECT]（`index.html`）
1. **工作台面（世界空间与点阵网格）** — 页面无滚动条，无顶部营销通栏，整个视口即是绿色切割垫。五组情绪板按 [BOARDS] 顺序分布在世界坐标 (x, y, w, h) 中：
b1 '抵达' 0, 0, 1080, 960
b2 '客房' 1200, -40, 1070, 960
b3 '潮汐酒吧' 2380, 20, 900, 930
b4 '印刷物' 120, 1040, 1320, 900
b5 '制服' 1620, 1010, 1310, 900
情绪板本身无底色填充，仅在四角绘有暖纸白裁切角标（L 形，长 44、粗 3、70% 不透明度），左上角为板名标题：上方是 DM Mono 500 26 世界单位的编号（「01」），下方是 Bricolage Grotesque 800 84 世界单位的暖纸白板名，右侧缀以 DM Mono 400 26 世界单位的物件计数。标题位于世界坐标系内，随缩放等比变化。
   布局：画布根节点撑满全视口。点阵网格层为位于世界容器后方的全视口固定 div，采用两层 radial-gradient 背景：次级点半径 1.2px，主点半径 2px 且间距为 8 倍。基础点距为 32 世界单位乘以 k，background-position 实时跟随相机；当 k 低于 0.5 时将点距乘以 4，避免点阵糊成噪点。暗角层位于网格之上、世界之下，设置 pointer-events none。
开屏视角：桌面端将全部五块板完整适配进安全矩形（左 336、右 48、上 48、下 104）。768px 以下将 b1 适配进安全矩形（上 76、左右 12、下 176）。
   动效：平移操作：单指或鼠标左键拖拽空白台面，亦可在任意位置按住 Space + 拖拽或使用鼠标中键。台面悬停呈 grab 光标，平移中呈 grabbing。滚轮操作：按住 ctrlKey 或 metaKey 视为触控板捏合，按 exp(-deltaY * 0.01) 缩放；deltaMode 1 或 deltaX 为 0 且整数 |deltaY| >= 40 视为鼠标滚轮，按 exp(-deltaY * 0.0016) 缩放；其余情况按 deltaX 与 deltaY 平移。双指触控同时支持捏合缩放与平移，并自动取消进行中的物件拖拽。将视口中心限制在世界包围盒外扩 1200 单位以内。
2. **桌面上的 36 件素材** — 严格按以下数组顺序排布，该顺序同时决定初始叠放层级。坐标相对于所属情绪板原点。格式：id | 类型 | 所属板 | 标签槽 | x,y | 宽度 | 旋转角度 | 文件名或色值 | 图注或便签正文。
p-marsh | photo | b1 | Light | 0,120 | w660 | -1.2 deg | marsh.webp | 晨光初照的盐沼
p-lobby | photo | b1 | Texture | 620,150 | w440 | +2 deg | lobby.webp | 大堂石灰抹面与水磨石
p-pourville | photo | b1 | Light | 60,500 | w400 | +1.4 deg | low-tide-pourville.jpg | 《普尔维尔的退潮》，莫奈
n-1 | note | b1 | Light | 470,510 | w240 | -2.5 deg | marigold | 客人颠簸两小时碎石路才抵达。第一间厅堂必须传达：慢下来，这里由潮汐定日程。(伊内斯)
s-sand | swatch | b1 | Color | 730,520 | w150 | -4 deg | #D9C49A | 退潮沙
s-samphire | swatch | b1 | Color | 860,560 | w150 | +5 deg | #6F8F3A | 海蓬子绿
n-2 | note | b1 | Texture | 720,700 | w240 | +3 deg | pink | 大堂地面用贝壳骨料水磨石。阿德利石材报价每平方英尺 $38，工期 6 周。(托马斯)
p-room | photo | b2 | Light | 0,120 | w360 | -1.5 deg | room.webp | 面朝盐沼的客房
p-linen | photo | b2 | Texture | 330,140 | w300 | +2.2 deg | linen.webp | 双色水洗亚麻布样
p-smallwaves | photo | b2 | Pattern | 610,130 | w460 | -1 deg | small-waves.jpg | 《细浪》，神坂雪佳
p-teabowl | photo | b2 | Objects | 360,470 | w320 | -2 deg | tea-bowl.jpg | 桃山时代粗陶茶碗
s-seaglass | swatch | b2 | Color | 680,480 | w150 | +3 deg | #8CC7B8 | 海玻璃青
s-kiln | swatch | b2 | Color | 820,500 | w150 | -3 deg | #B8AC93 | 窑灰
n-3 | note | b2 | Color | 60,640 | w240 | +2 deg | sky | 共 22 间客房，9 间面向盐沼。这 9 间配靛蓝床头板，其余 13 间用赭石色。(普里娅)
n-4 | note | b2 | Texture | 690,700 | w240 | -3 deg | marigold | 只要水洗亚麻，绝不放装饰抱枕。托马斯，我是认真的。(普里娅)
p-bar | photo | b3 | Light | 0,120 | w500 | +1.2 deg | bar.webp | 暮色里的潮汐酒吧
p-nocturne | photo | b3 | Light | 460,160 | w440 | -2 deg | nocturne.jpg | 《夜曲》，惠斯勒
p-marbled | photo | b3 | Objects | 40,540 | w340 | -1.5 deg | marbled-bowl.jpg | 北宋绞胎陶碗
n-5 | note | b3 | Objects | 380,500 | w240 | +2.5 deg | pink | 锌面吧台设 14 席。单页酒单每日现印，排版得经得起老旧复印机的折腾。(托马斯)
n-6 | note | b3 | Objects | 640,540 | w240 | -2 deg | marigold | 牡蛎餐盘就选这支釉色？霍利斯窑厂做 120 件需 6 周，单价 $22。(伊内斯)
s-night | swatch | b3 | Color | 360,720 | w150 | -4 deg | #1F2A33 | 夜港深蓝
s-rope | swatch | b3 | Color | 510,740 | w150 | +4 deg | #B98B4E | 麻绳棕
p-rising | photo | b4 | Pattern | 0,120 | w600 | -1.4 deg | rising-waves.jpg | 《起浪》，神坂雪佳
p-hiroshige | photo | b4 | Pattern | 560,120 | w440 | +1.8 deg | shellfish-susaki.jpg | 《洲崎拾贝》，歌川广重
p-feathered | photo | b4 | Texture | 520,460 | w560 | -1 deg | feathered-panel.jpg | 秘鲁羽饰挂毯残片
p-shawl | photo | b4 | Pattern | 40,590 | w420 | +2 deg | shawl-border.jpg | 克什米尔披肩织边
s-yellow | swatch | b4 | Color | 1000,130 | w150 | +5 deg | #F2B90F | 羽翎黄
s-red | swatch | b4 | Color | 1110,290 | w150 | -3 deg | #B3341E | 氧化铁红
n-7 | note | b4 | Pattern | 1050,520 | w240 | +3 deg | sky | 房卡套：裁取这朵浪花，去掉月亮。双色专墨印刷可把单价压在 $0.40 以内。(伊内斯)
p-jacket | photo | b5 | Objects | 0,130 | w340 | -1.8 deg | jacket.webp | 靛蓝工装夹克
p-riga | photo | b5 | Objects | 300,120 | w540 | +1.5 deg | prestige-robe.jpg | 尼日利亚仪礼长袍
p-munisak | photo | b5 | Pattern | 800,130 | w500 | -1.2 deg | robe-bukhara.jpg | 布哈拉女士伊卡特长袍
p-loom | photo | b5 | Pattern | 360,470 | w320 | -2.4 deg | leaf-loom.jpg | 阿尔萨斯叶纹印染棉幅
s-indigo | swatch | b5 | Color | 700,470 | w150 | +3 deg | #17305E | 潮汐靛
s-zinc | swatch | b5 | Color | 850,520 | w150 | -4 deg | #8E9A9C | 锌灰
n-8 | note | b5 | Color | 1040,530 | w240 | +2.4 deg | pink | 前厅穿靛蓝夹克，后厨配原色未漂围裙。34 名员工每人 $180。(普里娅)
便签署名规则：括号内的人名另起一行渲染为「— 伊内斯」，采用 DM Mono 400 15 单位字号。上述标签对应 [TAGS] 的第 1 至 5 号槽位。
   布局：照片卡：暖纸白卡纸，宽 w，上左右内边距 10，图片以原始比例配合 object-fit cover 铺满内宽，底部为 34 单位高的图注栏，DM Mono 400 15 单位墨绿单行省略显示，右侧缀一枚 9 单位标签圆点。纸胶带：p-marsh、p-rising、p-bar、p-jacket 与 p-smallwaves 顶部正中跨贴一条 96×28、70% 不透明度的万寿菊黄胶带，旋转 -3 deg。
便利贴：正方形 w × w，平涂底色（marigold、pink 或 sky），内边距 20，Bricolage Grotesque 500 20 单位字号，行高 1.2，墨绿字。改写后的便签请控制在适当长度内以确保不溢出。右下角用 26 单位 linear-gradient 绘制纸角微卷。
色卡：暖纸白卡片 150 × 190，圆角 3，内边距 8。上部 124 单位为纯色块，下方为 Instrument Sans 600 15 单位色名与 DM Mono 400 13 单位柔墨绿十六进制色码。
所有物件共用多层投影：0 1px 1px rgba(3,30,24,.35), 0 6px 12px rgba(3,30,24,.28), 0 18px 32px rgba(3,30,24,.18)。抓起时加深为：0 4px 6px rgba(3,30,24,.3), 0 18px 32px rgba(3,30,24,.35), 0 44px 70px rgba(3,30,24,.35)。每个物件都是带 aria-label（取自图注或便签）的 button 元素。
   动效：拖拽阈值 4px。位移小于 4px 松手视为点击：选中该物件并呈现向外偏移 4 单位的 3 单位朱砂橙选框，外沿再包 1 单位暖纸白描边以便在绿垫上醒目易辨；点击色卡同时将十六进制色值复制至剪贴板，弹出持续 1.4s 的轻提示「已复制 #17305E」（剪贴板不可用时静默忽略）。双击物件时相机缓动聚焦至该物件并保留 15% 留白。在情绪板模式下拖拽会更新物件的原位坐标；在聚类模式下拖拽仅移动其聚类位置，因此点击归位仍会准确恢复原位。当缩放 k 低于 0.45 时，照片图注在 150ms 内淡隐至 opacity 0。
3. **索引卡（左上角悬浮面板）** — DM Mono 500 12px 大写眉标：「[BRAND] / 工作室桌面」。项目名「[PROJECT]」采用 Bricolage Grotesque 700 26px。[DIRECTION] 采用 Instrument Sans 400 14px 柔墨绿。元信息行采用 DM Mono 400 12px：「第 2 / 3 轮 · 36 件素材 · 5 组情绪板」。带 Search 图标的搜索框，占位符「搜索情绪板与素材」。情绪板列表行：等宽编号、板名、右对齐件数（「01 抵达 7」）。列表下方为通栏按钮「全览视图」配 Maximize 图标。无搜索结果时显示：「桌面上没有匹配的内容。」由于全站不设页脚，可选的 [CREDIT] 链接以 DM Mono 400 11px 置于此卡最底部。
   布局：固定于左上 top 16、left 16，宽 288，暖纸白底，圆角 14，投影同抓起状态物件。搜索实时过滤板名、图注与便签：匹配的情绪板保留为行，匹配的物件带标签圆点列于其下方。点击物件行即缓动聚焦并选中之。当前处于视口中心的情绪板行左侧显示 3px 朱砂橙竖条，文字加粗为墨绿 600。
768px 以下收起为顶部 52px 细条（top 12、左右 12），展示 [BRAND]、当前板名以及带 PanelLeft 图标的「情绪板」按钮。点击打开底部抽屉（最大高度 62dvh、顶部圆角 14、顶置拖条、X 关闭），承载全部索引内容。点选任一行后先关闭抽屉再执行相机运镜。
   动效：列表行悬停背景 rgba(16,35,30,.06)。点击情绪板触发相机运镜，将其以 8% 内边距适配进安全矩形。快捷键：数字键 1–5 跳转至对应情绪板，0 适配全览，/ 聚焦搜索框，Esc 取消选中并清空搜索。底部抽屉在 240ms 内滑入。
4. **标签操作条（左下角）** — 主按钮「按标签聚类」配 Shapes 图标，朱砂橙填充、墨绿文字、Instrument Sans 600。其后紧跟五枚标签胶囊，各带对应色点与计数：肌理 5、光线 6、器物 6、纹样 7、色彩 12。处于聚类模式时，主按钮文案切换为「返回情绪板」并配 Undo2 图标。
   布局：固定于左下 bottom 16、left 16，单行暖纸白面板，圆角 14，内边距 6，间距 4。标签胶囊高 36px 全圆角。标签色点：肌理=万寿菊黄、光线=天青蓝、器物=朱砂橙、纹样=泡泡糖粉、色彩=暖纸白加 1px 墨绿描边。768px 以下操作条横跨 bottom 12、左右 12，主按钮固定左侧显示图标与短标签（「聚类」/「返回」），右侧五枚胶囊隐藏滚动条横向滚动。
聚类排版于运行时依据实测物件尺寸动态计算：各组遵循 [TAGS] 顺序排成两行（上行槽位 1、2、3，下行槽位 4、5）。每组内按数组顺序以货架算法排入最大宽度 1000 单位的行中，物件间距 24 单位，缩放 0.8，倾角在 -1 与 +1 deg 间交替。列步距为最宽组宽 + 100；行步距为该行最高组高 + 160。整体居中于世界中心。每组上方悬置组标题：Bricolage Grotesque 800 72 单位暖纸白标签名、22 单位标签色点与 DM Mono 400 26 单位计数。聚类模式下隐藏情绪板标题与裁切角标（opacity 0）。
   动效：点击「按标签聚类」或按 C 键：物件沿设计规范中的弧线齐飞，最后一件落位后组标题淡入，同时相机自动适配整个聚类版图。在情绪板状态下点击某枚标签胶囊将直接进入聚类模式并聚焦该分组。在聚类状态下点击某枚胶囊则聚焦该组，并在 200ms 内将其他所有分组的物件淡暗至 0.28 不透明度；再次点击当前激活胶囊则取消高亮并适配全部聚类。点击「返回情绪板」或按 C 键令每件素材精准飞回原位坐标、倾角与叠放层级，随后相机适配全部五组情绪板。若在飞行中途点击切换，须从当前半途位置平滑反向衔接，绝不瞬间跳变。
5. **小地图与缩放控制（右下角）** — 缩放控件：Minus 缩小按钮、DM Mono 500 缩放百分比（「32%」）、Plus 放大按钮、Maximize 全览按钮。点击百分比数字以视口中心为锚点复归 100%。快捷键 + 与 - 以中心按 1.25 倍缩放；方向键每次平移 80px。右上角 top 16、right 16 置一枚暖纸白提示胶囊（Instrument Sans 500 13px）：「拖动画布平移 · 滚轮缩放 · 任意拖拽素材」；在首次平移、缩放或拖拽后淡出且不再出现。
   布局：右下 bottom 16、right 16 纵向右对齐叠放，间距 8px：上方缩放条，下方小地图。小地图为 232 × 150 暖纸白面板，圆角 14，内边距 6，内置按 devicePixelRatio 渲染的 canvas，底图为切割垫绿圆角内框。每件素材在当前实时位置绘制为实心矩形：照片用暖纸白，便签用各自底色，色卡用自身色值。当前视口矩形为 1.5px 朱砂橙描边、14% 朱砂橙填充，外沿加 1px 暖纸白线。768px 以下小地图缩至 128 × 88 置于 bottom 72、right 12，缩放条置于 bottom 72、left 12 并配 44px 触控按钮。移动端提示文案为「拖动平移 · 双指捏合缩放」，置于顶栏下方。
   动效：仅当相机或物件发生变动时在共享 rAF 循环中重绘小地图。小地图视野边界为所有物件与情绪板外框外扩 200 单位，聚类切换期间每帧向新包围盒缓动逼近 12%。拖拽小地图内的视口框可无缓动 1:1 实时拖移相机；点击小地图空白处则触发相机缓动，按当前缩放倍率将点击点移至视口中央。

## 素材
- 图像：第一组情绪板物件 p-marsh。下载 https://media.vibefather.ai/assets/cc7c93df-a1a1-4517-ba6b-a6c1e8f6c6ca/marsh.webp 至 public/images/marsh.webp。Alt：「黎明橙色天光下，蓝色水道蜿蜒穿过绿色海蓬子盐沼湿地」。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发；请将该确切署名记录于 ASSETS.md。
- 图像：第一组情绪板物件 p-lobby。下载 https://media.vibefather.ai/assets/cc7c93df-a1a1-4517-ba6b-a6c1e8f6c6ca/lobby.webp 至 public/images/lobby.webp。Alt：「晨光洒入的酒店大堂，石灰抹墙、贝壳水磨石地面与万寿菊黄软包长凳」。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发；请将该确切署名记录于 ASSETS.md。
- 图像：第二组情绪板物件 p-room。下载 https://media.vibefather.ai/assets/cc7c93df-a1a1-4517-ba6b-a6c1e8f6c6ca/room.webp 至 public/images/room.webp。Alt：「配靛蓝床头板与微皱白亚麻床品的客房，高窗望向盐沼」。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发；请将该确切署名记录于 ASSETS.md。
- 图像：第二组情绪板物件 p-linen。下载 https://media.vibefather.ai/assets/cc7c93df-a1a1-4517-ba6b-a6c1e8f6c6ca/linen.webp 至 public/images/linen.webp。Alt：「俯拍绿色桌面上折叠整齐的靛蓝与万寿菊黄水洗亚麻布」。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发；请将该确切署名记录于 ASSETS.md。
- 图像：第三组情绪板物件 p-bar。下载 https://media.vibefather.ai/assets/cc7c93df-a1a1-4517-ba6b-a6c1e8f6c6ca/bar.webp 至 public/images/bar.webp。Alt：「暮色下的小巧酒吧，锌面吧台、绿釉墙砖与琥珀玻璃吊灯」。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发；请将该确切署名记录于 ASSETS.md。
- 图像：第五组情绪板物件 p-jacket。下载 https://media.vibefather.ai/assets/cc7c93df-a1a1-4517-ba6b-a6c1e8f6c6ca/jacket.webp 至 public/images/jacket.webp。Alt：「挂在石灰墙木钉上的黄铜扣靛蓝棉质工装夹克」。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发；请将该确切署名记录于 ASSETS.md。
- 图像：物件 p-pourville。下载 https://openaccess-cdn.clevelandart.org/1947.196/1947.196_web.jpg 至 public/images/low-tide-pourville.jpg。Alt：「淡色崖壁下退潮蓝海泛起金色光斑的油画」。来源页 https://clevelandart.org/art/1947.196；作者 Claude Monet；Cleveland Museum of Art Open Access，CC0。在 ASSETS.md 中记录路径、来源 URL、作者与许可证。
- 图像：物件 p-smallwaves。下载 https://openaccess-cdn.clevelandart.org/1988.23.2.20/1988.23.2.20_web.jpg 至 public/images/small-waves.jpg。Alt：「沙色与浅灰条带层叠起伏的低矮波浪木版画」。来源页 https://clevelandart.org/art/1988.23.2.20；作者 Kamisaka Sekka；Cleveland Museum of Art Open Access，CC0。在 ASSETS.md 中记录路径、来源 URL、作者与许可证。
- 图像：物件 p-teabowl。下载 https://openaccess-cdn.clevelandart.org/1983.158/1983.158_web.jpg 至 public/images/tea-bowl.jpg。Alt：「灰色背景上一只质朴粗粝的褐色炻器茶碗」。来源页 https://clevelandart.org/art/1983.158；作者 Unknown maker, Japan, Momoyama period；Cleveland Museum of Art Open Access，CC0。在 ASSETS.md 中记录路径、来源 URL、作者与许可证。
- 图像：物件 p-nocturne。下载 https://openaccess-cdn.clevelandart.org/1941.89/1941.89_web.jpg 至 public/images/nocturne.jpg。Alt：「幽静水面上孤舟独泊、远景小镇朦胧的灰调版画」。来源页 https://clevelandart.org/art/1941.89；作者 James McNeill Whistler；Cleveland Museum of Art Open Access，CC0。在 ASSETS.md 中记录路径、来源 URL、作者与许可证。
- 图像：物件 p-marbled。下载 https://openaccess-cdn.clevelandart.org/2012.449/2012.449_web.jpg 至 public/images/marbled-bowl.jpg。Alt：「褐白双色泥胎如云纹交织的绞胎陶瓷碗」。来源页 https://clevelandart.org/art/2012.449；作者 Unknown maker, China, Northern Song dynasty；Cleveland Museum of Art Open Access，CC0。在 ASSETS.md 中记录路径、来源 URL、作者与许可证。
- 图像：物件 p-rising。下载 https://openaccess-cdn.clevelandart.org/1988.23.1.7/1988.23.1.7_web.jpg 至 public/images/rising-waves.jpg。Alt：「深靛蓝底色上米白浪涛卷抱淡月的木版画」。来源页 https://clevelandart.org/art/1988.23.1.7；作者 Kamisaka Sekka；Cleveland Museum of Art Open Access，CC0。在 ASSETS.md 中记录路径、来源 URL、作者与许可证。
- 图像：物件 p-hiroshige。下载 https://openaccess-cdn.clevelandart.org/1985.315/1985.315_web.jpg 至 public/images/shellfish-susaki.jpg。Alt：「蜜桃色天空下人们在退潮滩涂拾贝的浮世绘木版画」。来源页 https://clevelandart.org/art/1985.315；作者 Utagawa Hiroshige；Cleveland Museum of Art Open Access，CC0。在 ASSETS.md 中记录路径、来源 URL、作者与许可证。
- 图像：物件 p-feathered。下载 https://openaccess-cdn.clevelandart.org/2002.93/2002.93_web.jpg 至 public/images/feathered-panel.jpg。Alt：「蓝黄双色羽毛拼织成大方格棋盘纹的织物挂饰」。来源页 https://clevelandart.org/art/2002.93；作者 Unknown maker, Peru, Far South Coast；Cleveland Museum of Art Open Access，CC0。在 ASSETS.md 中记录路径、来源 URL、作者与许可证。
- 图像：物件 p-shawl。下载 https://openaccess-cdn.clevelandart.org/1934.199/1934.199_web.jpg 至 public/images/shawl-border.jpg。Alt：「金底上饰以红绿卷曲佩斯利纹样的梭织披肩花边」。来源页 https://clevelandart.org/art/1934.199；作者 Unknown maker, Kashmir；Cleveland Museum of Art Open Access，CC0。在 ASSETS.md 中记录路径、来源 URL、作者与许可证。
- 图像：物件 p-riga。下载 https://openaccess-cdn.clevelandart.org/2013.6/2013.6_web.jpg 至 public/images/prestige-robe.jpg。Alt：「平铺展示的宽袖靛蓝刺绣仪礼长袍」。来源页 https://clevelandart.org/art/2013.6；作者 Unknown maker, Nigeria；Cleveland Museum of Art Open Access，CC0。在 ASSETS.md 中记录路径、来源 URL、作者与许可证。
- 图像：物件 p-munisak。下载 https://openaccess-cdn.clevelandart.org/2009.267/2009.267_web.jpg 至 public/images/robe-bukhara.jpg。Alt：「饰有浓烈梅紫、明黄与朱红伊卡特扎染纹的宽摆长袍」。来源页 https://clevelandart.org/art/2009.267；作者 Unknown maker, Bukhara, Uzbekistan；Cleveland Museum of Art Open Access，CC0。在 ASSETS.md 中记录路径、来源 URL、作者与许可证。
- 图像：物件 p-loom。下载 https://openaccess-cdn.clevelandart.org/1935.113/1935.113_web.jpg 至 public/images/leaf-loom.jpg。Alt：「深蓝底色上印有淡雅叶枝纹样的棉布织幅」。来源页 https://clevelandart.org/art/1935.113；作者 Unknown maker, Alsace, France；Cleveland Museum of Art Open Access，CC0。在 ASSETS.md 中记录路径、来源 URL、作者与许可证。
- 图标：仅使用 lucide-react (ISC)：Search、Plus、Minus、Maximize、Shapes、Undo2、PanelLeft、X。默认描边宽度 1.75。在 ASSETS.md 中登记一次即可。
- 字体：通过 Fontsource 自托管：@fontsource-variable/bricolage-grotesque、@fontsource-variable/instrument-sans 与 @fontsource/dm-mono，在 src/main.tsx 中导入。均遵循 OFL-1.1。

## 禁忌事项
- 无后端、无服务端代码、无 API 路由、无数据库、无认证账号、无云同步或上传功能：情绪板为 src/content.ts 中的本地示例数据，刷新即恢复初始布局。切勿添加任何持久化保存功能。
- 不得引入现成画布、白板或设计工具 SDK，也不得使用第三方拖拽或手势库。相机、惯性、抛掷物理与弹簧全部从零手写；GSAP 仅负责相机与聚类补间动画。
- 不得抄袭任何现有白板或设计软件的 Logo、产品名、工具栏布局、图标集或自定义光标。严格采用本文指定的面板位置与原生抓手光标。
- 严禁使用商业授权画布 SDK 或受限 UI 组件库（如 Aceternity UI 或 Tailwind Plus）的源码。
- 不得借用现有情绪板产品的文案、示例板或新手引导。不加教学浮层；右上角那枚提示胶囊即是全部引导。
- 严禁使用来自真实设计师、商业广告、杂志或图钉社交网站的图像，也不可使用含可辨识品牌、商标、商品包装或商业地标的照片。
- 严禁使用 Unsplash、Pexels、Pixabay、Google Images、占位图服务或外链盗链文件。严格使用列出的 18 张图片并下载至 public/images。
- 严禁使用商业字体，不得从 fonts.googleapis.com、fonts.gstatic.com、Adobe Fonts 或任何 CDN 加载字体；须通过指定 Fontsource 包自托管。
- 切勿将绿色切割垫台面改为米白、奶油色或中性灰：切割垫绿搭配暖纸白物件与朱砂橙正是本模板的灵魂标识。
- 不得增加可滚动页面、落地营销区块、顶部导航栏、价格表或页脚色带。画布是唯一的屏幕。
- 界面中不得出现任何日期或年份。
- 严禁接入统计分析、CDN script/link 标签或任何外部网络请求。全部资源打包在 dist/ 内交付。
- 生产构建须经压缩、无 source maps 且不把 src/ 拷入 dist/；保持 Vite base './' 且 dist/ 体积低于 20 MB。
- 任何内部链接须指向具体文件名（如 ./index.html），绝不使用裸目录。
- 须在 1440×900 与 390×844（含触控）下零控制台报错运行，并严格按规范遵循 prefers-reduced-motion。
- 除可选的 [CREDIT] 链接外，站内绝不提及 VibeFather。全部文案采用自然干练的简体中文。

---
— Prompt by VibeFather · https://vibefather.ai/t/infinite-canvas-moodboard · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
