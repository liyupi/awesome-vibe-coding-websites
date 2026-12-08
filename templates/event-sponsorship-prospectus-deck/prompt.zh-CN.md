> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 活动赞助招商说明书演示文稿

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简报
为 [EVENT_NAME] 打造的高对比度舞台粗野主义风格 11 页 16:9 开发者峰会赞助与参展商招商书，峰会于 [HOST_CITY] 举办，预计迎来 [ATTENDEE_COUNT] 位工程领袖与构建者。风格采用主舞台黑曜石色（#0B0C0E）、抬升碳黑（#14161A）、电光酸性荧光绿（#C8F93C）、纯舞台白（#F8FAFC），以及清晰 1px 边框（#272B33），搭配粗体 Space Grotesk + DM Sans + JetBrains Mono 舞台字体排印。流畅贯穿 11 张极具冲击力的 16:9 幻灯片：(01) 主舞台海报封面（[EVENT_NAME]、[HOST_CITY]、[ATTENDEE_COUNT]、Edition IV、零日历年）；(02) 峰会规模与构建者动能记分卡（4,800 位现场构建者、28,000 位直播观众、64% 员工/VP/创始人级别、往届 NPS 4.9/5）；(03) 观众资历与购买决策权分布 SVG；(04) 工程角色与行业技术栈分布；(05) 四大主舞台 Track 与动手实践 Workshop 实验室；(06) 标志性互动幻灯片 — 赞助层级与 SVG 展馆平面图 ROI 计算器（选择层级：Title Partner $65K / Keynote Sponsor $38K / Prime Expo Booth $22K / Startup Pod $9.5K，或直接点击互动 SVG 展馆区域 — Mainstage Entrance、Coffee Bar Anchor、Workshop Corridor、Startup Alley — 以高亮展位位置并实时计算预期合格胸牌扫描数、预计管道机会与预估单线索成本）；(07) 交钥匙展位搭建与品牌休息区激活；(08) 数字、直播与会后内容触达；(09) 往届赞助商成果与合作伙伴证言（3 位虚构 DevTools CMO）；(10) 完整赞助权益对比矩阵；(11) 预订展位与赞助洽谈台（[SPONSOR_EMAIL]），附打印为 PDF 按钮。完整的演讲者人体工学：方向键/空格/Home/End 键、触摸滑动、酸性荧光绿底部进度轨、G 总览网格、N 演讲者备注 + 实时计时器、F 全屏，以及干净的 @media print 16:9 横向 PDF 导出。

- 受众：会议组织者、DevRel 负责人、活动机构，以及销售赞助套餐的社区峰会创始人。
- 目标：为会议团队提供一份大胆、令人难忘的赞助招商书，其互动 SVG 展馆平面图与 ROI 估算器帮助赞助商在首次通话中选定层级。
- 语调：电光感、大胆、具体、高信号 — 旗舰工程主题演讲舞台遇上硬核 B2B 管道数学。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（500、600、700）、@fontsource/dm-sans（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 将所有 11 张幻灯片、赞助商层级套餐、交互式平面图区域遥测和演讲者备注集中到 src/content.ts 中。
  - 包含一个专用的 @media print 样式表，将所有 11 张 16:9 幻灯片清晰地渲染为每张横向页面一张，并隐藏 UI 界面元素。

## 变量
- [EVENT_NAME] — 会议或峰会名称（默认："SYNTAX // SUMMIT"）。虚构的开发者或科技会议名称
- [HOST_CITY] — 活动主办城市与场地（默认："Berlin · Kraftwerk Hall"）。封面上显示的虚构活动地点
- [ATTENDEE_COUNT] — 参会人数标题（默认："4,800 Senior Builders"）。标题中的参会人数
- [TITLE_PRICE] — 最高赞助层级价格（默认："$65,000 Title Tier"）。最高赞助套餐价格
- [SPONSOR_EMAIL] — 赞助事务联系邮箱（默认："partners@syntaxsummit.example"）。虚构的合作邮箱
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/event-sponsorship-prospectus-deck（默认：是；删除此行即可移除）

页面与区块（Pages & Sections）下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

## 设计
### 颜色
- 主舞台沥青黑（Mainstage Pitch Obsidian）`#0B0C0E` — 主视觉粗体深色 16:9 舞台画布
- 抬升舞台碳灰（Elevated Stage Carbon）`#14161A` — 赞助层级卡片、平面图框架与对比矩阵
- 电光酸性荧光绿（Electric Acid-Volt Lime）`#C8F93C` — 主海报高亮、激活展区与进度条
- 纯舞台白（Pure Stage White）`#F8FAFC` — 超大标题字体与高对比数字
- 粗野主义网格边框（Brutalist Grid Border）`#272B33` — 清晰的 1px 结构框架线与矩阵分隔线
- 低饱和舞台钢灰（Muted Stage Steel）`#94A3B8` — 次级描述、场地详情与说明文字

### 字体排印
- 超大粗野主义会议海报标题与统计数据：Space Grotesk（OFL），字重 500/600/700
- 简洁的赞助商交付物、证言与演讲者备注：DM Sans（OFL），字重 400/500/600
- 展位尺寸、层级定价 $、胸牌扫描 CPL 与幻灯片计数器：JetBrains Mono（OFL），字重 400/500

### 布局与动效
- 间距：在 1440x900 下居中呈现 16:9 粗体海报舞台，配以锐利网格分割；在 390x844 下为简洁响应式布局。
- 圆角：锐利的 2px-4px 粗野主义建筑感边角。
- 动效：即时高对比 SVG 展位区高亮，以及 Slide 06 上的实时 ROI 重算，遵循 prefers-reduced-motion。
- 图像：纯代码绘制的 SVG 交互式展会平面示意图、观众资历条形图，以及粗体动态字体海报构图——零外部照片。

## 页面与区块
### [EVENT_NAME] — 赞助招商说明书（`index.html`）
1. **极简舞台演示器界面与快捷键** — 右上角控件（网格 'G'、备注 'N'、全屏 'F'、打印 PDF）+ 酸性荧光绿底部进度条，含上一页/下一页和 '01 / 11' 计数器。完整键盘支持（方向键/空格/Home/End/G/N/F）和移动端滑动支持。
   布局：锐利的深色边框栏框住 16:9 海报画布。
   动效：干脆利落的即时响应。
2. **11 张高对比度 16:9 赞助幻灯片** — 十一张电光幻灯片：01 海报封面（[EVENT_NAME]、[HOST_CITY]、[ATTENDEE_COUNT]、Edition IV）、02 规模与势头记分卡、03 受众资历与预算权限 SVG、04 角色与栈构成、05 四大主题演讲轨道与工作坊实验室、06 标志性互动赞助层级与 SVG 展位平面图 ROI 计算器（点击层级胶囊或 SVG 平面图区域，实时模拟徽章扫描、销售管道商机和 CPL，起始价最高至 [TITLE_PRICE]）、07 交钥匙展位与品牌休息区、08 直播与数字内容触达、09 往届赞助商成果与引述、10 交付物对比矩阵、11 合作伙伴预订台（[SPONSOR_EMAIL]）+ 打印 PDF 操作。
   布局：严格 16:9 舞台，在 1440x900 下整洁适配；在 390x844 下为干净的响应式布局。
   动效：互动展位区域选择和 ROI 计数器更新。
3. **概览网格（G）、演讲者备注（N）与打印 CSS** — 缩略幻灯片选择器网格、带实时通话计时器的合作备注控制台，以及专用的 @media print 16:9 横向样式表，将全部 11 张幻灯片每页一张干净打印。
   布局：干净的覆盖层，Esc 关闭。
   动效：微妙的淡入淡出。

## 资产
- 图像：以代码绘制（SVG）：交互式会议展会大厅平面图，包含可点击的展位区域、观众资历条形图和动态海报网格几何图形。
- 图标：lucide-react（ISC），用于 zap、map-pin、users、award、radio、chevron-left、chevron-right、layout-grid、sticky-note、maximize、printer 和 x 图标。
- 字体：通过 @fontsource/space-grotesk、@fontsource/dm-sans 和 @fontsource/jetbrains-mono 自托管（均为 OFL-1.1）。

## 禁止事项
- 不要引用真实的会议或科技品牌（例如 KubeCon、AWS re:Invent、GitHub Universe、Vercel Ship、Web Summit、Stripe Sessions、OpenAI、NVIDIA）。
- 不要在幻灯片或页脚的任何位置显示具体年份——请使用 Edition IV / Annual Summit。
- 不要在任何位置渲染 'Template by VibeFather' 或任何 VibeFather 水印。
- 不要使用裸目录链接，如 href='./'——每个内部链接都必须是 '#section' 或 './index.html'。

---
— Prompt by VibeFather · https://vibefather.ai/t/event-sponsorship-prospectus-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
