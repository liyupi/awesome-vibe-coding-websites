> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 博物馆展览网站

请严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个虚构博物馆特展的单页网站：首屏由超大衬线体展名与一张极具视觉张力的馆藏器物摄影图共同锚定，下方依次呈现六件支持局部缩放端详的重点展品（点击即可检视——通过本地 CSS transform 实现缩放与拖拽平移）、克制沉静的参观信息区、可本地保存的预约时段选票器、四场示例活动日程，以及代码绘制的博物馆商店预告——整体采用画廊白底色配单一馆藏蓝强调色。

- 受众：规划分时段入场的周末访客、会员、学生，以及在购票前习惯先浏览展陈的设计爱好者与游客。
- 目标：引导访客在器物细节前放慢脚步，随后将兴趣顺畅转化为本地保存的分时段入场选择或活动行程。
- 语调：沉静的展陈图录口吻：精确的材质描述、简短的图注、从容不迫的句式；让器物本身说话。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：motion (MIT)、lucide-react (ISC)、@fontsource/fraunces (MIT)、@fontsource/inter (MIT)、@fontsource/ibm-plex-mono (MIT)
- 构建：`npm run build` → 静态文件输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置：
  - vite.config.ts：设置 base 为 './'、build.sourcemap 为 false，不将 src/ 中的任何文件拷贝至 dist/。
  - tailwind.config.js：扩展色彩 gallery #FAF8F3、ink #17181C、museum #2545C8、stone #F1EEE7、line #E4E0D6、plate #DEDBD4；扩展 fontFamily：display 为 'Fraunces'、body 为 'Inter'、mono 为 'IBM Plex Mono'。
  - 所有文案、展品、图注、活动、票务数据与商店单品均以带类型对象集中存放在 src/content.ts 中；组件内绝不硬编码文案。
  - 缩放检视器：src/components/ObjectImage.tsx 渲染带固定纵横比画框的 figure 及内部 img；检视状态（scale 1–3，pan x/y）通过单一内联 CSS transform 施加；pointerdown/move/up 处理拖拽，滚轮与按钮限制缩放范围；按 Escape 或点击重置按钮恢复 1x。不使用瓦片图服务，无网络请求。
  - 所选票务时段持久化保存至 localStorage，键名为 [BRAND_SLUG]-slot，其中 [BRAND_SLUG] 为 [BRAND] 转小写并以连字符连接后的标识。

## 变量
- [BRAND] — 博物馆名称（默认值：「子午馆」）。用于字标、首屏图注、页脚以及经由 [BRAND_SLUG] 生成的 localStorage 键名。
- [CITY] — 城市（默认值：「灰港」）。用于首屏眉标、馆址及交通指引文案。
- [SHOW_NAME] — 展览标题（默认值：「白日之度」）。用于超大衬线体首屏主标题及页面正文。
- [TICKET_PRICE] — 成人票价（默认值：「$18」）。用于选票器与总价行的成人分时段入场票价。
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/museum-exhibition-website 的小号「Template by VibeFather」链接（默认：是；删除此行即可移除）

「页面与区块」中的文案均按默认值编写。如果你的变量值不同，请按相同长度、语调和结构重写每一处标题、段落、标签与图像说明。布局、配色、排版与动效保持原样。
请将所有文案、图像路径和链接集中在同一个内容文件（例如 `src/content.ts`）中并按区块索引，以便后续替换内容时无需修改组件。

## 设计规范
### 色彩
- 画廊白（gallery）`#FAF8F3` — 温润暖白页面主底色
- 墨黑（ink）`#17181C` — 近黑正文与分割线
- 馆藏蓝（museum）`#2545C8` — 唯一强调色：链接、按钮、选中标签、栏顶装饰线、检视器外框
- 石灰白（stone）`#F1EEE7` — 交替呈现的静谧区段底色（导言、参观信息）
- 细线灰（line）`#E4E0D6` — 极细分割线、图像描边、表格线
- 底板灰（plate）`#DEDBD4` — 图注与器物摄影所用的中性灰无缝背景

### 排版
- 展示标题 / 超大衬线体：Fraunces (OFL)，字重 300/400/600
- 正文：Inter (OFL)，字重 400/500
- 等宽字体 / 标签、时间与图注：IBM Plex Mono (OFL)，字重 400/500

### 布局与动效
- 间距：通透的策展画册留白：区块桌面端 py-28 / 移动端 py-20；首屏 py-32；容器 max-w-[1200px] px-6；展品行间距 gap-16；各区块之间以极细分割线衔接。
- 圆角：近乎无圆角：标签芯片、按钮与时段选项为 2px；展品图保持直角配 1px line 描边；全站唯一胶囊圆角（999px）为小号「细观器物」角标。
- 动效：克制的入场显现：各区块在 500ms 内上移 16px 淡入，依次错开 60ms（Motion whileInView，仅触发一次）——比商业产品页更舒缓安静。
- 动效：首屏：展览主标题逐词上浮 12px，错峰 600ms；首屏器物摄影在 700ms 内从 scale 1.02 沉稳落至 1。
- 动效：缩放检视器：进入检视态时，图像在 300ms ease-out 内由 1 缩放至 2.4；拖拽随指针平移（cursor grab/grabbing）；滚轮缩放钳制在 1–3x；加号、减号与重置按钮驱动同一 transform 动画；激活图像外缘显现 1px museum 边框，同时「细观器物」角标淡出。
- 动效：芯片与步进按钮按下时 150ms 缓动缩放至 0.97；选票确认面板淡入并微移 12px。
- 动效：遵循 prefers-reduced-motion：入场显现瞬时完成；缩放功能仍可正常使用（属用户主动操作），但进入检视态时不播放缩放过渡动画。
- 图像与视觉：置于无缝中性灰（#DEDBD4）背景上的博物馆棚拍静物：每帧仅呈现一件虚构器物，居中留足呼吸边距，左上角柔和漫射光带出一道轻柔长影——宛如图录图版。仅限虚构器物；严禁真实艺术品、可辨识文化文物、人物、手部或画面内文字。

## 页面与区块
### [BRAND] — [SHOW_NAME] (`index.html`)
1. **站点顶栏** — 吸顶 72px 顶栏（gallery 底色），页面滚动后浮现 1px line 底部细线。左侧：Fraunces 600 20px ink 字标 [BRAND]。中间导航：展览、展品、参观、活动——Inter 500 14px ink/70，悬停变 ink 并带 2px museum 下划线。右侧：Inter 500 museum 文字链接「分时段预约」→ #tickets。移动端：导航收纳至 lucide 菜单按钮，点击展开全宽纵向链接抽屉。
   布局：内容器 max-w-[1200px]；未滚动前顶栏在首屏上方呈透明。
   动效：滚动超过 80px 后，细线与淡淡的 gallery 底色在 300ms 内淡入；移动端抽屉 250ms 下滑展开。
2. **首屏 — 一件器物，一题展名** — 眉标 mono 12px museum 大写：「当前特展 · [CITY]」。H1 为 [SHOW_NAME]，Fraunces 300 字号 clamp(64px, 11vw, 148px)，ink 色，紧凑行高，默认值刻意断作两行（「白日」/「之度」——首词后换行）。副文 Inter 400 18px ink/70 max-w-[52ch]：「钟表诞生前的计时史：四十一件曾丈量、清点并标记昼夜的器物——从螺旋水钟到结绳纪日。」链接「规划参观 ↓」Inter 500 museum → #visit。首屏器物照片 public/images/spiral-water-clock.webp（4:3，1px line 边框），alt 文本「中性灰背景上的铸铜螺旋水盆，内壁呈阶梯状」；图下附 mono 12px ink/60 图注：「螺旋水钟 · 铸铜 · [BRAND] 藏」。
   布局：画册叠压构图：lg:grid-cols-[52%_48%]；照片居右且左缘向 H1 末行下方探入 40px（H1 z-10 位于照片 z-0 之上）；移动端照片全宽排在副文下方。
   动效：主标题逐词 600ms 错峰升起；照片由 1.02 沉落至 1；其余元素保持静止。
3. **导言条带** — 单段 Inter 400 16px ink/80 max-w-[68ch]：「在发条出现之前，人们借水流、细沙、绳结与光影丈量时光。[SHOW_NAME] 汇集了这些朴素、精确而静美的造物，于一层五间展厅徐徐展开。」下方一行三项静谧数据（mono 12px ink/60 标签，Fraunces 300 32px ink 数值）：「41 件展品」、「5 间展厅」、「40 分钟慢游」。
   布局：stone 底色通栏区段；数据行采用 grid-cols-3 配 line 极细竖线分隔。
   动效：单次上浮淡入，500ms。
4. **重点展品 — 细观器物** — H2 Fraunces 300「六件器物，静待端详。」导语 ink/70：「点击任意展品即可近观——图像将在画框内放大，拖拽即可平移细节。」六件展品以左右交替的画册行呈现，每项包含展品画框（1px line 边框，cursor zoom-in，悬停时右上角浮现 mono 11px museum 小胶囊「细观器物」）和图注块（器物名 Fraunces 400 28px ink，材质行 mono 12px museum，说明 Inter 15px ink/70）：1. 螺旋水钟 — 铸铜 —「水流自盆沿注入，恰好一小时抵达圆心，内壁阶梯标出每一刻钟。」— public/images/spiral-water-clock.webp（4:3，复用首屏图），alt「中性灰背景上内壁呈阶梯状的铸铜螺旋水盆」。2. 刻齿潮汐碗 — 斑点炻器 —「碗沿刻有四十道缺口，每日挪动一枚卵石，记下家中的日月流转。」— public/images/tide-bowl.webp（1:1），alt「中性灰背景上口沿带刻度缺口的宽口炻器碗」。3. 黑沙漏瓶 — 吹制玻璃、黑沙 —「夜巡敲梆时翻转，四分钟流尽。」— public/images/black-sand-glass.webp（1:1），alt「中性灰背景上盛有黑沙的双球吹制玻璃器皿」。4. 结绳纪日索 — 亚麻纤维 —「绳结按日成簇，一年的光阴尽可捧于掌心。」— public/images/counting-cord.webp（1:1），alt「中性灰背景上盘绕成扁平螺旋状的结绳亚麻索」。5. 三环日晷 — 镂空黄铜 —「三环相套，三孔对影，正午日光穿过即可读出月份。」— public/images/ring-dial.webp（1:1），alt「中性灰背景上三枚嵌套的镂空黄铜环」。6. 纪日陶片 — 烧陶、白釉浆 —「每面压印三十点方阵，暮色降临便划去一点。」— public/images/day-tile.webp（1:1），alt「中性灰背景上刻有点阵方格的方形陶片」。点击图像即就地开启检视器：画框锁定尺寸，图像在 300ms 内放大至 2.4x，指针变为 grab，拖拽平移、滚轮缩放 1–3x，右下角浮现紧凑控制组（放大、缩小、重置图标按钮）；点击重置或按 Escape 恢复 1x。图注稳留画框下方。所有变换均由作用于 img 的本地 CSS 完成，无瓦片服务与网络请求。
   布局：各行交替左图右文 / 右图左文；图像列约占 55% 宽度；行间以 line 细线分隔；移动端统一为上图下文。
   动效：按动效规范执行：逐行错峰淡入；检视器入场缩放、拖拽平移、受限滚轮缩放及按钮缩放；激活图像显示 museum 边框。
5. **参观指南** — stone 底色通栏。H2 Fraunces「参观指南」。三列沉静信息，每列顶部起以 24px 宽 museum 短横线：开放时间 — mono 13px 表格：周二至周五 10:00–18:00、周六 10:00–20:00、周日 11:00–17:00、周一闭馆；附注「闭馆前 60 分钟停止分时段入场。」交通位置 —「[CITY] 奎隆街 3 号」与「距海港电车站步行两个街区，蓝色雨棚下方即入口。」票价标准 —「成人 [TICKET_PRICE] · 18 岁以下免费 · 16:00 后随喜入场。」
   布局：grid md:grid-cols-3 gap-10，每列带 museum 顶线。
   动效：三列依次错开 80ms 上浮淡入。
6. **分时段预约** — H2「分时段预约」。左侧说明 Inter 16px ink/70：「展厅按九十分钟时段分流入场。在下方选择星期与时间——记录将保存在当前设备。本功能为示例规划器：不产生扣款，亦不锁定真实名额。」票种步进器：成人 [TICKET_PRICE]、18 岁以下免费、优待票 $12——配减号/加号按钮及等宽计数。右侧选票卡（白底，1px line 边框）：「星期」芯片 周一至周日（MON–SUN）；「时段」按钮——10:00 可约、11:30 仅余少量（副标）、13:00 禁用态「已约满」、14:30 可约、16:00「随喜入场」；合计行 mono 13px ink「合计 $36」（默认两名成人）；主按钮「预留入场时段」（museum 填充，白字）。保存后替换为带 lucide 勾选图标的内联提示面板：「已保存至本设备。此为示例选票器——未发生任何收费，亦未锁定门票。」状态持久化于 [BRAND_SLUG]-slot，页面刷新后自动恢复。
   布局：lg:grid-cols-2 gap-12；选票卡 p-8；确认面板直接替换原按钮行。
   动效：芯片与步进器按压缩放至 0.97；确认面板淡入并滑动 12px。
7. **公共活动** — H2「公共活动」。四行以 line 细线分隔的活动条目，每行包含星期与时间 mono 13px museum、标题 Fraunces 400 24px ink、地点与标签 Inter 14px ink/70——周六 11:00「漫长的正午」，策展人导览，二号展厅，「凭展览门票免费参加。」；周日 14:00「编织一根纪日索」，亲子工作坊，研习室，「材料费 $6。」；周四 18:00「暮色中的尺度」，夜间延长开放，全馆，「中庭设有饮品吧台。」；周三 10:00「静谧时光」，低照度与低音量专场，一号展厅，「感官友好场次。」脚注 mono 12px ink/50：「示例日程——按周循环的展期安排，非实时日历。」
   布局：单列列表 max-w-3xl。
   动效：各行依次错开 60ms 上浮淡入。
8. **商店预告与页脚** — H2「将白日之度带回家。」三张代码绘制的商品卡片（白底内联 SVG，1px line 边框，1:1 正方形）：展览图录 — 代码绘书封：ink 矩形配 museum 书脊色带与一枚微型螺旋印记 — $34；结绳纪日手作包 — 代码绘盘绳：同心圆弧配绳结圆点 — $16；黑沙漏瓶 — 代码绘双球器皿：两圆以纤腰相连，下球半满黑色 — $48。品名标签 mono 12px ink/60，标价 Fraunces 20px ink；网格下方一行 Inter 14px ink/70 纯文本（无链接）：「中庭旁博物馆商店有售。」页脚：字标 [BRAND]、馆址「[CITY] 奎隆街 3 号」、小字声明 12px ink/50：「页面展示的器物、活动与价格均为虚构示例内容。」以及 [CREDIT]。
   布局：商品卡 grid md:grid-cols-3 gap-6；页脚 py-12 配顶部 line 细线。
   动效：商品卡错峰上浮淡入；SVG 图形保持静止。

## 素材
- image：六张生成的博物馆棚拍照片，下载至 public/images/ 且不用于他处：spiral-water-clock.webp（4:3，首屏与第 1 件展品）、tide-bowl.webp（1:1）、black-sand-glass.webp（1:1）、counting-cord.webp（1:1）、ring-dial.webp（1:1）、day-tile.webp（1:1）——用于重点展品区。每张均自 https://media.vibefather.ai/assets/d6bc3e92-31ba-4d4e-b2ed-0047c7a2cf43/<file> 下载。各图 alt 文本已在上方展品区写明。在 ASSETS.md 中署名：「Generated by VibeFather with qwen-image-3.0-pro, redistributable with this template.」
- icon：lucide-react npm 包（ISC 协议）：menu、x、plus、minus、rotateCcw（重置）、zoomIn、check、mapPin、clock。不使用其他图标库，不放品牌 Logo。
- font：Fontsource 包（MIT 协议）：@fontsource/fraunces 300/400/600；@fontsource/inter 400/500；@fontsource/ibm-plex-mono 400/500。在 main.tsx 中导入，严禁使用外部字体 CDN 链接。

## 禁忌事项
- 严禁使用真实博物馆、真实展览、真实艺术家或真实文物：展名、器物、图注、活动与商店商品均须虚构，不得暗示任何真实馆藏或借展关系。
- 展品仅为虚构器物——采用通用材质与器型，不得涉及可辨识的特定文化、宗教或国家文物，不得出现真实艺术品或复刻品。
- 缩放功能仅为基于已交付图片文件的本地 CSS transform 演示：不使用瓦片图服务器、不使用图像 API、交互时不产生任何网络请求。
- 票务与活动均为明确标示的按周循环示例模式；不得依赖真实系统时钟推算具体日期，不使用基于 JavaScript Date 的日历逻辑。
- 不涉及真实预订或支付：选票器仅保存至 localStorage，且确认提示须明确说明未收费、未锁定门票。
- 所有资源均自托管：字体用 Fontsource 包，图像本地下载，禁止任何 CDN script 或 link 标签、Google Fonts 或统计脚本。
- Vite 的 base 设为 './' 并使用相对资源路径；站内链接指向 index.html 锚点或真实文件名，严禁裸目录链接。
- 生产构建须压缩、不含 source map，dist/ 总大小低于 20 MB。
- 遵循 prefers-reduced-motion：入场显现瞬时完成，缩放进入检视态时不播放缩放动画（用户主动发起的缩放与平移仍正常可用）。
- 保持克制的色彩纪律：画廊白、墨黑与单一馆藏蓝；不使用渐变，UI 元素不加投影（唯一阴影仅存在于器物棚拍照片内部）。
- 除包含 [BRAND] 的纯文本 <title> 与 favicon 外，不堆砌额外 SEO 脚手架。
- 严禁从任何真实博物馆网站或馆藏数据库抄袭代码、文案、图像或字体。

---
— Prompt by VibeFather · https://vibefather.ai/t/museum-exhibition-website · CC BY-NC 4.0（非商业用途；商业使用需获得 VibeFather Pro 授权）· 申请移除：https://vibefather.ai/takedown
