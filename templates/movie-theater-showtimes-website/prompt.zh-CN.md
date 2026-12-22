> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 电影院排片网站

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
为一家虚构的独立影院打造双页网站：灯泡环绕的门头灯箱首屏、六部热映影片及纯代码绘制的抽象几何海报、按星期切换的排片表、带手绘影厅选座图的影片详情页、三档会员方案与到访指南页脚——整体采用丝绒红与深黑配色，所有视觉元素均由代码绘制。

- 目标受众：查看今晚场次的社区影迷、在 19:00 与 21:30 场次间纠结的影协常客，以及挑选日场的亲子家庭。
- 核心目标：带访客从「今晚演什么」顺畅走到「我就选这几个座」：浏览片单、选择星期与场次、体验影厅选座，并顺便了解会员权益。
- 语气风格：温暖且略带剧场感，像一位深受喜爱的老检票员：灯箱标语精炼，节目单介绍走心，没有刻板的商业套话。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：motion (MIT)、lucide-react (ISC)、@fontsource/bungee (MIT)、@fontsource/karla (MIT)、@fontsource/courier-prime (MIT)
- 构建：`npm run build` → 在 `dist/` 生成静态文件。无后端、无服务端代码、无外部 API。
- 工程配置：
  - vite.config.ts：设置 base './'，build.sourcemap false，切勿将 src/ 中的任何文件复制到 dist/。
  - tailwind.config.js：扩展色彩 house #150A0E、velvet #5E1520、ticket #C13A47、cream #F2E7CE、bulb #FFD98A、dim #6B5335、line #3A1B22；设置 fontFamily display 'Bungee'、body 'Karla'、mono 'Courier Prime'。
  - 全部文案、影片信息、海报构图、排片规律、已占座位分布和会员方案均以强类型对象存于 src/content.ts；组件绝不硬编码文案。
  - 灯箱边框：src/components/Marquee.tsx 在招牌上下渲染两排水平灯泡点（每排 18 颗，10px 圆形，等距排列）；每颗灯泡通过 src/index.css 中的 CSS keyframes 在 2.6s 周期内以 120ms 交错在 bulb 与 dim 之间明暗交替。
  - 胶片颗粒：使用固定定位的全页遮罩 div，采用内联 SVG feTurbulence data-URI（5% 不透明度，pointer-events none，永不做动画）。
  - 预留座位状态持久化到 localStorage 的 [BRAND_SLUG]-hold 键下，其中 [BRAND_SLUG] 为 [BRAND] 转小写并以连字符连接的结果。

## 变量
- [BRAND] — 影院名称（默认：「红灯笼影院」）。用于灯箱主标题、页眉、页脚以及经由 [BRAND_SLUG] 生成的 localStorage 键名。
- [CITY] — 所在城镇（默认：「老磨坊镇」）。用于地址与交通指引文案。
- [TICKET_PRICE] — 票价（默认：「¥55」）。标准成人票价，用于选座图总价计算。
- [DISCOUNT_DAY] — 特惠日（默认：「周二」）。用于排片表下方的特惠横幅。
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」链接至 https://vibefather.ai/t/movie-theater-showtimes-website（默认：是；删除此行即可移除）

「页面与区块」中的文案按默认值编写。如果你的变量值不同，请按相同长度、语气和结构重写每一处标题、段落、标签和图片描述。布局、色彩、字体与动效保持不变。
请将所有文案、图片路径和链接集中保存在同一个内容文件中（例如 `src/content.ts`），按区块组织键名，便于日后不改动组件即可替换内容。

## 设计规范
### 色彩
- 暗厅黑 house `#150A0E` — 页面底色，带梅子调的近黑色
- 丝绒红 velvet `#5E1520` — 幕布、灯箱招牌底板、会员面板
- 影票红 ticket `#C13A47` — 主按钮、当前星期芯片、悬停链接
- 奶油白 cream `#F2E7CE` — 节目单正文、深底标题
- 暖灯黄 bulb `#FFD98A` — 点亮的灯箱灯泡、已选座位、高亮提示
- 暗铜棕 dim `#6B5335` — 熄灭态灯泡、招牌边框、安静细线
- 暗红线 line `#3A1B22` — 细分隔线、卡片边框

### 排版
- 展示字体 / 灯箱与影片片名：Bungee (OFL)，字重 400
- 正文字体 / 节目单说明：Karla (OFL)，字重 400/500/700
- 等宽字体 / 场次时间、座号、票价合计：Courier Prime (OFL)，字重 400/700

### 布局与动效
- 间距：区块上下内边距桌面端 py-24 / 移动端 py-16；容器 max-w-[1160px] px-6；海报网格间距 gap-8；卡片内边距 p-5 至 p-8。
- 圆角：海报与面板为 rounded-md (6px)；会员卡片为 rounded-xl；星期芯片与场次胶囊为 rounded-full。
- 动效：灯箱灯泡柔和闪烁：每颗圆点在 2.6s 内以 120ms 沿边框交错在 bulb 与 dim 间切换；仅变化不透明度（1 至 0.45），不缩放、不频闪。
- 动效：灯箱下方的热映走马灯以 40s 循环向左滚动片名（使用 CSS translateX 关键帧配合重复一份内容实现无缝衔接）。
- 动效：滚动显现：各区块在 400ms 内淡入并上浮 20px，交错 60ms（Motion whileInView，仅触发一次）。
- 动效：座位交互：悬停抬升 2px，按压缩放至 0.9，选中在 150ms 内填充为 bulb 色并实时重算总价。
- 动效：胶片颗粒静止保持 5% 不透明度且永不动效；悬停影片卡片时边框升亮为 dim 色，海报在 300ms 内缩放至 1.02。
- 动效：遵循 prefers-reduced-motion：灯泡定格为 70% 点亮的静态样式，走马灯停止并改为自动换行的静态行，入场动画即时显示；选座仍正常切换状态但不做位移缩放。
- 图像风格：完全不使用实拍照片。全部视觉由代码绘制：丝绒幕布渐变（多层 linear-gradient 叠加柔和褶皱阴影）、聚光灯光锥（低不透明度圆锥渐变）、灯泡点阵灯箱边框、六张几何 SVG 电影海报、影厅选座图与银幕弧线，以及统一整页质感的 5% 胶片颗粒遮罩。

## 页面与区块
### [BRAND] — 正在热映（`index.html`）
1. **站点导航栏** — 60px 纤细页眉，house 底 cream 字，底部 1px line 细线。左侧：[BRAND] 字标（Bungee 16px cream）。中间导航：正在热映、今日排片、影院会员、到访指南——Karla 500 14px cream/70，悬停变 cream。右侧：胶囊主按钮「今晚场次」（ticket 填充、cream 文字）→ #showtimes。移动端：导航折叠为 lucide 菜单按钮，点击展开全宽抽屉纵向排列同等链接。
   布局：内部容器 max-w-[1160px]；页眉在灯箱首屏上默认透明，滚动超过 60px 后浮现 house 底色。
   动效：底色在 300ms 内淡入；移动抽屉以 250ms 向下展开。
2. **灯箱首屏** — 分层丝绒质感全视口首屏：house 背景；顶部横贯宽幅丝绒幕布，由三层重叠的 linear-gradient 垂幔与柔和褶皱阴影渐隐融入 house；两束聚光灯光锥自左上与右上角射下（8% cream 圆锥渐变，mix-blend-mode screen，静止不动）。居中灯箱招牌：rounded-[24px] 的 velvet 底板配 4px dim 边框，上下各镶一排 18 颗灯泡。招牌内：[BRAND] 以 Bungee clamp(44px, 8vw, 96px) cream 紧行高居中呈现；副行 Karla 500 16px cream/80：「正在热映 · 六部影片 · 三个影厅」；两个按钮：「查看排片」（ticket 胶囊、cream 字）→ #showtimes 与「加入会员」（cream 描边胶囊）→ #membership。招牌下方一行 Courier Prime 13px bulb 字样：「首场开映前 30 分钟开门入场」。
   布局：min-h-[92vh]，纵向居中 flex；招牌宽 max-w-[880px] w-[92%] py-12 px-8；开门提示位于招牌下方 24px 处。
   动效：灯泡交错微闪；页面加载时招牌从 0.97 缓动放大至 1（500ms），标题字符按 30ms 交错淡入；聚光灯保持静止。
3. **热映走马灯** — 夹在两条细线间的全宽条带（velvet/60 底、dim 边框），以 Courier Prime 14px cream 滚动展示以菱形符号分隔的片名：「午夜果园 ◆ 致慰藉的信号 ◆ 费特巷之狐 ◆ 铁幕摇篮曲 ◆ 玛丽戈尔德姨妈的双翼机 ◆ 片场蜜月 ◆ 」——内容复制一份形成 40s 无缝循环。
   布局：高 h-12，单行排布，overflow hidden，whitespace nowrap。
   动效：40s linear infinite 的 translateX 循环；在减少动态效果模式下转为自动换行的静态片名行。
4. **正在热映 — 海报网格** — H2（Bungee 36px cream）：「正在热映」。六张影片卡片网格；每张卡片含：2:3 SVG 海报、片名（Bungee 20px cream）、元信息行（Courier Prime 12px cream/70）、指向 ./film.html?film=<slug> 的「影片详情 →」链接（Karla 500 bulb）。六部影片的一句话简介与内联 SVG 海报构图（viewBox 300x450，平涂色块，每张采用两主色加一点缀色，无文字、无数字、无渐变）：《午夜果园》（Midnight Orchard）— 悬疑 · 104 分钟 · PG — slug midnight-orchard — 简介「有什么东西正在暗夜里一圈一圈偷走果子。」— 海报：底色 #0E1F16，右上一轮淡白满月圆，六根深色竖直树干条，中下方一枚黄铜圆点 #C9A227。《致慰藉的信号》（Signal to Solace）— 科幻 · 131 分钟 · PG — signal-to-solace — 「灯塔守望员回应了一段本不该存在的电波。」— 底色 #101B33，自左下圆点发散的三道同心 cream 弧线，右上一枚漂浮小菱形。《费特巷之狐》（The Fox of Fetter Lane）— 动画家庭 · 88 分钟 · G — fox-of-fetter-lane — 「一只爱逛集市的狐狸，沿着长街与街坊互通有无。」— 底色 #C25B2E，左上 cream 新月，三片黑色落叶剪影，右下 cream 卷尾曲线。《铁幕摇篮曲》（Iron Lullaby）— 黑色电影 · 117 分钟 · PG-13 — iron-lullaby — 「接完最后一单夜车，整座城市已悄然易主。」— 底色 #14161A，四十条 cream/25 纤细竖雨线，一枚琥珀色街灯点与小光锥。《玛丽戈尔德姨妈的双翼机》（Aunt Marigold's Aeroplane）— 冒险喜剧 · 116 分钟 · G — aunt-marigolds-aeroplane — 「退休飞行员与侄孙女用谷仓零件拼出一架双翼机。」— 天空底色 #F3E3C2，由两个三角形和圆形螺旋桨拼成的红色双翼机，外加一条虚线筋斗航迹。《片场蜜月》（Backlot Honeymoon）— 神经喜剧爱情 · 91 分钟 · PG — backlot-honeymoon — 「两位死对头宣传员被迫筹办一场双方都不想要的婚礼。」— 底色 #E9C8C8，一枚大号 cream 圆，一条红色斜向丝带，角落三颗灯泡圆点。
   布局：grid md:grid-cols-2 lg:grid-cols-3 gap-8；海报 w-full aspect-[2/3] rounded-md 配 line 边框；卡片内边距 p-5。
   动效：卡片以 60ms 交错淡入上浮；悬停卡片时海报在 300ms 内缩放至 1.02。
5. **按日排片** — H2「排片表」。星期芯片 MON–SUN（或周一至周日，Courier Prime 13px，默认激活 FRI，激活态为 ticket 填充）。影片按行排列：片名（Karla 700 18px cream）加类型标签（Courier Prime 12px cream/60），右侧为时间胶囊，链接至 ./film.html?film=<slug>&day=Fri&time=19:00——胶囊为 Courier Prime 13px cream、1px cream/30 边框、悬停变 ticket 边框。content.ts 中的示例排片规律：《午夜果园》16:15 / 19:00 / 21:30；《致慰藉的信号》13:45 / 17:15 / 20:30（周六日加映 23:00）；《费特巷之狐》11:00 / 14:00（仅限周末）；《铁幕摇篮曲》18:00 / 20:45；《玛丽戈尔德姨妈的双翼机》10:30 / 13:15 / 16:00；《片场蜜月》15:00 / 17:45 / 20:15。H2 下方横幅（Karla 14px cream/70）：「特惠 [DISCOUNT_DAY]：17:00 前所有场次现场购票一律特惠。」脚注（Courier Prime 12px cream/50）：「示例排片周——场次按固定星期规律展示，非实时日历。」
   布局：影片按行排列并由细线分隔；桌面端每行 grid-cols-[280px_1fr]，移动端堆叠；时间胶囊自动换行。
   动效：切换星期时各行交叉淡入淡出（200ms）；激活芯片填充为 ticket 色。
6. **会员方案** — H2「影院会员」。三档方案置于带 dim 边框的 velvet 面板上：日场会员 ¥45 / 月（示例 $9 / month）——「每月 1 张电影票 · 含特惠 [DISCOUNT_DAY] 礼遇 · 免选座服务费。」；双连场会员 ¥85 / 月（示例 $17 / month），顶部带 Courier Prime 11px bulb 标签「最多人选」——「每月 2 张电影票 · 每季 1 张亲友赠票 · 爆米花免费续杯。」；年度通票 ¥749 / 年（示例 $149 / year）——「全年普通场不限次观影 · 4 次超前点映邀请 · 大堂影迷墙留名。」网格下方提示（Karla 13px cream/60）：「会员方案仅供展示——本演示不包含注册或支付流程。」
   布局：grid md:grid-cols-3 gap-6；中间卡片上抬 4px；价格采用 Bungee 32px cream。
   动效：卡片交错淡入上浮；其余保持静止。
7. **到访指南与页脚** — 到访区块「找到我们」：地址「[CITY] 灯箱巷 14 号」及「夜班 12 路公交停靠喷泉广场，步行两分钟即达。」；营业时间表（Courier Prime 13px cream/80）：周一至周四 15:00–23:00、周五 13:00–24:00、周六至周日 10:30–24:00，附注「首场开映前 30 分钟开门。」；影厅须知（Karla 14px cream/70）：「一号厅设 96 座，二号厅与三号厅各 48 座。卖品部仅支持无现金支付。」页脚：字标、导航复现、小字（Courier Prime 12px cream/50）「本页展示的影片、排片与座位均为虚构示例内容。」并附可选 [CREDIT]。
   布局：grid md:grid-cols-3 gap-10；页脚 py-10，顶部 1px line 细线。
   动效：仅淡入上浮；胶片颗粒遮罩覆盖延伸至页脚。

### [BRAND] — 影片介绍与选座（`film.html`）
1. **影片头部** — 返回链接「← 全部影片」指向 ./index.html#now-showing（Karla 500 cream/70）。双栏布局：左侧为与网格完全一致的影片 SVG 海报（w-full max-w-[380px] rounded-md 配 line 边框）；右侧为片名（Bungee clamp(36px, 5vw, 64px) cream）、元信息行（Courier Prime 13px cream/70「类型 · 片长 · 分级」），以及两段式节目单介绍（Karla 15px cream/85）。六部影片的节目单均存于 content.ts——《午夜果园》：「末班车离去后，看林人沿着果园行间巡夜。有什么东西正在黑夜里，一圈圈精准地偷走果实。」/「在单一片果园连拍十九个夜晚，配乐由磁带循环与弓拉锯琴完成。」《致慰藉的信号》：「灯塔守望员收到一段不该存在的信号，密码竟是她童年半忘的暗语。」/「片中每一束灯塔光柱均为实景搭建实拍。」《费特巷之狐》：「一只总爱逛早市的狐狸，与心软的面包师在一条长街上彼此照应。」/「每秒十二帧手工勾线，几乎能闻到刚出炉的面包香。」《铁幕摇篮曲》：「夜班司机拉完收车前最后一单，发觉整座城市已无声换了主人。」/「雨幕、霓虹与铜管乐；阴影替人物说完了所有台词。」《玛丽戈尔德姨妈的双翼机》：「退休女飞行员和侄孙女用谷仓旧件与借来的午后，亲手复原一架双翼机。」/「一部轻盈落地的喜剧；片中的空中翻筋斗全是真飞。」《片场蜜月》：「两位针锋相对的片场宣传员，被迫为一个早已解散的制片厂操办一场谁也不情愿的婚礼。」/「神经喜剧的节奏，日场电影的暖意；爱情从道具间悄悄发芽。」当 ?film= 缺失或未知时，默认展示第一部影片（midnight-orchard）并预选 FRI 19:00——绝不出现空白或未找到状态。
   布局：grid md:grid-cols-[380px_1fr] gap-10；py-16。
   动效：片名与海报在 400ms 内淡入上浮。
2. **场次选择与选座图** — 场次栏：星期芯片 MON–SUN 与当前影片对应的时间胶囊（沿用 index.html 的示例规律）；切换后实时更新选座图上方标题（Courier Prime 13px bulb）：「一号厅 · 周五 · 19:00」（由所选星期与时间拼成）。手绘选座图：顶部是一道浅弧银幕条（宽 70%，border-radius 50% 50% 0 0，cream/25 填充），下方标 Courier Prime 11px cream/60「银幕」；下方为 A–H 共八排、每排十二座——每座为 34px 圆角方块（rounded-[8px]），第 6 座后留 28px 过道空隙——左右两侧标注 Courier Prime 12px cream/50 排号。座位三态：可选（1px cream/40 边框、透明填充）、已售（cream/15 填充、禁用、cursor-not-allowed）、已选（bulb 填充、house 文字）。已售座位按 content.ts 中固定示例分布，每次访问一致：D–F 排 4–9 号，以及零散座 A2、A3、B7、B8、C5、G10、H2。选座图下方展示三态图例。右上对齐票数与总价（Courier Prime 14px cream）：「已选 3 座 · 总计计算值」，金额按「座位数 × [TICKET_PRICE]」计算。点击「暂留座位」（ticket 填充）后，行内展开带 lucide 勾选图标的确认面板：「已在当前设备暂留——本页为本地演示，未产生真实订票或扣款。」暂留记录保存在 [BRAND_SLUG]-hold。选座图下方附注（Karla 13px cream/60）：「H 排两侧端座为无障碍通道座位；进场时可随时联系检票员协助。」
   布局：场次栏（芯片与胶囊自动换行）位于选座图上方；选座图居中 max-w-[640px]；座位间距 gap-1.5；合计与暂留按钮右对齐置于选座图上方。
   动效：悬停座位抬升 2px，按压缩放至 0.9；选中 150ms 填色；切换星期或场次时重置选择并以 200ms 交叉淡入淡出。
3. **影片页页脚** — 纤细页脚：返回链接「← 全部影片」指向 ./index.html、[BRAND] 字标、小字（Courier Prime 12px cream/50）「选座图为本地演示——不涉及真实购票。」并附可选 [CREDIT]。
   布局：py-10，顶部 line 细线，内部容器 max-w-[1160px]。
   动效：除页面颗粒遮罩外无其他动效。

## 素材
- image：不使用任何照片或外部下载图片。全部视觉元素均由代码绘制：六张内联 SVG 色块构图电影海报（具体几何构造详见「正在热映」区块）、丝绒幕布渐变、聚光灯光锥、灯泡点阵灯箱边框、热映走马灯、影厅选座图与银幕弧线。唯一近似位图的元素为 5% 不透明度的内联 SVG feTurbulence 胶片颗粒 data-URI。
- icon：lucide-react npm 包 (ISC)：menu、x、ticket、clock、armchair、arrowLeft、check。不引入其他图标库，不使用任何品牌 Logo。
- font：Fontsource 字体包 (MIT)：@fontsource/bungee 400；@fontsource/karla 400/500/700；@fontsource/courier-prime 400/700。在 main.tsx 中导入；严禁外部字体 CDN 链接。

## 禁忌事项
- 不得出现真实影院、真实电影、制片厂、发行商或片名——所有影片、排片与票价均为虚构示例内容。
- 海报必须是代码绘制的抽象几何图形：不使用照片、真实电影美术，且海报 SVG 内部不得出现任何可读字母或数字；所有文字排版仅存在于海报外的 HTML 中。
- 排片遵循固定星期规律；不得根据真实系统时间推算日期或场次，不使用基于 JavaScript Date 的逻辑；页面须明确标注场次为示例。
- 无订票后端或支付功能：选座器仅作为本地演示写入 localStorage，并在暂留面板和页脚诚实说明。
- 不使用人物照片，也不使用任何照片——全部视觉均为 SVG 或 CSS。
- 全部资源自托管（Fontsource 字体、内联 SVG 图形）；不使用 CDN script 或 link 标签、Google Fonts 或任何统计分析。
- Vite 设置 base './' 并使用相对路径；站内链接指向明确文件名（./index.html、./film.html），绝不指向裸目录；访问 film.html 若缺少有效 ?film= 参数则展示第一部影片，绝不报错。
- 生产构建代码压缩、无 source map，dist/ 总大小低于 20 MB。
- 遵循 prefers-reduced-motion：灯泡定格为 70% 点亮静态样式，走马灯暂停为自动换行的静态行，入场即时显现；选座保持可用但不做变换动画。
- 灯泡仅柔和微闪（仅不透明度变化，周期 2.6s，禁止频闪）；胶片颗粒保持 5% 静止且永不做动画。
- 除包含 [BRAND] 的纯 `<title>` 和 favicon 外不堆砌额外 SEO 脚手架。
- 不得照搬任何真实影院网站、电影海报或影视物料的代码、文案、字体设计或美术素材。

---
— Prompt by VibeFather · https://vibefather.ai/t/movie-theater-showtimes-website · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
