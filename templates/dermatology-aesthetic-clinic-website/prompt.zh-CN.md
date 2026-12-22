> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 皮肤科医美诊所网站

严格按照以下规范构建此网站。请将 [VARIABLES] 替换为你自己的内容，其余设计与结构保持不变。

## 简介
为位于 [CITY] 的现代医疗与美学皮肤科诊所 [BRAND] 打造的静谧建筑感杂志风格官网。首屏以阳光洒落的洞石静谧空间摄影开篇（绝不使用紧贴面部特写，也绝不使用冰冷蓝调医疗图库风），搭配沉稳优雅的 Fraunces 衬线展示标题、直达预约入口以及关键临床信任标识。整站涵盖：按 5 大患者诉求（屏障与敏感、肤色与澄澈、肌理与焕新、预防性皮肤筛查、舒缓植萃护理）筛选的诊疗项目目录，清晰标注单次时长、常见恢复期与透明起步价；交互式 4 步面诊前自测问卷（核心诉求、敏感度画像、恢复期偏好、护理频率），自动生成可打印或直接随预约附带的专属「面诊讨论清单」；公开透明的收费与会员价目账本；附环境人像的认证专科医师编采档案；阳光洒满的诊所空间画廊；以及支持 localStorage 持久化的顺滑在线面诊预约抽屉。

- 目标受众：现代皮肤科诊所、皮肤健康管理中心、医疗美容空间及追求精致建筑感专业公信力的美学医师。
- 核心目标：建立从容可信的临床专业权威，以完全透明的方式厘清诊疗选项与费用，并自然引导访客预约首次皮肤面诊。
- 语气风格：从容不迫、循证严谨、温润建筑感、克制明晰——严禁夸大疗效承诺或激进的术前术后对比炒作。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 生成静态文件。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中引入 @fontsource/fraunces (400, 500, 600, italic)、@fontsource/plus-jakarta-sans (400, 500, 600, 700) 和 @fontsource/jetbrains-mono (400, 500)。
  - 将全部文案、变量默认值、覆盖 5 类诉求筛选的 8 项诊疗项目、4 步面诊自测逻辑、透明收费档位、医师简介及预约时段统一集中存放在 src/content.ts 中。
  - 将全部 6 张生成的编辑摄影作品下载至 public/images/，并通过 ./images/<file> 引用。

## 变量
- [BRAND] — 诊所名称（默认值：「马鞭草皮肤诊所」）。虚构的现代皮肤科诊所名称
- [CITY] — 诊所所在城市（默认值：「杭州 · 滨江」）。城市与区县或地区
- [HERO_HEADLINE] — 首屏编辑主标题（默认值：「循证皮肤医学，安放于静谧建筑空间之中。」）。简短沉稳的诊所主标语
- [CONSULTATION_FEE] — 首次面诊费用（默认值：「¥680」）。透明公开的初诊面诊价格
- [CONTACT_EMAIL] — 患者礼宾邮箱（默认值：「care@verbenaderm.example」）。虚构的诊所联系邮箱
- [CREDIT] — 在页脚保留小号「Template by VibeFather」链接并指向 https://vibefather.ai/t/dermatology-aesthetic-clinic-website（默认：yes；删除此行即可移除）

下方「页面与区块」中的文案均基于默认值撰写。若你的变量值不同，请相应重写所有标题、段落、标签与视觉内容，保持相近的字数、语气和结构；布局、色彩、字体与动效则保持规范不变。
请将所有文案、图片路径和链接统一集中存放在一个内容文件中（例如 `src/content.ts`），按区块键名组织，以便后续无需改动组件即可替换内容。

## 设计规范
### 色彩
- 深植松绿 `#16302A` — 标志性深色静谧区块底色（面诊自测舞台、主 CTA 按钮及深色调点缀）
- 暖雪花石白 `#F6F2EA` — 阳光洒落的主编辑画布底色
- 洞石浅沙 `#EAE2D4` — 抬升表面面板、诊疗价目账本与建筑框景底色
- 陶土赤褐 `#C96A4B` — 精致触感强调色，用于激活筛选标签、恢复期徽章与问卷步骤
- 鼠尾草灰绿 `#4E6B60` — 次级元数据标签与柔和分割线（满足 AA 级对比度）
- 浓缩墨褐 `#1B231F` — 暖雪花石白背景上的高对比度主文字色

### 字体排印
- 编辑标题与诊所叙事：Fraunces (OFL)，字重 400/500/600
- 清爽临床正文与预约界面：Plus Jakarta Sans (OFL)，字重 400/500/600/700
- 诊疗时长、透明报价与接诊时段：JetBrains Mono (OFL)，字重 400/500

### 布局与动效
- 间距规范：共享 1240px 最大宽度建筑感网格；明亮的暖雪花石白（#F6F2EA）编采流与沉稳的深植松绿（#16302A）面诊前自测静谧区块交替节奏，塑造鲜明视觉层次。
- 圆角规范：柔和建筑感圆角（8px-14px），搭配利落 1px 石材细线边框（#D8CEBE）与精致胶囊形筛选按钮。
- 动效规范：按皮肤诉求筛选诊疗项目时呈现顺滑标签指示器与交错卡片交叉淡入淡出。
- 动效规范：4 步面诊前自测问卷配有触感进度条与柔和步骤切换动画。
- 动效规范：预约确认抽屉采用利落侧滑展开；全部动效均遵循 prefers-reduced-motion。
- 图像与视觉：六张风格统一的建筑自然光摄影：阳光洞石接待空间主图、极简诊疗室、无标签磨砂药剂瓶器物静物、温润橡木面诊休息室，以及两张温暖的环境感医师肖像（虚构人物，严禁紧贴面部特写）。

## 页面与区块
### [BRAND] — 现代皮肤医学与肌肤健康 · [CITY]（`index.html`）
1. **静谧顶部导航栏** — 左侧：极简植物拱门 SVG 徽标 + [BRAND] Fraunces 衬线字标。居中：清晰锚点链接（#treatments 诊疗项目、#prep-quiz 面诊自测、#pricing 透明价目、#specialists 认证医师、#sanctuary 诊所空间）。右侧：等宽透明价签「初诊面诊 [CONSULTATION_FEE] 起」（桌面端）以及深植松绿「预约面诊」主按钮，点击打开预约抽屉。
   布局：72px 吸顶导航栏，对齐 1240px 容器，半透明暖雪花石白（#F6F2EA/92）配 1px 洞石细底线；移动端收起为整洁抽屉菜单。
   动效：悬停呈现利落的陶土赤褐下划线。
2. **建筑静谧分栏首屏** — 精致的非对称编采首屏。左栏：等宽地点眉标「认证皮肤科医学 · [CITY]」、沉稳 Fraunces H1 主标题（[HERO_HEADLINE]，字号 clamp 40px-64px）、强调从容 45 分钟评估与透明医疗的简练两句理念说明、深植松绿主按钮「预约首次面诊」+ 细线次按钮「60 秒面诊自测」，以及 3 项清晰的临床信任标识（「45 分钟从容面诊」、「认证专科医师亲诊」、「全程透明公开定价」）。右栏：满幅镶框建筑接待区摄影（./images/hero-sanctuary.webp），左下角悬浮沉静说明胶囊（「静谧诊疗空间 · 周一至周六」）。
   布局：12 列编采网格（6 列排版 + 6 列 4:3/16:10 建筑空间摄影，在 1440x900 首屏完整呈现）。在 390x844 移动端整洁堆叠，空间主图紧随标题与按钮清晰可见。
   动效：柔和暖调悬停框景微动；零 opacity-0 滚动隐藏。
3. **按诉求筛选的诊疗项目目录** — 覆盖 8 项循证皮肤医学与肌肤健康诊疗的交互目录，支持 6 枚诉求胶囊一键筛选（「全部项目」、「屏障与敏感」、「肤色与澄澈」、「肌理与焕新」、「预防性皮肤筛查」、「舒缓护理」）。每张项目卡展示类别眉标、Fraunces 标题、平实易懂的原理说明（杜绝疗效夸大）、等宽元数据行（时长如「45 分钟」、常见恢复期如「零恢复期」或「24–48 小时轻微泛红」、透明费用如「¥1,280」），以及「加入面诊预约」按钮，点击自动预填至预约抽屉。
   布局：1240px 暖雪花石白区块，顶部配可横向滚动的筛选胶囊条，下方为响应式 2 列（或 3 列）等高洞石边框诊疗卡片。
   动效：利落的筛选胶囊切换与激活态陶土色边框高亮。
4. **标志性 4 步交互式面诊前自测问卷** — 深植松绿（#16302A）建筑感核心体验区块。以零压迫感引导潜在访客完成 4 个贴心步骤：(1) 首要肌肤关注点（屏障舒缓、均匀肤色、温和肌理焕新、年度皮肤筛查）、(2) 肌肤敏感度画像（耐受稳定、换季易敏、高度敏感）、(3) 期望恢复窗口（仅限零恢复期、可接受周末轻微恢复）、(4) 护理节奏偏好（单次应季护理、季度预防性规划）。完成后即时生成专属「个人面诊讨论清单」，包含 2 项建议探讨方向、面诊时可向医师提问的实用问题、到诊前准备建议，以及一键「附带清单并预约面诊」按钮，自动将偏好带入预约抽屉（同时持久化至 localStorage，并提供清晰的重新测评选项）。
   布局：12 列深植松绿面板（5 列沉静引导文案 + 磨砂药剂瓶静物图 ./images/formulations-glass.webp，7 列暖雪花石白交互问卷卡片并带步骤进度指示器）。
   动效：顺滑进度条填充与利落题目面板切换。
5. **透明价目指南与诊所静谧空间** — 位于暖雪花石白与洞石浅沙之上的双段式透明展示区。上方：交互式收费明细标签页（「医疗与诊断」、「光电与美学」、「屏障舒缓护理」），以工整表格行呈现项目名称、单次时长、包含内容及公开准确价格（无隐性加项，并明确注明诊断面诊起步价为 [CONSULTATION_FEE]）。下方：建筑感双图画廊，呈现静谧诊疗室（./images/treatment-suite.webp）与橡木面诊休息室（./images/consultation-lounge.webp），辅以克制的空间图注。
   布局：1240px 容器：上方为精致描边价目账本，下方为 12 列建筑空间画廊（5 列 4:3 诊疗室 + 7 列 16:9 面诊休息室）。
   动效：利落的标签页下划线滑动。
6. **认证专科医师与在线面诊预约流** — 上方：2 张舒展的横向编采医师档案卡，搭配温暖环境人像：林舒宁医学博士（MD, FAAD，./images/doctor-portrait-1.webp — 医疗与屏障皮肤科，12 年临床经验）与顾明远医学博士（MD，./images/doctor-portrait-2.webp — 操作性及预防性皮肤健康，15 年临床经验），分别展示执业资质、接诊语言、诊疗理念语录及「预约该医师」按钮。下方：内嵌且可经抽屉呼出的在线面诊申请面板，访客可选择医师、关注方向（自动同步自目录或问卷）、偏好日期与上午/下午时段，填写虚构联系信息后即刻生成优雅的「预约回执卡」，并持久化保存于 localStorage。
   布局：1240px 区块：上方 2 列医师编采卡片（左侧 3:4 人像配右侧简介），下方为洞石浅沙预约申请工作室卡片。
   动效：确认回执卡即时显现，配松绿色精致勾选动画。
7. **静谧诊所页脚** — 包含 [BRAND] 字标、[CITY] 诊所地址、[CONTACT_EMAIL]、周一至周六接诊时间、清晰的非急诊医疗提示以及 #section 锚点链接。严禁出现任何 VibeFather 水印或具体日历年份。
   布局：紧凑型 3 列深植松绿（#16302A）页脚。
   动效：无。

## 素材
- image：下载 https://media.vibefather.ai/assets/3c56a1aa-1e88-4474-80c8-a121cb4ef23c/hero-sanctuary.webp 至 public/images/hero-sanctuary.webp — 阳光洒落的建筑感皮肤科诊所接待空间，配有竖纹洞石前台、石灰灰泥墙面与橄榄树（首屏主图）。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- image：下载 https://media.vibefather.ai/assets/3c56a1aa-1e88-4474-80c8-a121cb4ef23c/treatment-suite.webp 至 public/images/treatment-suite.webp — 宁静采光的临床诊疗室，配浅橡木细木作、亚麻诊疗椅与柔和磨砂窗光（诊所空间画廊）。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- image：下载 https://media.vibefather.ai/assets/3c56a1aa-1e88-4474-80c8-a121cb4ef23c/formulations-glass.webp 至 public/images/formulations-glass.webp — 暖色洞石台上无标签磨砂琥珀玻璃安瓶与陶器的编采静物摄影（面诊前自测问卷）。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- image：下载 https://media.vibefather.ai/assets/3c56a1aa-1e88-4474-80c8-a121cb4ef23c/consultation-lounge.webp 至 public/images/consultation-lounge.webp — 静谧面诊休息室，配浅橡木长桌、暖调圈绒扶手椅、石灰岩壁龛与轻薄亚麻透光窗帘（诊所空间画廊）。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- image：下载 https://media.vibefather.ai/assets/3c56a1aa-1e88-4474-80c8-a121cb4ef23c/doctor-portrait-1.webp 至 public/images/doctor-portrait-1.webp — 身着深鼠尾草色亚麻白大褂的虚构女性皮肤科医师在阳光洞石走廊中的环境感编采肖像（医师 1）。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- image：下载 https://media.vibefather.ai/assets/3c56a1aa-1e88-4474-80c8-a121cb4ef23c/doctor-portrait-2.webp 至 public/images/doctor-portrait-2.webp — 身着象牙白医师外套的虚构男性皮肤科医师在浅橡木面诊室内的环境感编采肖像（医师 2）。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- icon：lucide-react (ISC)，用于日历、时钟、星芒、勾选、护盾、筛选、箭头与营业时间图标。
- font：通过 @fontsource/fraunces、@fontsource/plus-jakarta-sans 与 @fontsource/jetbrains-mono 本地自托管（均为 OFL-1.1）。

## 禁忌事项
- 不得做出医学治愈承诺、保证性疗效宣称，也不得展示具有侵入感的临床术前术后皮肤特写。
- 不得在首屏放置紧贴面部的特写人像照片。
- 不得在站内任何位置渲染「Template by VibeFather」或任何 VibeFather 水印与提及。
- 不得使用 href='./' 等裸目录链接——所有站内链接必须为 '#section' 或 './index.html'。
- 不得以 clip-path 或 opacity:0 隐藏区块并等待滚动监听才显示。
- 不得加载 CDN 字体、外部图片链接或后端 API；dist/ 中不得包含 Source Map。
- 不得在卡片或页脚展示版权年份或具体日历年份。

---
— Prompt by VibeFather · https://vibefather.ai/t/dermatology-aesthetic-clinic-website · CC BY-NC 4.0（非商业用途免费；商业使用需购买 VibeFather Pro 许可）· 申诉移除：https://vibefather.ai/takedown
