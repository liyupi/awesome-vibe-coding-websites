> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 阳台园艺日照模拟与植物养护小程序

请严格按照以下规范构建此网站。用你自己的业务内容替换 [VARIABLES] 中的变量默认值；其余视觉、布局与交互规范保持不变。

## 简介
为 [BALCONY_NAME]（[CLIMATE_ZONE]，默认朝向 [DEFAULT_EXPOSURE]——[CARE_MOTTO]）打造城市阳台香草与室内绿植养护品牌 [BRAND]，构建一款移动端优先的阳台光照模拟、换盆配土指南、每日养护打卡与叶片病虫害速查小程序。在 <=640px 视口下以无外框的沉浸式原生移动端铺满全屏；在桌面端（>640px）则呈现极简建筑风移动端互动展台与同步植物养护总览侧栏。核心交互体验涵盖：支持东/南/西/北四向切换与可拖拽时间滑块的窗口日照弧线模拟器（实时投影照度 Lux 与阳台花架光区）、带完成度追踪的每日喷雾/浇水/施肥任务胶囊、配自定义 SVG 盆栽插画与配土比例条的植物花架画廊，以及可将恢复措施一键加入日常养护的叶片症状速查诊室——全部持久化存于 localStorage，全程零外部网络请求。

- 目标受众：在公寓阳台种植香草与室内绿植的新手与进阶植友、独立植物花器买手店，以及生活美学移动端产品设计师。
- 核心目标：帮助养植者一眼看懂东/南/西/北阳台一天中的阳光轨迹、轻松保持喷雾与施肥节律、随时查阅换盆配土比例，并在数秒内判断叶片异常原因。
- 语气与风格：被阳光晒暖的植物标本册质感，温和、克制、富有触感，兼具实用园艺精度与零杂乱视觉呼吸感。

## 技术栈
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- Setup:
  - 在 vite.config.ts 中配置 base: './' 和 build: { sourcemap: false }，确保相对路径静态资源可靠加载且不输出 source map。
  - 在 src/main.tsx 中引入 @fontsource/fraunces (500, 600, 700)、@fontsource/plus-jakarta-sans (400, 500, 600, 700) 和 @fontsource/jetbrains-mono (400, 500, 600)，并在 tailwind.config.ts 中映射为 serif、sans 与 mono。
  - 将全部品牌变量、四向日照物理模型（北/东/南/西逐时光照 Lux 曲线、直射日照小时数及外沿护栏/窗台居中/散射阴棚三光区评级）、6 盆阳台绿植档案（含配土比例、盆径厘米、理想 Lux 区间、浇水节奏与相对换盆时机）、预置每日喷雾/浇水/施肥/转盆任务及 6 张带三步自然恢复方案的叶片症状诊断卡集中在 src/content.ts。
  - 将当前选中窗户朝向、模拟日照时刻、每日养护打卡状态、从病害诊室加入的恢复任务以及自定义花架盆栽持久化存储在以 [BRAND] 为命名空间的 localStorage 中。
  - 通过哈希路由（#/sunlight、#/care、#/shelf、#/diagnose）同步四大核心页面，无哈希打开时默认平滑落入 #/sunlight。

## 变量
- [BRAND] — 阳台植栽养护品牌名称（默认：「晴叶植所」）。显示在顶栏与桌面总览侧栏的虚构城市阳台与室内植物养护小程序名。
- [BALCONY_NAME] — 阳台或窗台空间名称（默认：「南向阳台 · 6 盆在养」）。展示在品牌徽标下方的虚构居家空间副标。
- [CLIMATE_ZONE] — 阳台微气候标签（默认：「明亮城市微气候」）。显示在日照模拟器与总览侧栏的简短微气候说明。
- [DEFAULT_EXPOSURE] — 初始默认窗户朝向（默认：「南向采光窗」）。首次打开默认载入的窗户朝向（北、东、南或西）。
- [CARE_MOTTO] — 桌面展台编者副题（默认：「日照轨迹与居家植栽手记」）。显示在桌面总览侧栏的凝练标语。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/home-plant-balcony-sunlight-mini-app（默认保留；删除本行即可移除）

以下「页面与区块」中的示例文案按变量默认值撰写。若替换为其他业务值，请按同等篇幅、语气与结构重写所有标题、标签与数据；布局、色彩、排版与动效保持不变。
请将全部文案、资源路径与链接集中维护在单一内容文件（如 `src/content.ts`）中并按区块组织，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/home-plant-balcony-sunlight-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
