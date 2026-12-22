> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 眼镜店网站

严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值，其余内容保持不变。

## 简介
为 [BRAND] 打造一座明亮极简的独立眼镜工作室官网——坐落于 [CITY]，精选六款小批量手工镜架设计。主页面包含首屏微距摄影、实时筛选镜架陈列网格与验光预约；通过查询参数路由的商品详情页则呈现配色色板、镜片选项与实时更新的价格。在暖米白纸感底色之上，仅用一抹醒目强调色点亮全站视觉焦点。

- 目标受众：[CITY] 注重设计感的戴镜人士，希望找到贴合脸型的镜架；以及日程紧凑的本地顾客，想在线快速预约二十分钟验光服务。
- 核心目标：引导访客从随意浏览走向心仪清单：通过筛选器或脸型小测试找到适合的镜架，打开商品页挑选配色与镜片，并在本地保存一次验光预约。
- 语气风格：时尚杂志编辑般的从容淡定：短句笃定，不用感叹号，明码标价毫不拐弯。店主深知自己的审美主张，一口气娓娓道来。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react + react-dom 18 (MIT)、motion (motion.dev) 11 (MIT)、lucide-react (ISC)、@fontsource/space-grotesk、@fontsource/karla (OFL)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 使用 npm create vite@latest 的 react-ts 模板初始化项目。在项目根目录设置两个真实 HTML 页面：index.html（入口 src/main.tsx）与 frame.html（入口 src/frame.tsx），各自的 script 标签指向对应入口文件。
  - vite.config.ts：设置 base 为 './'，plugins 为 [react()]，build 为 { outDir 'dist', sourcemap false, assetsInlineLimit 0, rollupOptions.input { main: 'index.html', frame: 'frame.html' } }。严禁将 src/ 复制进 dist/。
  - 通过 PostCSS 配置 Tailwind 3.4，content 设为 ['./index.html', './frame.html', './src/**/*.{ts,tsx}']。theme.extend.colors 映射 paper、paperDeep、ink、graphite、accent、accentDeep、rule——当 [ACCENT] 为 persimmon 时 accent 解析为 `#E8582D`，当 [ACCENT] 为 cobalt 时解析为 `#2749C6`（详见 src/lib/theme.ts），accentDeep 则分别对应 `#C24420` 与 `#1D3BA6`。
  - src/fonts.ts 引入 @fontsource/space-grotesk/500.css、700.css 与 @fontsource/karla/400.css、700.css。在两个页面入口文件中都引入 fonts.ts。
  - 全局样式 src/index.css：body 背景采用纸白色并叠加极细微的纸张肌理（2% 不透明度的内联 SVG feTurbulence data-URI）；选中文字为纸白底墨黑字；focus-visible 轮廓为 2px 强调色。
  - src/content.ts 集中存放全部文案与数据：frames 数组（包含 slug、名称、框型——round、rectangular、cat-eye、wire、square、oval 之一、配色名、适配脸宽 narrow/medium/wide、价格、图片路径、alt、可选配色列表、镜片说明）、quizSteps、quizResult 映射、dayChips、slots、examFee、地址、营业时间。变量变更时均在此文件中同步改写文案。
  - src/lib/brand.ts：由 [BRAND] 生成 brandSlug（转小写，非字母数字字符替换为连字符）；localStorage 键名为 `${brandSlug}:tryon`（保存试戴镜架 slug 数组）与 `${brandSlug}:exam`（保存 { day, slot }）。
  - src/frame.tsx 读取 new URLSearchParams(location.search).get('id')；若 slug 未知或缺失，默认渲染 content.ts 中的第一款镜架——绝不出现空白页或 404 状态。
  - src/components/ 目录下的组件：Header.tsx、Reveal.tsx（Motion whileInView，淡入并上浮 20px，300ms，错峰 60ms）、FrameCard.tsx、FilterBar.tsx、Quiz.tsx、ExamBooking.tsx、Footer.tsx；商品详情页组件 Swatches.tsx、LensPicker.tsx、SpecTable.tsx。
  - public/favicon.svg：64px 代码绘制的圆形眼镜图标，强调色描边配纸白底色。构建前将「素材」中的六张照片下载至 public/images/；在项目根目录编写 ASSETS.md。
  - dist/ 包含 index.html、frame.html、带哈希的 JS/CSS、woff2 字体、favicon.svg 与六张 webp 图像，总大小控制在 20 MB 以内。

## 变量
- [BRAND] — 眼镜店名称（默认："桤木与鸢尾"）。虚构独立眼镜工作室名称，用于字标、页面标题、brandSlug（localStorage 键名）及全站每一处品牌提及。绝不使用真实眼镜品牌。
- [CITY] — 所在城市（默认："纽约州哈德逊"）。工作室所在城市，出现在首屏眉标、验光区块与页脚地址中。可使用真实城市名。
- [ACCENT] — 强调色（默认："persimmon"）。全站唯一亮色强调。persimmon 对应 `#E8582D`，cobalt 对应 `#2749C6`；其余暖米白纸感色板保持不变。
- [EXAM_FEE] — 验光费用（默认："$65"）。二十分钟验光服务的价格字符串，展示于验光预约区块及商品页配镜说明中。
- [CREDIT] — 在页脚保留一个小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/eyewear-store-website（默认：开启；删除此行即可移除）

下方「页面与区块」中的文案均按默认值撰写。如果你使用了不同的变量值，请同步重写所有标题、段落、标签与图片说明——保持相同篇幅、语气与结构。布局、色彩、字体与动效保持原样。
将所有文案、图片路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），按区块分组键值，方便日后无需改动组件即可替换内容。

## 设计规范
### 色彩
- 纸白 `#F5F1E8` — 全站页面底色——带一缕细腻纹理的暖米白色。
- 深纸白 `#EDE7DA` — 卡片、测试面板、筛选标签与页脚区块底色。
- 墨黑 `#211F1B` — 主文字：标题、价格、纸白底按钮、镜架卡片悬停边框。
- 石墨灰 `#6B665D` — 次要文字：眉标、图注、未选标签、规格标签。
- 强调色（柿红） `#E8582D` — 当 [ACCENT]=persimmon 时的唯一鲜明强调色：主行动按钮填充、测试进度条、选中色板圆环、筛选激活态与链接。
- 深强调色（柿红） `#C24420` — 柿红强调色的悬停与按压态。
- 强调色（钴蓝） `#2749C6` — 当 [ACCENT]=cobalt 时的强调色——用于完全相同的位置。
- 深强调色（钴蓝） `#1D3BA6` — 钴蓝强调色的悬停与按压态。
- 细线灰 `#DCD4C5` — 1px 细分割线：网格分隔、规格表行线、标签边框。

### 字体排版
- 展示标题 — 字标、H1、H2、镜架名、价格。采用 Space Grotesk；标题句首大写且紧缩 -0.01em 字距，眉标与标签全大写配 0.18em 字距：Space Grotesk (OFL)，字重 500/700
- 正文字体 — 段落文案、测试选项、按钮（13px 大写配 0.1em 字距）、图注：Karla (OFL)，字重 400/700

### 布局与动效
- 间距：通透的画册编辑感：桌面端区块节奏 120px（移动端 72px），容器宽 1240px，内边距 32px。网格间距 24px；商品详情页采用 7/5 分栏配 64px 栏间距。
- 圆角：柔和而考究：卡片与测试面板 14px，标签芯片与按钮 999px，输入框与图片 4px。
- 动效：利落不拖沓：入场显现淡入并上浮 20px，耗时 300ms，错峰 60ms——一拍落定。
- 动效：筛选时通过 Motion layout 动画以 280ms 平滑重排网格，卡片滑移归位而非生硬跳变。
- 动效：切换配色与镜片时，商品图后方的纸色调底衬以 240ms 交叉淡变，价格数字以 200ms 纵向微移滚动更新。
- 动效：测试步骤水平滑动 24px（260ms），上方进度条以强调色逐段填满。
- 动效：prefers-reduced-motion：以上全部动画均切换为瞬时状态变更。
- 图像风格：同一次纸面棚拍系列：每张照片均是一副原创设计、无任何熟知品牌轮廓的镜架，静置于柔和定向自然光下的暖米白肌理纸面上，拖出轻柔修长的投影。微距质感，留白充裕，无人物、无可辨识文字、无 Logo。

## 页面与区块
### [BRAND] — 镜架陈列、选框测试与验光预约（`index.html`）
1. **页眉** — 纸白底粘性页眉，滚动超过 16px 后显现 1px 细线灰底边。左侧：Space Grotesk 700 18px 大写 0.18em 字距的墨黑字标 [BRAND]，后随一枚 6px 圆形强调色圆点——全站唯一的装饰元素。中部导航（桌面端）：「全部镜架」「选框测试」「预约验光」——Karla 13px 大写 0.1em 字距，150ms 内由石墨灰过渡为墨黑，点击滚动至对应锚点。右侧：「试戴清单」文字链接配 Bookmark 图标，并实时显示从 localStorage 读取的已收藏镜架数量。移动端：字标加两条 1.5px 墨黑横线组成的菜单按钮，点击展开全屏纸白遮罩，内部锚点采用 Space Grotesk 24px。
   布局：单行布局，1240px 容器，上下内边距 18px；移动遮罩内左对齐居中堆叠。
   动效：底边细线随滚动淡入；遮罩在 200ms 内淡入并上浮 12px。
2. **首屏** — 分栏首屏：右侧 7 列铺放 hero-lune-macro.webp，右缘贴边延伸至视口尽头（仅左侧两角设 4px 圆角）；左侧 5 列垂直居中承载文案区。眉标「[BRAND] — 手工精修镜架 — [CITY]」，Karla 12px 大写 0.24em 石墨灰。H1 采用 Space Grotesk 700，clamp(44px, 6vw, 76px)，墨黑，字距 -0.01em：「看清世界，戴出锋芒。」副标题 Karla 16px 石墨灰，最大宽度 42ch：「六款小批量框型，均在我们 [CITY] 工坊手工裁切与调校。二十分钟验光 [EXAM_FEE]，镜架 $165 起。」两枚纵向叠放的行动按钮，间距 12px：「浏览镜架」（强调色填充，纸白文字，999px 圆角，Karla 大写 13px）与「找到适合我的框型 — 2 分钟」（幽灵按钮，1px 墨黑边框）。按钮下方附一行 13px 石墨灰轻语：「镜架终身免费调校。」
   布局：5/7 分栏；桌面端右侧图片出血贴边。移动端：图片置顶 4:3，下方文案区 24px 内边距。
   动效：文案元素（眉标、H1、副标题、按钮）各自 300ms、间隔 60ms 错峰入场；照片加载后由 1.02 缩放回落至 1.0，耗时 600ms，仅播一次。
3. **选框小测试** — 铺于深纸白底上的单一面板，14px 圆角，id='find'。左侧栏：眉标「选框指南」、H2「三个问题，一副对的眼镜。」，下方一行石墨灰小字：「凭直觉作答——除了镜子没人看见。」右侧：每次呈现一步，共三步。第 1 步「你的脸型偏哪种？」——四张带 lucide 图标的选项卡：Circle「鹅蛋脸」、Circle「圆脸」、Square「方脸」、Heart「心形脸」。第 2 步「想要多醒目的存在感？」——「鲜明醒目」（Sparkles 图标）、「低调克制」（Minus）、「纤细金属」（Glasses）。第 3 步「偏爱什么材质？」——「板材」「金属」「混合材质」纯文字卡片。选项上方设三段式强调色进度条；「上一步」与「下一步」为 Karla 大写文字按钮。确定性匹配规则：鹅蛋脸+鲜明醒目+板材 -> Vesper；鹅蛋脸+低调克制+金属 -> Ansel；圆脸+鲜明醒目+板材 -> Lune；圆脸+低调克制+混合材质 -> Wren；方脸+任意+板材 -> Beaumont；方脸+纤细金属+金属 -> Ansel；心形脸+鲜明醒目 -> Vesper；心形脸+低调克制+板材 -> Marrow（按以上顺序命中首条规则即生效）。结果页展示：推荐镜架摄影图、Space Grotesk 24px 标题「为你推荐：{镜架名}」、来自 content.ts 的推荐理由（例如「圆脸能稳稳驾驭几何感板材——Lune 恰到好处地平衡轮廓，却不显喧哗。」）、价格，以及两个操作链接：「查看这款镜架」跳转 ./frame.html?id=the-lune，以及「重新测试」。
   布局：面板内 5/7 分栏，32px 内边距，999px 圆角选项卡呈 3 列排布。
   动效：步骤间水平滑动 24px（260ms）；进度段以强调色填充；结果卡由 0.96 缩放弹出，耗时 280ms。减弱动效下直接切换。
4. **镜架陈列网格** — id='frames'。眉标「镜架抽屉」、H2「六种框型，为你而调。」下方设置随滚动吸顶于页眉之下的筛选栏：三组芯片——框型（全部、圆形、矩形、猫眼、细框、方形、椭圆）、色系（不限、玳瑁、透晶、墨黑、淡金、岩灰、蜜糖）、脸宽适配（不限、偏窄、标准、偏宽）——999px Karla 13px 纸白底细线灰边框；选中态转为墨黑字配 2px 强调色边框。六款镜架精确数据：The Lune —— 圆形、玳瑁、偏窄、$185；Vesper —— 猫眼、透晶、偏窄、$240；Marrow —— 矩形、墨黑、标准、$195；Ansel —— 细框（圆）、淡金、标准、$165；Beaumont —— 方形、岩灰、偏宽、$265；Wren —— 椭圆、蜜糖、偏窄、$175。每张卡片包含：4:3 纸面摄影图、Space Grotesk 18px 镜架名、色系圆点、12px 大写石墨灰框型与脸宽标签、Space Grotesk 16px 价格，以及指向 ./frame.html?id=the-lune 及对应 slug 的「查看详情」链接。筛选后隐藏不匹配卡片并显示计数行「当前展示 2 / 6 款镜架」；只要有任意筛选激活即显示「清除筛选」。网格下方附一行低调石墨灰小字：「本月抽屉里还有两款精钢飞行员框，仅限到店试戴调校——进店可直接询问工作台。」
   布局：3 列网格（平板 2 列，移动 1 列），间距 24px，卡片采用深纸白底、14px 圆角、20px 内边距。
   动效：筛选变化时卡片以 280ms Motion layout 动画平滑滑移；计数行交叉淡变；滚动显现时卡片 300ms、错峰 60ms。
5. **预约验光** — id='exam'。深纸白底双列布局：左侧文案——眉标「专业验光」、H2「二十分钟，无需散瞳。」、Karla 15px 石墨灰正文「由驻店验光师提供完整视力检测，费用 [EXAM_FEE]，周二至周六开放。请携带你目前佩戴的眼镜，离开时带走一份清晰易读的配镜处方。」以及诚实提示「演示站点——你的选择仅保存在当前设备中。」右侧预约卡：星期芯片 周二 / 周三 / 周四 / 周五 / 周六（999px，Space Grotesk 13px）、五个示例时段 09:20、10:00、11:40、14:20、15:00 描边按钮，以及汇总行「周四 — 10:00 — [EXAM_FEE]」。点击按钮「暂留此时段」将 { day, slot } 存入 localStorage（键名 `${brandSlug}:exam`），并切换为确认态：Check 图标、「已在当前设备暂留」、「未向外部提交或预约，请致电门店最终确认。」，以及「修改时段」链接以回填表单。
   布局：5/7 分栏，卡片为纸白底配细线灰边框，14px 圆角，28px 内边距；移动端垂直堆叠。
   动效：芯片按压缩放至 0.97；选中状态 180ms 交叉淡变；确认态 240ms 淡入。
6. **页脚** — 细线灰顶部分割线，下方纸白底三列：字标配强调色圆点；「[CITY] 沃伦街 118 号」（MapPin 图标）、「周二至周六 10:00–18:00」（Clock 图标）、「(518) 555-0148」（Phone 图标）；小号重复导航锚点。底部 12px 石墨灰说明行：「本模板中的所有镜架、配镜服务与价格均为虚构示例。」以及可选的 [CREDIT] 链接。
   布局：三列网格，移动端堆叠；区块上下内边距 64px。
   动效：无——页脚保持静止。

### [BRAND] — 镜架详情、配色、镜片与实时报价（`frame.html`）
1. **商品详情** — 从 URL 读取 ?id=；未知或缺失 id 时默认展示第一款镜架（The Lune）。7/5 分栏：左侧大图 4:3 圆角 4px，置于随当前选中配色平滑变换的纸色调底衬上（底衬色值存于 content.ts，例如 Lune 对应：玳瑁 `#EFE5D4`、烟灰 `#E9E9E6`、酒红 `#EFE2DE`）；图片下方配一行细巧图注「实拍于工作室肌理纸面——日光下各配色会略微偏暖。」右侧栏：大写石墨灰框型与脸宽眉标、Space Grotesk 700 36px 镜架名称、Space Grotesk 24px 实时价格行（如「$185」，选择加价镜片后更新为「$185 + $40 镜片」），以及来自 content.ts 的一句话简介（如 Lune：「温润安静的圆框——8mm 板材，手工抛光倒角。」）。下方为「配色」三枚色板圆点（按各款镜架配色列表渲染），选中圆点带强调色外环；「镜片」三张单选卡片——「标准平光/基础镜片，已含」、「防蓝光镜片，+$40」、「太阳染色镜片，+$55」——Karla 14px，选中卡带墨黑边框；按钮上实时汇总总价：「预约试戴 — $225」。点击后将该镜架 slug 写入 `${brandSlug}:tryon`，并出现带 Check 图标的行内提示：「已保存到当前设备的试戴清单。到店出示即可——试戴调校只需十分钟。」
   布局：7/5 分栏配 64px 栏间距；色板与镜片区间距 24px；移动端图片置顶、详情在下。
   动效：切换配色时底衬 240ms 交叉淡变；切换镜片时价格以 200ms 纵向位移滚动更新；保存提示 240ms 上滑 12px 显现。
2. **规格参数** — 细线灰分割线下方铺设静谧的参数表，两列排布，Karla 14px 石墨灰标签配墨黑数值：「镜架总宽 — 138 mm」「材质 — 手工浇注板材」「铰链 — 五齿铰链，钛合金螺丝」「重量 — 21 g」「制作 — [CITY] 工坊手工装配调校」。各款镜架的具体参数均来自 content.ts，务必真实可信、细节到位。末行附注：「到店调校，终身免费。」
   布局：760px 宽容器内的双列定义网格，行间以 1px 细线灰分隔。
   动效：滚动进入视口时单次显现，耗时 300ms。
3. **更多镜架** — 眉标「架上还有」与三款关联镜架（当前镜架之后的连续三个 slug，循环取模）以紧凑卡片展示：4:3 照片、名称、价格、指向 ./frame.html?id=… 的「查看详情」链接。
   布局：3 列网格，24px 间距，沿用主网格卡片样式。
   动效：滚动进入视口时 300ms 显现，错峰 60ms。

## 素材
- 图像：专为本模板制作的六张棚拍摄影图，可随模板再分发。构建前使用 curl -L -o 逐一下载至 public/images/：https://media.vibefather.ai/assets/57212378-e754-4b95-b1ec-8ecd032a6716/hero-lune-macro.webp -> public/images/hero-lune-macro.webp（首屏及 The Lune 卡片/商品图；alt「静置于柔光暖米白肌理纸面上的圆形玳瑁板材镜架」）；https://media.vibefather.ai/assets/57212378-e754-4b95-b1ec-8ecd032a6716/frame-vesper.webp -> public/images/frame-vesper.webp（Vesper；alt「暖纸面上的烟灰透晶猫眼镜架」）；https://media.vibefather.ai/assets/57212378-e754-4b95-b1ec-8ecd032a6716/frame-marrow.webp -> public/images/frame-marrow.webp（Marrow；alt「暖纸面上的哑光黑矩形镜架」）；https://media.vibefather.ai/assets/57212378-e754-4b95-b1ec-8ecd032a6716/frame-ansel.webp -> public/images/frame-ansel.webp（Ansel；alt「暖纸面上的纤细金色圆形金属镜架」）；https://media.vibefather.ai/assets/57212378-e754-4b95-b1ec-8ecd032a6716/frame-beaumont.webp -> public/images/frame-beaumont.webp（Beaumont；alt「暖纸面上的宽幅岩灰方形板材镜架」）；https://media.vibefather.ai/assets/57212378-e754-4b95-b1ec-8ecd032a6716/frame-wren.webp -> public/images/frame-wren.webp（Wren；alt「暖纸面上的小巧蜜糖色椭圆细框镜架」）。请在 ASSETS.md 中为每张图注明署名：'Generated by VibeFather with qwen-image-3.0-pro, redistributable with this template.'
- 图标：仅限使用 lucide-react：Glasses、Circle、Square、Heart、Sparkles、Minus、ArrowRight、ArrowLeft、Check、Bookmark、MapPin、Clock、Phone。描边宽度 1.75，尺寸 16-24px，颜色继承父级。站点图标为强调色代码绘制 SVG 圆形眼镜。不使用其他图标库。
- 字体：@fontsource/space-grotesk (500, 700) 与 @fontsource/karla (400, 700)，在 src/fonts.ts 中导入，由 Vite 将 woff2 文件打包进 dist/。严禁从 CDN 加载字体。

## 禁忌事项
- 无后端、无 API、无表单远程提交、无支付功能：试戴清单与验光暂留仅保存于 localStorage，且两处确认提示均需如实说明。
- 严禁出现真实眼镜品牌与可辨识的大牌经典框型轮廓：六款镜架均为虚构设计与虚构名称。
- 不作任何处方或医疗承诺：验光仅描述为演示性视力检测；文案绝不提供医疗诊断、承诺或超出预约试戴范围的建议。
- 摄影图片仅呈现纸面上的镜架——严禁出现模特面孔、手部、可读文字或 Logo。
- 不使用真实日历日期或实时时钟：星期芯片固定为周二至周六示例模式，时段固定为五个示例时刻。
- 价格均为虚构示例；不提及真实库存状态、医保报销或物流时效。
- 全面自托管资源：字体通过 Fontsource，图标通过 lucide-react，图片下载至 public/images/——无任何 CDN 标签、无统计脚本。
- 静态构建：代码压缩、无 source map、不将 src/ 放入 dist/，单条命令 npm run build，生成含真实 frame.html 的多页产物且 dist/ 控制在 20 MB 以内。
- 所有内部链接均指向明确文件（./index.html#frames、./frame.html?id=…），绝不指向裸目录。不带查询参数访问 frame.html 时须展示第一款镜架，绝不留空。
- 尊重 prefers-reduced-motion：所有交叉淡变、布局动画与滑动切换均改为瞬时完成。
- 在 1440×900 与 390×844 下零控制台报错；选框测试、筛选栏、配色切换与验光预约均支持纯键盘操作并呈现清晰的强调色焦点轮廓。
- 除包含 [BRAND] 的简明 title 外不做额外 SEO 堆砌；站内正文绝不提及 VibeFather 或任何真实品牌；全部文案集中存放在 src/content.ts 中。

---
— Prompt by VibeFather · https://vibefather.ai/t/eyewear-store-website · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
