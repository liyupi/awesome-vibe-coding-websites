> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 宠物护理疫苗追踪移动应用

严格按照以下说明构建本网站。将 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
为 [BRAND] 打造一款真正的响应式移动优先宠物健康档案与日常护理伴侣 PWA 应用。严格遵循移动应用设计规范：绝不绘制假手机外框或设备模型——浏览器视口本身就是应用。在移动端（<768px）呈现利落的原生质感 4 标签底栏（首页、健康、日常、毛孩子），配 >=44px 触控热区与丝滑抽屉；在平板与桌面端（>=768px）舒展为精致左侧导航轨 + 宽敞分栏总览仪表盘。首次加载即预置 3 只惹人喜爱的虚构萌宠（麦洛 — 金毛寻回犬、海苔 — 英国短毛猫、皮帕 — 迷你腊肠犬），搭配统一暖调棚拍肖像。内置顶栏即时多宠切换胶囊条、临期疫苗与体外驱虫提醒（支持一键标记已完成及新增疫苗/护理记录抽屉）、交互式 SVG 体重趋势曲线（含新增称重输入）、带实时完成进度环的每日喂食/用药/遛弯清单、一键复制急诊兽医与芯片信息卡，以及可编辑护理备忘——全部数据干净持久化至 localStorage。

- 目标受众：宠物健康创业团队、现代宠医伴侣应用、宠物订阅护理品牌以及消费级 PWA 开发者。
- 核心目标：把零散纸质免疫本与每日喂养琐事化作一款温暖、从容、一目了然、让宠主爱不释手的移动优先伴侣应用。
- 风格基调：温暖、令人安心、井然有序——柔和的宠物健康伴侣质感，毫无冰冷医院气息。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/fraunces (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 生成静态文件。无后端、无服务端代码、无外部 API。
- 配置与架构要求：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中引入 `@fontsource/plus-jakarta-sans`（400、500、600、700）、`@fontsource/fraunces`（500、600）与 `@fontsource/jetbrains-mono`（400、500）。
  - 将全部 3 只预置宠物、疫苗/驱虫记录、体重历史、日常护理例程、急诊宠物医院信息卡与护理备忘集中存放于 `src/content.ts`，并实现清爽的 localStorage 持久化。
  - 将全部 6 张生成实拍图下载至 `public/images/` 并统一通过 `./images/<file>` 相对路径引用。

## 变量
- [BRAND] — 宠物护理应用名称（默认值：「爪印手账」）。虚构的宠物健康追踪应用名称
- [HOUSEHOLD_NAME] — 家庭欢迎标题（默认值：「林夏的毛孩子之家」）。虚构的养宠家庭标签
- [PRIMARY_VET] — 常去宠物医院（默认值：「溪畔动物诊所」）。虚构的主治宠物医院名称
- [EMERGENCY_PHONE] — 24 小时急诊电话（默认值：「(555) 014-8820」）。虚构的 24 小时急诊兽医电话
- [SUPPORT_EMAIL] — 客服支持邮箱（默认值：「hello@pawledger.example」）。虚构的应用支持邮箱
- [CREDIT] — 在页脚保留一个小号「Template by VibeFather」链接指向 https://vibefather.ai/t/pet-care-vaccine-tracker-mobile-app（默认值：yes；删除此行可移除）

「页面与区块」中的文案基于默认值撰写。如果你的变量值不同，请按相同篇幅、基调与结构重写所有标题、段落、标签与画面内容；布局、配色、字体与动效保持不变。
将所有文案、图片路径与链接集中存放在同一个内容文件（例如 `src/content.ts`）中并按区块索引，方便日后在不改动组件代码的前提下替换内容。

## 设计规范
### 色彩
- 奶油羊皮纸 `#FCF9F2` — 主暖调应用背景
- 鼠尾草草甸绿 `#2A6F56` — 已完成护理强调色、当前激活导航与健康核验徽章
- 暖杏橙 `#E07A47` — 即将到期疫苗提醒高亮、打卡进度环与主快捷操作 CTA
- 柔燕麦底卡 `#F3EDE1` — 柔和左侧导航轨、多宠切换条与统计容器
- 纯白瓷面 `#FFFFFF` — 浮起疫苗卡片、每日清单行项与急诊兽医信息卡
- 浓缩深咖墨 `#1F2421` — 高可读性主标题与正文文字

### 字体排版
- 应用问候语、宠物姓名与暖调大标题：Fraunces (OFL)，字重 500/600
- 健康档案台账、清单、标签栏与弹窗：Plus Jakarta Sans (OFL)，字重 400/500/600/700
- 芯片编号、用药剂量、体重（kg）与提醒周期：JetBrains Mono (OFL)，字重 400/500

### 布局与动效
- 间距：视口原生应用外壳：移动端（<768px）在固定 64px 底部标签栏上方呈现宽敞单列卡片；桌面端（>=768px）采用 224px 左侧导航轨 + 12 列自适应仪表盘工作区。
- 圆角：温暖触感 16px 宠物与健康卡片、12px 操作抽屉、全圆角胶囊多宠切换头像。
- 动效：顺滑的清单勾选删除线、实时 SVG 体重折线更新与瞬间多宠切换淡入淡出，尊重 `prefers-reduced-motion`。
- 视觉与图像：6 张色调统一的暖光棚拍静物与肖像照（沉静中性亚麻/暖沙背景）：开朗金毛寻回犬肖像（麦洛）、温顺蓝灰英短猫肖像（海苔）、机灵迷你腊肠犬肖像（皮帕）、极简陶瓷宠物食盆、编织牵引绳与黄铜名牌，以及蜷卧在燕麦色针织毯上安睡的橘猫。

## 页面与区块
### [BRAND] — 宠物护理与疫苗追踪（`index.html`）
1. **自适应 PWA 导航与多宠切换顶栏（无假手机边框）** — 移动端（<768px）：紧凑顶栏展示 [BRAND] 爪印标志 + 交互式多宠切换头像胶囊（麦洛 / 海苔 / 皮帕）以及固定 64px 4 标签底栏（首页、健康、日常、毛孩子），触控区均 >=44px。桌面端（>=768px）：224px 柔燕麦左侧导航轨，含 [BRAND]、[HOUSEHOLD_NAME]、4 个导航项、快捷「+ 记录护理」按钮与当前选中宠物速览卡。
   布局：全视口原生 Web 应用壳层（100dvh、零假手机外框、零水平溢出）。
   动效：切换当前宠物时利落的头像高光环过渡。
2. **首页总览：当前宠物聚光灯、近期临期护理与急诊兽医卡** — 顶部聚光灯卡片展示当前宠物棚拍肖像（`./images/pet-milo.webp`、`./images/pet-nori.webp` 或 `./images/pet-pippa.webp`）、品种、体重、等宽字体芯片号徽章与每日护理进度环（如「今日 4 / 5」）。下方为「即将到期」紧急疫苗与驱虫提醒卡片（带一键「标记已完成」按钮）、每日例程速览，以及清晰的急诊兽医卡片，显示 [PRIMARY_VET]、[EMERGENCY_PHONE]（轻点即复制并反馈提示）、营业时间与过敏原警示条。
   布局：移动端单列堆叠 → 桌面端 12 列分栏工作区（7 列聚光灯与提醒 / 5 列快捷清单与急诊兽医卡）。
   动效：勾选任务完成时进度环平滑推进。
3. **健康档案：交互式疫苗台账与 SVG 体重趋势图** — 当前选中宠物的完整健康视图。顶部：可筛选疫苗与预防护理台账（全部、即将到期、已完成），涵盖核心疫苗（狂犬疫苗、犬联苗 DHPP / 猫三联 FVRCP）、体外驱虫、心丝虫预防与口腔检查——每行支持一键「标记已完成」（更新状态与上次接种周期），并配「+ 新增健康记录」抽屉。底部：交互式 SVG 体重趋势图绘制最近 6 次称重及健康目标体重区间带，并附内联「记录新体重（kg）」输入框，实时刷新 SVG 曲线并持久化至 localStorage。
   布局：桌面端均衡双栏；移动端清爽纵向卡片。
   动效：SVG 体重路径动态重绘与记录状态平滑切换。
4. **每日护理清单、可编辑护理备忘与毛孩子名录** — 「日常」视图融合暖调生活美学摄影（`./images/care-bowls.webp`、`./images/care-leash.webp`）与交互式早晚护理例程（喂食、换新饮水、遛弯/互动、洁齿零食、营养补充），支持轻点勾选、「重置今日」按钮，以及内联可编辑护理与寄养交接备忘（自动存入 localStorage 并显示「已保存」徽标）。「毛孩子」视图以完整棚拍卡片列出家中全部 3 只宠物（顶部配 `./images/care-nap.webp` 氛围横幅）、可编辑过敏/饮食标签，以及「+ 添加宠物」弹窗，提交后即刻出现在多宠切换条中。
   布局：桌面端宽敞双列网格；移动端触控友好的清爽卡片。
   动效：富有触感的复选框勾选动效与自动保存确认徽标。

## 素材
- 图像：将 https://media.vibefather.ai/assets/0eefa843-f237-47b8-8cb4-8004388afe73/pet-milo.webp 下载至 `public/images/pet-milo.webp` — 柔和自然光棚拍肖像：开朗的金毛寻回犬佩戴素色鼠尾草编织项圈，背景为柔和燕麦亚麻（麦洛档案）。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- 图像：将 https://media.vibefather.ai/assets/0eefa843-f237-47b8-8cb4-8004388afe73/pet-nori.webp 下载至 `public/images/pet-nori.webp` — 柔和自然光棚拍肖像：温顺的琥珀眼蓝灰英国短毛猫端坐于柔和奶油灰泥背景前（海苔档案）。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- 图像：将 https://media.vibefather.ai/assets/0eefa843-f237-47b8-8cb4-8004388afe73/pet-pippa.webp 下载至 `public/images/pet-pippa.webp` — 柔和自然光棚拍肖像：机敏的巧克力黄褐色迷你腊肠犬佩戴素色赤陶项圈，背景为暖沙色（皮帕档案）。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- 图像：将 https://media.vibefather.ai/assets/0eefa843-f237-47b8-8cb4-8004388afe73/care-bowls.webp 下载至 `public/images/care-bowls.webp` — 阳光洒落的极简静物摄影：两只哑光奶油粗陶宠物食盆与水碗摆放在浅色橡木架上（每日喂食页眉）。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- 图像：将 https://media.vibefather.ai/assets/0eefa843-f237-47b8-8cb4-8004388afe73/care-leash.webp 下载至 `public/images/care-leash.webp` — 暖调杂志风静物摄影：盘绕的鼠尾草色编织棉绳牵引绳配拉丝实心黄铜扣，置于浅色木长凳上（每日遛弯卡片）。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- 图像：将 https://media.vibefather.ai/assets/0eefa843-f237-47b8-8cb4-8004388afe73/care-nap.webp 下载至 `public/images/care-nap.webp` — 慵懒晨光杂志风摄影：一只橘白虎斑猫安详蜷睡在粗针燕麦羊毛针织毯上（毛孩子名录横幅）。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- 图标：使用 lucide-react (ISC) 提供首页、心率、清单、爪印、注射器、电话、体重秤、加号与复制图标。
- 字体：通过 `@fontsource/plus-jakarta-sans`、`@fontsource/fraunces` 与 `@fontsource/jetbrains-mono` 本地自托管（均为 OFL-1.1）。

## 禁忌事项
- 严禁将应用包裹在假手机外框、刘海或设备模型中——浏览器视口本身就是应用。
- 严禁作出医疗诊断或处方剂量宣称；所有提醒均应明确界定为个人宠物护理档案记录。
- 严禁以空宠物列表起步——首屏渲染即须预置全部 3 只宠物及其完整真实档案。
- 严禁在应用内任何位置渲染「Template by VibeFather」或任何 VibeFather 水印。
- 严禁使用 `href='./'` 等空目录链接——保持所有导航均为清爽的应用内状态切换。
- 严禁加载外部 CDN 字体、外部图片 URL 或后端 API；`dist/` 中不得包含 source maps。
- 严禁在卡片或页脚显示版权年份或具体日历年份（请使用「12 天后到期」或「每 12 个月一次」等相对周期表述）。

---
— Prompt by VibeFather · https://vibefather.ai/t/pet-care-vaccine-tracker-mobile-app · CC BY-NC 4.0（非商业用途免费；商业用途需 VibeFather Pro 许可）· 移除申请：https://vibefather.ai/takedown
