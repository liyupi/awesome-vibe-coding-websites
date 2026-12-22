> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 精品健身与沙龙会员预约 App

严格按照以下说明构建此网站。请将 [VARIABLES] 替换为你自己的值，其余内容保持不变。

## 简介
一款真正全宽响应式的移动优先精品康养工作室与私教预约 PWA 应用，品牌名为 [BRAND]（位于「[STUDIO_LOCATION]」），面向持有「[PASS_PLAN]」的会员 [MEMBER_NAME]。移动端采用简洁的 4 标签底部导航栏（预约、日程、会籍卡、我的）；桌面端采用自适应左侧边栏搭配均衡的多栏工作室预约工作区（绝不使用虚假手机外框！）。视觉上以 6 张风格统一的建筑感工作室室内实拍照片为锚点，全部下载至本地 public/assets/ 目录（在工作室空间与精选课程中各自独立使用，绝不重复！）。核心功能包括：支持按课程类型/教练筛选的 7 日互动团课与 1 对 1 私教课表、即刻选座预约与取消流程（遵循提前 12 小时免费取消政策）并实时扣减/退还课次点数、满员课程候补队列开关、带剩余课次及确定性可扫码 SVG 签到二维码的数字会员卡，以及持久化保存在 localStorage 中的历史到访记录。

- 目标受众：精品健身房创始人、普拉提工作室、康养水疗馆、沙龙以及打造移动预约 PWA 的本地生活服务应用开发者。
- 核心目标：打造一款沉静且富有触感的建筑美学预约 PWA 起始模板，开箱即带真实的课表筛选、课次包预约、候补队列与二维码签到体验。
- 品牌基调：建筑庇护所般的温润感、从容自在的待客之道、克制利落的编辑排版气质。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/instrument-serif (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 在 Vite 配置中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中引入 @fontsource/instrument-serif (400)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 从「素材」部分将全部 6 张风格统一的精品工作室 webp 实拍照片下载至 public/assets/，并严格通过相对路径 ./assets/<file> 加载。
  - 编写确定性 SVG 签到二维码矩阵生成工具（src/qrCode.ts），使数字会员卡可离线展示锐利清晰的可扫码样式二维码；在 src/content.ts 中预置 7 天丰富多样的团课与 1 对 1 私教课程、4 位虚构教练、8 次剩余课次及 4 条历史到访记录，并通过 localStorage 持久化保存。

## 变量
- [BRAND] — 精品工作室名称（默认值：「素屿空间」）。原创精品康养/普拉提俱乐部名称
- [STUDIO_LOCATION] — 工作室街区与地址（默认值：「静安洋房 · 巨鹿路与富民路」）。精炼的工作室位置说明
- [MEMBER_NAME] — 会员全名（默认值：「林若汐」）。虚构俱乐部会员姓名
- [PASS_PLAN] — 会员课包等级（默认值：「10 次身心律动课包」）。当前生效的工作室课包名称
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」链接至 https://vibefather.ai/t/salon-fitness-membership-booking-app（默认：保留；删除此行即可移除）

「页面与区块」中的文案均针对默认值编写。若你的变量值不同，请按相同长度、语气与结构重写每一处标题、段落、标签和图像文案。布局、色彩、字体排版与动效保持原样不变。
将所有文案、图片路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块分键管理，以便日后无需改动组件即可替换内容。

## 设计规范
### 色彩
- 暖雪花石膏 `#FAF7F2` — 宁静柔和的全宽工作室主背景色
- 温润瓷白表面 `#FFFFFF` — 课表行、工作室空间卡片与预约确认面板
- 柔炭黑 `#1A1917` — 主标题、数字会员卡深色卡面与激活态图标
- 暖陶土红 `#C85A32` — 主「预约席位」行动按钮、当前选中日期高亮与余位紧张徽章
- 静谧鼠尾草绿 `#4A6B5D` — 已预约/已确认徽章、剩余课次强调色与恢复课程标签
- 亚麻浅底 `#F0EAE0` — 筛选胶囊填充、日期选择栏与柔和卡片底色
- 温润细线 `#E4DDD2` — 利落的 1px 结构分隔边框

### 字体排版
- 工作室品牌刊头、课程空间标题与会员卡标题：Instrument Serif (OFL)，字重 400
- 课表列表、教练简介、预约政策与导航栏：Inter (OFL)，字重 400/500/600
- 课程时间（08:30 AM）、余位计数（「仅剩 2 席」）、课次点数（「剩余 8 次」）与会员卡编号：JetBrains Mono (OFL)，字重 400/500

### 布局与动效
- 间距规范：真正的全宽响应式 PWA（绝无虚假手机外框！）。桌面端 1440x900：232px 沉静左侧边栏（品牌标识、4 个视图切换、有效课次徽章、[MEMBER_NAME] 会员卡摘要）+ 均衡的 8:4 预约工作区（左侧：工作室空间视觉画廊 + 互动式 7 日团课与 1 对 1 私教课表；右侧：粘性数字会员卡预览 + 下一场已预约课程摘要，让桌面首屏同时呈现质感待客空间摄影与实时会员卡实用功能！）。移动端 390x844：紧凑的 56px 纯不透明顶栏、横向工作室空间精选 + 日期选择条 + 课程列表，以及原生感 64px 4 标签底部导航栏（预约、日程、会籍卡、我的），四项在同一基线上齐平对齐。
- 圆角规范：温润的待客空间建筑曲线：工作室摄影卡片与数字会员卡采用 18px，课表行与预约抽屉采用 12px，课程类别胶囊与预约按钮采用 999px。
- 动效规范：移动端采用顺滑上滑的预约确认抽屉（桌面端为居中弹窗），清晰展示余位数量、提前 12 小时免费取消政策与一键「确认预约」。
- 动效规范：利落的课次余额实时刷新与候补队列切换反馈（在 prefers-reduced-motion 下改为即时状态切换）。
- 图像与视觉：6 张风格统一的精品工作室建筑室内实拍照片（reformer-studio、mat-movement-loft、infrared-recovery、strength-sanctuary、botanical-lounge、stretch-equipment）——每张照片在精选工作室空间与课程横幅中各自独立呈现，绝不在相邻卡片中重复出现；同时为全部 4 位教练与 [MEMBER_NAME] 绘制温润定制的 SVG 编辑风人像头像（绝不使用单调的纯字母圆圈！）。

## 页面与区块
### [BRAND] — 精品律动与康养预约 (`index.html`)
1. **自适应应用框架 — 桌面端左侧栏与移动端 4 标签底栏导航** — 桌面端 232px 实色暖白/纯白左侧栏，包含 [BRAND] 陶土红拱门 SVG 标识、「[STUDIO_LOCATION]」、4 个主视图（「预约课程」、「我的日程」、「数字会籍卡」、「个人账户」）、实时鼠尾草绿胶囊（「剩余 8 次课次」）以及带定制 SVG 编辑风肖像的 [MEMBER_NAME] 会员卡片。移动端（<768px）：紧凑的 56px 纯不透明顶栏展示 [BRAND] 与课次胶囊，底部固定原生感 4 标签导航栏（「预约」、「日程」、「会籍卡」、「我的」），统一基线利落对齐。
   布局：全宽响应式 PWA 框架，绝无虚假手机边框。
   动效：顺滑流畅的标签页切换。
2. **预约视图 — 建筑感工作室空间与互动式 7 日课表** — 顶部为均衡的 3 卡「探索空间」建筑视觉长廊，展示锐利的工作室实拍摄影（`./assets/reformer-studio.webp` 普拉提核心床大厅、`./assets/infrared-recovery.webp` 雪松红外恢复套房、`./assets/mat-movement-loft.webp` 阳光垫上律动阁楼——点击任意空间即可筛选下方对应课表！）。紧接下方为 7 日横向日期选择条（「周一至周日」）、课程类型筛选胶囊（「全部」、「核心床」、「垫上舒展」、「力量塑形」、「热冷恢复」、「1 对 1 私教」）及教练筛选下拉菜单。每一行课表展示等宽字体开课时间与时长（「08:30 · 50 分钟」）、课程标题、带定制 SVG 肖像头像的教练姓名、所属教室、余位状态徽章（「仅剩 3 席」或「已满 · 候补」），以及富有触感的暖陶土红「预约 · 1 课次」按钮（或「加入候补」/「已预约 ✓」）。点击「预约」将打开简洁的确认面板，详述提前 12 小时免费取消政策，确认后实时扣减 1 课次。
   布局：桌面端为 8 栏预约主工作区搭配 4 栏粘性右侧「有效会籍卡与下一场预约」面板；移动端为利落的纵向信息流。
   动效：上滑预约确认面板，确认后徽章即时翻转为鼠尾草绿「已预约 ✓」。
3. **我的日程视图与工作室空间亮点** — 集中展示所有即将到来的已预约课程与有效候补席位，支持一键「取消预约」（自动退还 +1 课次并弹出 Toast 提示！）、添加到日历摘要胶囊，并配有一组紧凑的「工作室设施」3 图精选条，展示其余 3 张独特室内实拍照片（`./assets/strength-sanctuary.webp`、`./assets/botanical-lounge.webp`、`./assets/stretch-equipment.webp`），确保全部 6 张工作室照片在应用中各展风采、互不重复。
   布局：均衡的待赴预约列表 + 视觉设施展示带。
   动效：顺滑的预约移除过渡与课次退还反馈。
4. **数字会员卡视图（可扫码 SVG 签到二维码与课次包）** — 气场沉稳的炭黑建筑感数字会员卡（「[BRAND] · [PASS_PLAN]」、[MEMBER_NAME]、会员编号「#TH-8492」、实时剩余课次进度环/计数器如「剩余 8 / 10 课次」、有效期徽章），搭配清晰放大的确定性 21x21 SVG 前台签到二维码，以及「模拟续充 +5 课次」快捷按钮，方便实时测试课包充值。
   布局：居中高质感会员卡 + 下方课次变动明细账单。
   动效：卡面细微光泽流动与课次计数器实时跳动更新。
5. **会员账户与历史到访记录视图** — 展示 [MEMBER_NAME] 的编辑风 SVG 肖像资料、常去门店（「[STUDIO_LOCATION]」）、防滑袜/毛巾偏好设置开关、4 条预置历史到访记录（附带常用教练标签与「再次预约」快捷入口），以及「重置演示数据」按钮。
   布局：条理清晰的个人档案与到访历史列表。
   动效：偏好开关即时切换并保存至 localStorage。

## 素材
- image: 下载 https://media.vibefather.ai/assets/ec710f8d-bd72-4180-ac0d-b88cb96c7219/reformer-studio.webp 至 public/assets/reformer-studio.webp（alt：阳光洒落的精品普拉提核心床工作室，浅色橡木器械陈列于洞石地面之上）。用于核心床大厅卡片。
- image: 下载 https://media.vibefather.ai/assets/ec710f8d-bd72-4180-ac0d-b88cb96c7219/mat-movement-loft.webp 至 public/assets/mat-movement-loft.webp（alt：静谧的瑜伽与舒展律动阁楼，配备鼠尾草绿与陶土色软木垫及拱形落地窗）。用于垫上阁楼卡片。
- image: 下载 https://media.vibefather.ai/assets/ec710f8d-bd72-4180-ac0d-b88cb96c7219/infrared-recovery.webp 至 public/assets/infrared-recovery.webp（alt：极简雪松木红外线桑拿与冷水浸浴恢复套房）。用于恢复套房卡片。
- image: 下载 https://media.vibefather.ai/assets/ec710f8d-bd72-4180-ac0d-b88cb96c7219/strength-sanctuary.webp 至 public/assets/strength-sanctuary.webp（alt：精品力量训练室，陈列哑光炭黑壶铃与胡桃木哑铃）。用于设施/力量训练卡片。
- image: 下载 https://media.vibefather.ai/assets/ec710f8d-bd72-4180-ac0d-b88cb96c7219/botanical-lounge.webp 至 public/assets/botanical-lounge.webp（alt：宁静的康养俱乐部接待区，采用竖纹洞石前台与陶土器皿）。用于设施/休憩区。
- image: 下载 https://media.vibefather.ai/assets/ec710f8d-bd72-4180-ac0d-b88cb96c7219/stretch-equipment.webp 至 public/assets/stretch-equipment.webp（alt：精品工作室辅具特写，包含鼠尾草绿亚麻垫、软木瑜伽砖与黄铜钵）。用于设施/辅具区。
- icon: Lucide React 图标（lucide-react，ISC 许可），用于日历、时钟、二维码、课次卡、用户、勾选标记与星光图标。
- font: 通过 @fontsource/instrument-serif、@fontsource/inter 与 @fontsource/jetbrains-mono 本地自托管（均为 OFL-1.1）。

## 禁忌事项
- 严禁将应用套在虚假的手机外框或模拟 iOS 状态栏中；必须构建真正的全宽响应式 PWA。
- 严禁在导航栏、侧边栏或页脚中渲染任何「Template by VibeFather」或第三方水印文字。
- 严禁为教练或会员档案使用单调的纯字母圆圈头像；请绘制温润的定制 SVG 编辑风半身人像。
- 严禁在同一屏幕的多个可见卡片中重复使用同一张室内照片；将下载的 6 张照片清晰分配给各自独立的空间。
- 严禁盗链远程图片、使用 CDN 字体或输出 source map；务必在 Vite 中配置 base: './' 与 sourcemap: false。

---
— Prompt by VibeFather · https://vibefather.ai/t/salon-fitness-membership-booking-app · CC BY-NC 4.0（非商业用途；商业使用需获取 VibeFather Pro 许可）· 申请下架：https://vibefather.ai/takedown
