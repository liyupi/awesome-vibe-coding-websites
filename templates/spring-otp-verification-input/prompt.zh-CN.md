> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

## 纯净极简单品展示舞台（最高优先级视觉与架构规范）
- **全屏极简纯色画布**：首屏加载时（桌面端 1440×900 与移动端 390×844）铺满 100dvh 的纯粹极白摄影棚画布（#FFFFFF），正中央放大陈列 6 位弹簧 OTP 验证输入集群。
- **零干扰居中主角（杜绝工具台杂讯）**：画面正中央只放大陈列**这一个可交互原子组件本体**（占画面视觉重心 55%～68%，四周留足高级呼吸留白）。首屏**不要**放通栏顶部导航条，**不要**铺开多排预设与滑块控制面板，**不要**展开底部代码条，**绝对不要**出现任何页脚或 "Template by VibeFather" 字样。
- **角落极简折叠胶囊**：仅在右下角放置一枚克制轻盈的半透明悬浮胶囊（`Controls` 调参 + `Code` 源码按钮，高度 ≤ 40px，默认收起）。点击 `Controls` 弹出轻盈玻璃浮层（含唯一统一材质/主题切换、实时参数调节与点击触发式音效开关）；点击 `Code` 滑出极简源码抽屉，支持一键复制自包含的 React 19 + Tailwind CSS v4 TSX（零外部 CDN 链接）。

---

# 弹簧动态 OTP 验证码输入框

请严格按照下方规范构建本网站。将 `[VARIABLES]` 替换为你自己的内容，其余设计、布局与交互保持不变。

## 简介
这是一个面向单一原子组件的交互式工作室，在通透精密的画布中央以充裕比例展示为 `[BRAND]` 打造的弹簧动态 OTP 验证码输入框（Spring OTP Verification Input），完整集成数字弹入动效、平滑滑行聚焦光环、整串粘贴波浪填充、错误阻尼震动与校验通过翡翠发光态、可选 Web Audio 按键轻响、实时属性控制坞以及可复制的 React + Tailwind TSX 源码。

- 目标受众：正在评估并集成高触感验证码输入组件的前端工程师、设计工程师与身份认证体验团队。
- 核心目标：让 6 位交互式 OTP 验证码组件在首屏居中即可直接体验——支持即时键盘键入、整串粘贴、触发通过/错误校验态、切换视觉预设与弹簧物理参数，并可一键复制生产级 TSX 源码。
- 整体气质：瑞士现代主义精密安全工艺——通透、锐利、触感分明，整页纯粹聚焦于验证码组件本身及其实时工作室控件。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：motion (MIT)、lucide-react (ISC)、@tailwindcss/vite (MIT)、@fontsource/outfit (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API 请求。
- 环境配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 以及 `build: { sourcemap: false }`。
  - 在 Vite 中启用 `@tailwindcss/vite`，并在 `src/styles/studio.css` 中声明 `@import "tailwindcss";`、浅色（Light）/暗黑（Dark）/玻璃态（Glass）三套工作室主题 CSS 变量，以及 `prefers-reduced-motion` 降级样式。
  - 在 `src/main.tsx` 中引入 `@fontsource/outfit`（500、600、700）、`@fontsource/inter`（400、500、600、700）与 `@fontsource/ibm-plex-mono`（400、500、600），确保所有字体本地自托管，零外部 CDN 请求。
  - 构建为真实的多文件模块化 React + TypeScript 应用（15+ 文件）：`src/content.ts`（集中维护品牌文案、有效演示码、预设配置与场景按钮）、`src/types/studio.ts`、`src/lib/sound.ts`（延迟初始化的 Web Audio API 机械按键轻响、退格低音、错误双音提示与通过和弦合成器）、`src/lib/physics.ts`（利落 Snappy / 弹跳 Bouncy / 丝滑 Silky 弹簧配置与错误震动关键帧）、`src/lib/code-generator.ts`（动态生成独立 `SpringOtpInput.tsx`、`Usage.tsx` 与 `Install & Tokens` 字符串）、`src/lib/syntax-highlight.ts`（纯 TypeScript 代码语法高亮器）、`src/hooks/useOtpController.ts`（焦点索引管理、方向键/Home/End/退格导航、智能整串粘贴波浪填充与异步模拟校验状态机）、`src/hooks/useReducedMotion.ts`、`src/components/StudioHeader.tsx`、`src/components/StudioStage.tsx`、`src/components/VerificationCard.tsx`、`src/components/SpringOtpInput.tsx`、`src/components/OtpSlot.tsx`、`src/components/ScenarioBar.tsx`、`src/components/ControlDock.tsx`、`src/components/CodeDrawer.tsx` 以及 `src/components/BrandSeal.tsx`。
  - 将全部品牌名称、演示验证码、脱敏收件地址与可复制示例代码标识符统一收口至 `src/content.ts`，修改提示词变量即可自动同步交互工作室与生成 TSX 片段。
  - 所有非跳转类交互元素均使用语义化 `<button type="button">` 或带 `e.preventDefault()` 的 `href="#"`，确保任何操作都不会导致页面刷新或相对目录跳转。

## 变量
- `[BRAND]` — 显示在校验卡片与 TSX 示例中的虚构品牌名（默认：「翠石认证」）。简短虚构产品或工作区名称
- `[VERIFY_HEADLINE]` — 位于 OTP 槽位上方的校验卡片主标题（默认：「验证工作区登录会话」）。3–8 字安全校验引导标题
- `[RECIPIENT_MASK]` — 显示在主标题下方的脱敏接收地址（默认：`m***n@beryl-id.example`）。使用虚构 `.example` 域名的脱敏邮箱或设备标识
- `[DEMO_VALID_CODE]` — 触发翡翠绿校验通过状态的 6 位参考验证码（默认：`482916`）。6 位纯数字；当槽位数切换为 4 或 8 时自动截取或补齐
- `[ACCENT_COLOR]` — 滑行聚焦光环与激活边框的主强调色 HEX 值（默认：`#0284C7`）。高对比度清晰聚焦强调色
- `[CREDIT]` — 在页脚保留一条指向 https://vibefather.ai/t/spring-otp-verification-input 的小号 "Template by VibeFather" 署名链接（默认：保留；删除此行可移除）

「页面与区块」中的示例文案按默认值编写。若你的变量值不同，请按相同长度、语气与结构重写每一处标题、段落、标签与图示内容；布局、配色、字体与动效保持与规范一致。
请将全部文案、素材路径与链接集中放在单一内容文件（例如 `src/content.ts`）并按区块键名组织，方便后续无需改动组件即可替换内容。

## 设计规范
### 色彩
- 瓷白画布 `#F3F5F9` — 默认通透工作室画布底色，叠加精密点阵网格
- 仪器纯白 `#FFFFFF` — 浅色模式下悬浮校验卡片与精密铣削数字槽位表面色
- 钴蓝天光 `#0284C7` — 主聚焦强调色（`[ACCENT_COLOR]`），用于滑行聚焦光环、激活光标与交互高亮
- 信号翡翠 `#10B981` — 校验通过状态的边框发光、庆贺扩散环与状态光晕
- 绯红珊瑚 `#F43F5E` — 错误验证码阻尼震动时的边框闪红、柔红光晕与重试提示
- 暗曜石金库 `#0A0D12` — 暗黑背景模式画布底色，搭配 `#131823` 抬升数字槽位
- 石墨深墨 `#0F172A` — 浅色画布上的高对比度数字字符、主标题与激活控件色
- 钢蓝柔灰 `#64748B` — 脱敏接收副标题、快捷键速查提示与等宽参数角标色

### 字体排印
- 展示标题：Outfit（OFL），字重 500/600/700
- 正文内容：Inter（OFL），字重 400/500/600/700
- 等宽数字：IBM Plex Mono（OFL），字重 400/500/600

### 布局与动效
- 间距体系：居中仪器工作室比例——顶部栏高 56px，宽敞核心画布（`min-h-[440px] sm:min-h-[490px]`）确保校验卡片与触感控件在桌面端首屏完整呈现，数字槽位间距 10px–14px（在 390px 移动端或 8 位模式下优雅收缩为 6px–8px），工作室容器最大宽 `max-w-[1120px]`。
- 圆角规范：工作室画布与校验卡片采用 24px；「金库瓷砖 Vault Tiles」采用 14px–16px，「悬浮胶囊 Floating Pills」采用 9999px 全圆角，「底轨刻度 Bottom Rail」采用 0px 底部细线槽位，「生物玻璃 Biometric Glass」采用 18px 磨砂光学玻璃格。
- 动效：数字弹入动画将每个新键入或粘贴的数字从 `scale: 0.45` 与 `y: +12px` 弹性弹出到位，支持切换物理手感预设（利落 Snappy：520/30、弹跳 Bouncy：380/18、丝滑 Silky：260/26）。
- 动效：单一共享 `layoutId="otp-focus-halo"` 发光聚焦环在连续输入、退格回退、点击切换及 `Left`/`Right`/`Home`/`End` 键盘漫游间平滑滑行。
- 动效：智能整串粘贴以每槽 45ms 错峰节奏依次填充，让粘贴的验证码以清晰波浪感跃入矩阵。
- 动效：错误验证码触发水平阻尼弹簧震动（`x: [0, -12, 11, -8, 6, -3, 0]`）并伴随短暂绯红槽位光晕；输入有效 `[DEMO_VALID_CODE]` 后经过 360ms 微光校验动画，绽放错峰翡翠绿波浪与扩散式 SVG 认证光环。
- 动效：程序化 Web Audio API 合成器生成细腻轻柔的差异化触感音效——输入数字时的利落机械轻响、退格时的柔和低沉闷响、错误时的短促双音提示，以及验证通过时的轻盈上行三和弦。
- 动效：全面遵守 `prefers-reduced-motion`，在减少动态效果偏好下自动替换为清晰利落的即时视觉状态切换，不触发震动或位移。
- 视觉图形：100% 矢量与 CSS 光学工艺——定制几何 `[BRAND]` 内联 SVG 盾形印章、利落 Lucide 图标、双色径向舞台氛围光（浅色模式为钴蓝天光 + 薄荷翡翠；玻璃态模式为深海极光渐变）、细腻 24px 工作室点阵网格，以及验证通过时的动态 SVG 放射光环。零位图照片。

## 页面与区块
### `[BRAND]` — 弹簧动态 OTP 验证码工作室（`index.html`）
1. **极简工作室顶栏** — 左侧展示几何内联 SVG 盾格标志、标题「弹簧动态 OTP 验证码输入框」与精巧等宽角标「Atomic UI」。右侧放置三项极简工作室控件：三态背景主题切换器（「浅色 Light」「暗黑 Dark」「玻璃态 Glass」）、程序化 Web Audio 音效开关（「音效开」/「静音」，带音量图标与翡翠绿状态圆点），以及可平滑切换底部代码抽屉的「查看 TSX」按钮。
   布局：通栏单行工作室顶栏（`h-14`、`px-4 sm:px-6`、`max-w-[1160px] mx-auto`），底部配细线分隔；在 390px 移动端自适应收紧，不换行不溢出。
   动效：背景主题切换器使用共享 `layoutId` 滑块；音效开关按下具备 0.95 阻尼回弹，取消静音时发出轻柔确认轻响。
2. **核心交互画布与居中 OTP 校验卡片** — 首屏正中聚焦呈现为 `[BRAND]`（默认「翠石认证」）打造的充裕比例校验卡片。卡片内部：顶行展示 `[BRAND]` 几何内联 SVG 安全印章与实时状态徽标（「等待输入」「校验中…」「已通过验证」或「验证码无效」）。下方为主标题 `[VERIFY_HEADLINE]`（默认「验证工作区登录会话」）与脱敏副标题「请输入发送至 `[RECIPIENT_MASK]` 的验证码」，并附可点击复制的参考码提示胶囊（「演示码：`[DEMO_VALID_CODE]` · 复制」），方便访问者一键复制并立即测试真实 `Cmd/Ctrl+V` 粘贴。视觉核心为交互式弹簧 OTP 输入矩阵：默认 6 枚充裕尺寸数字槽位（可通过控件切换 4 位或 8 位），支持可选中点分组横杠、滑行 `layoutId` 聚焦光环、柔和闪烁光标、等宽对齐数字（开启「掩码模式」时切换为弹簧安全圆点）、完整键盘导航（`0–9`、`Backspace`、`Delete`、`ArrowLeft`/`ArrowRight`、`Home`、`End`）以及剪贴板整串粘贴。填满当前有效码（基于 `[DEMO_VALID_CODE]`，4 位时截取前 4 位、8 位时追加 `25`）后，经 360ms 微光校验过渡至翡翠绿通过态——所有槽位点亮翡翠边框并依次波浪轻抬，伴随扩散式 SVG 成功光环与「会话已认证 — 重新体验」按钮；填满任意其他数字则触发绯红阻尼震动、带 `aria-live="assertive"` 的行内错误提示，且下次按键自动清空重输。卡片正下方画布内悬浮紧凑的「场景速测条」，含 4 枚一键测试按钮：「试通过码」「试错误震动」「模拟粘贴波」「清空」。
   布局：居中大圆角交互画布（`max-w-[1120px] mx-auto`、`min-h-[440px] sm:min-h-[485px]`、`p-4 sm:p-8`），支持浅色（`#F3F5F9` 瓷白 + `#BAE6FD` 钴蓝与 `#A7F3D0` 薄荷双径向光晕 + 24px 点阵）、暗黑（`#0A0D12` 暗曜石金库 + 青翠环境光）与玻璃态（深海极光网格渐变 `#0C4A6E` → `#0F766E` → `#1E1B4B` 衬托磨砂 `backdrop-blur` 玻璃格）。校验卡片居中排布（`w-full max-w-[540px]`、`rounded-3xl`、`p-6 sm:p-8`）。数字槽位桌面端为 56px×68px，在 390px 移动端或 8 位模式下优雅缩放至 44px×56px，始终单行齐整呈现且零横向滚动。
   动效：输入数字触发弹性跳入；聚焦光环借共享 `layoutId` 顺滑跨槽滑行；整串粘贴以每槽 45ms 波浪级联填充；错误态执行阻尼水平弹簧震动；通过态呈现错峰翡翠波浪、翡翠边框点亮与精巧 SVG 扩散光环。
3. **触感预设与实时属性控制坞** — 位于画布正下方的紧凑双行控制坞。第一行提供 4 套带微型样式预览的视觉预设：「金库瓷砖 Vault Tiles」（精密抬升瓷砖质感与钴蓝光环）、「悬浮胶囊 Floating Pills」（饱满全圆角胶囊凹槽与柔光景深）、「底轨刻度 Bottom Rail」（极简瑞士底部横线槽位配滑行钴蓝激活条）、「生物玻璃 Biometric Glass」（半透磨砂光学玻璃格配顶部高光棱线）。第二行提供 4 项实时交互属性控件：（1）「位数 Digits」分段选择（「4」「6」「8」）；（2）「弹簧手感」三段切换（「利落 Snappy」「弹跳 Bouncy」「丝滑 Silky」，实时展示刚度/阻尼等宽数值）；（3）「中点分组线」开关（控制中心短横分隔符显示）；（4）「掩码 PIN」开关（在等宽数字与动态安全圆点间即时切换）。
   布局：居中悬浮控制坞（`max-w-[1120px] mx-auto`、`mt-4`、`rounded-2xl`、`p-4`），桌面端为均衡 4 列属性排布，390px 移动端优雅折排为双列响应网格，触控区域充裕且零溢出。
   动效：预设与分段控件均以共享 `layoutId` 弹簧滑块切换；修改位数或分组分隔符时，OTP 槽位行布局平滑弹性重排。
4. **可折叠 TSX 源码工作台抽屉** — 锚定在控制坞正下方的底部代码抽屉，常驻显示顶栏（「React + Tailwind TSX」标题、当前属性摘要胶囊如「金库瓷砖 · 6 位 · 利落」、「展开代码」/「收起代码」切换按钮及一键「复制 TSX」按钮）。展开后包含 3 个标签页：（1）`SpringOtpInput.tsx`——完整独立、开箱即用的 React + TypeScript + Tailwind CSS + Motion 源码，随当前视觉预设、位数、分组分隔、掩码模式、弹簧物理参数与 `[ACCENT_COLOR]` 实时动态更新；（2）`Usage.tsx`——含 `[BRAND]` 校验状态与粘贴处理的简洁接入示例；（3）`Install & Tokens`——本地 npm 依赖安装命令（`npm install motion lucide-react`）与 CSS 自定义属性。所有代码片段内严格杜绝任何外部 CDN 链接。
   布局：`max-w-[1120px] mx-auto`、`mt-4`、`rounded-2xl` 暗色代码工作台（`#0B0F19`），配等宽行号边栏、纯 TypeScript 语法高亮配色，以及限定在 `<pre>` 容器内的横向滚动。
   动效：抽屉以平滑弹簧高度与透明度展开收起；点击复制后按钮弹跳切换为翡翠绿对勾态（「已复制！」），伴随可选柔和 Web Audio 谐音提示。
5. **极简工作室微页脚** — 单行静谧键盘交互图例，左侧展示「0–9 输入」「⌘V 整串粘贴」「← → 移动」「⌫ 回退」，右侧保留可选 `[CREDIT]` 链接。无年份、无版权日期、无营销冗余。
   布局：`max-w-[1120px] mx-auto`、`py-6 px-2`，弹性单行排布并自适应换行，采用克制等宽小号字样。
   动效：仅在可选署名链接悬停时呈现柔和透明度变化。

## 素材
- 字体：通过 npm 安装 `@fontsource/outfit`、`@fontsource/inter` 与 `@fontsource/ibm-plex-mono`，并在 `src/main.tsx` 中直接引入字重文件；严禁引用任何外部字体 CDN。
- 图标：安装 `lucide-react`（ISC 协议），用于状态徽标、音效开关、场景速测按钮、预设标识与复制确认反馈的 1.75px 线性图标。
- 图像：将 `[BRAND]` 几何安全印章与验证通过的翡翠绿径向扩散动效直接编写为内联 React SVG；零外部位图与外链媒体。

## 禁忌事项
- 严禁扩展为完整登录页、营销落地页、功能矩阵或多步骤认证流程——整站必须严格保持以居中弹簧动态 OTP 验证码输入框为核心的原子单组件工作室。
- 严禁在仓库源码、HTML、CSS、JS、注释乃至可复制的 TSX 代码字符串中写入任何外部 CDN URL（`cdn.jsdelivr.net`、`unpkg.com`、`cdnjs.cloudflare.com`、`esm.sh`、`fonts.googleapis.com`、`fonts.gstatic.com`）。
- 严禁在交互链接上使用 `href="./"`；所有非跳转操作统一使用语义化按钮或带 `event.preventDefault()` 的 `href="#"`，绝不刷新或离开工作室。
- 严禁在界面文案、脱敏邮箱、演示验证码标签或生成 TSX 代码中提及 VibeFather、任何竞品或任何真实金融科技/身份认证厂商名称（页脚可选 `[CREDIT]` 链接除外）。
- 严禁在工作室任何位置显示公历年份、具体日期或版权年份。
- 严禁加载外部 MP3/WAV 音频文件；所有可选机械轻响、错误提示音与校验和弦必须完全通过浏览器 Web Audio API 在首次用户手势后按需合成，并在顶栏配备无障碍静音开关。
- 严禁抄袭受限 UI 组件库源码（如 Aceternity UI、Tailwind Plus 等）或使用商用付费字体。
- 严禁通过 `clip-path` 或 `opacity: 0` 滚动观察器隐藏核心组件；OTP 输入工作室必须在首屏渲染时即完全可见并可直接键入交互。
- 严禁在生产构建中输出 Source Map（`build.sourcemap: false`），并确保在 1440×900 桌面端与 390×844 移动端均实现零控制台报错与零横向溢出。

---
— 提示词由 VibeFather 提供 · https://vibefather.ai/t/spring-otp-verification-input · CC BY-NC 4.0（仅限非商用；商业使用需购买 VibeFather Pro 许可）· 下架申诉：https://vibefather.ai/takedown
