> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 暖纸火漆期刊订阅卡片

请严格按照下方规范构建此站点。将 [VARIABLES] 替换为你自己的内容，其余设计、交互与工程细节保持完全一致。

## 简介
面向 [BRAND] 的纯净画廊舞台（Pure Studio Stage）独立 UI 组件，居中置于均匀纯色暖亚麻羊皮纸画布（#F5F1E8）之上，全屏零常驻页头、零导航栏、零营销文案、零侧边栏与零页脚。舞台中央呈现一枚高转化编排感期刊订阅卡片，落于触感象牙棉纸信笺（`#FCFBF7`）之上，点缀手绘赤陶火漆印章 SVG 徽记（`#C2593F`）、雅致衬线主标题「[NEWSLETTER_TITLE]」、3 枚可选频率与主题标签（「每周随笔」「设计规范」「案例手记」，默认勾选 2 枚使首屏即显饱满状态）、支持实时格式校验反馈的顺滑邮箱输入框（附轻巧一键示例邮箱填充胶囊，方便即时体验），以及提交后原地展现的仪式感火漆封缄信封确认动效（展示浮雕赤陶火漆、已订阅邮箱、所选主题与清晰重置按钮，伴随轻柔的手势解锁 Web Audio 纸张折合与火漆盖章声）。静音开关、Controls 参数弹层（火漆纹章样式切换、一键示例填充、重置卡片）与可一键复制的 shadcn/Tailwind + React TypeScript 代码抽屉统一收纳于右下角一枚默认折叠的悬浮胶囊内，其外层 `fixed` 容器必须携带 `data-vf-stage-chrome` 属性。

- 目标受众：使用 React 与 Tailwind CSS 打造高转化暖纸期刊订阅卡片的独立创作者、设计工作室、数字出版物与 SaaS 增长团队。
- 核心目标：在纯粹的 `#F5F1E8` 暖亚麻画布中央呈现一枚典藏级暖纸期刊订阅卡，让切换主题芯片、实时校验邮箱以及触发赤陶火漆封缄确认动效与柔和盖章声既富有个人温度又极具转化力。
- 整体调性：暖亚麻信笺工艺、克制编排极简主义、赤陶火漆温润质感与实体活版印刷克制美学。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：react (MIT)、react-dom (MIT)、lucide-react (ISC)、tailwindcss (MIT)、@tailwindcss/vite (MIT)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中引入自托管字体 `@fontsource/cormorant-garamond`（500, 600, 700）、`@fontsource/inter`（400, 500, 600）与 `@fontsource/ibm-plex-mono`（400, 500）；零外部 CDN 链接。
  - 组织清晰模块化目录：`src/content.ts`、`src/types/newsletter.ts`、`src/lib/paperAudio.ts`、`src/lib/exportTsx.ts`、`src/hooks/useReducedMotion.ts`、`src/components/WaxSealEmblem.tsx`、`src/components/StampedConfirmationView.tsx`、`src/components/WarmPaperNewsletterCard.tsx`、`src/components/StageCornerChrome.tsx`、`src/components/ControlsPopover.tsx`、`src/components/CodeDrawer.tsx`、`src/App.tsx`、`src/main.tsx`、`src/index.css`。
  - 关键要求：将右下角悬浮控制胶囊外层容器（含静音开关、Controls 弹层触发器与 Code 抽屉触发器）固定定位于 `fixed bottom-4 right-4`（距边 16px），并务必在该外层 `fixed` 包装元素上标注精确 HTML 属性 `data-vf-stage-chrome`，以便缩略图与悬停预览视频自动隐藏角落控制栏，同时在线演示保持 100% 可交互。
  - 外层 100dvh 舞台画布严格保持均匀纯色 `#F5F1E8`，严禁出现触及视口边缘的纸纹边框、阴影暗角或边缘渐变。
  - 在 `src/components/WaxSealEmblem.tsx` 中精绘原创有机浮雕赤陶火漆印章 SVG 徽记（`#C2593F` 主体配窑烧暗影外环 `#9B3F28`、细腻高光边线 `#DC7D65`、内凹印圈与极简几何花押纹章——绝无真实商标）。表单态下于卡片右上角精致呈现 44px 紧凑火漆印；提交确认态下舒展为 64px 视觉焦点火漆印章，稳稳封缄 SVG 信封折页。
  - 在卡片内嵌入 3 枚可选频率/主题芯片：「每周随笔」（周日送达，默认选中）、「设计规范」（双周送达，默认选中）与「案例手记」（月度送达，可自由切换）。保持至少选中 1 项（或全取消时给予温和提示），点击芯片平滑切换暖赤陶描边与浅晕底色（`#C2593F` / `#FAF0EC`），伴随轻脆纸片微响。
  - 为邮箱输入框（`name@domain.tld`）实现丝滑实时格式校验：留空时呈安静中性墨色，仅在失焦或提交不完整邮箱后呈现克制赤陶描边与轻声提示（「请输入完整邮箱地址」），输入合法邮箱瞬间亮起鼠尾草绿校验点（`#3F6A52`）。在输入框正下方配一枚极克制的一键示例填充胶囊（「试试 clare@monograph.studio」），便于访客与审核者一键触发火漆封缄动画（零后端提交）。
  - 提交合法邮箱后，在同一张卡片尺寸内无缝过渡（零突兀跳动）至 `StampedConfirmationView.tsx`：SVG 几何信封折盖柔和向下合拢覆于暖乳白信纸上，浮雕赤陶 `#C2593F` 火漆印章以触感弹簧过冲节奏（380ms `scale 1.32 -> 0.96 -> 1.0`）盖落封口，同步奏响柔和 Web Audio 纸张折合与沉稳火漆盖章声。页面展示确认标题（「已封缄待投递」）、已订阅邮箱、所选主题标签与利落「修改或重置」按钮，可顺滑切回订阅表单。
  - 在 `src/lib/paperAudio.ts` 中纯用 Web Audio API 合成（零外部音频文件，严格由用户首次交互手势解锁）：切换主题芯片触发清脆微弱卡纸轻弹声（1800Hz 带通滤波 18ms 短促粉红噪声）；提交触发温润两段式封缄音（90ms 柔和纸张折合摩擦声，间隔 70ms 接柔和阻尼 140Hz 赤陶火漆落印闷响）。
  - 确保 `WarmPaperNewsletterCard.tsx` 与 `StageCornerChrome` 彻底解耦，使代码抽屉可一键复制干净独立的 shadcn/Tailwind + React TypeScript 组件代码。

## 变量
- [BRAND] — 虚构独立出版品牌名（默认：「经纬印社」）。用于页面标题、卡片眉标与导出 TSX 文件头的虚构独立出版工作室名。
- [NEWSLETTER_TITLE] — 期刊订阅卡主标题（默认：「静物工艺通讯」）。卡片顶部雅致 Cormorant Garamond 衬线主标。
- [DISPATCH_TAG] — 信笺期号徽标（默认：「LETTER NO. 18 · FREE」）。紧凑等宽信笺期次标注（严禁公历年份）。
- [CTA_LABEL] — 订阅主按钮文案（默认：「订阅通讯」）。位于邮箱输入框旁的赤陶主行动按钮文字。
- [CREDIT] — 在页脚保留细小的「Template by VibeFather」署名链接至 https://vibefather.ai/t/warm-paper-newsletter-card（默认：是；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、调性与结构改写全部标题、段落、标签与画面文案，同时完整保留布局、配色、字体与动效规范。
将全部文案、资源路径与链接集中维护在单一内容文件中（例如 `src/content.ts`），按区块键名组织，方便后续无需改动组件即可快速替换。

## 设计规范
### 色彩
- 暖亚麻羊皮纸 `#F5F1E8` — 默认 100dvh 均匀纯色画廊舞台画布
- 棉纸象牙信笺 `#FCFBF7` — 居中编排感期刊订阅卡片与角落控制胶囊底面
- 压纹亚麻浅槽 `#F1ECE1` — 邮箱输入框底色、未选主题芯片与信封内衬底色
- 毛边极细纸线 `#DFD7C8` — 1px 信笺卡片边框、编排分隔细线与输入框边框
- 浓缩活版墨 `#211B17` — 编排衬线标题、输入文字与激活芯片文案（对比度 >14:1）
- 暖赭次级墨 `#6B5F54` — 副标题、读者体量说明、占位符与辅助提示（对比度 >5.5:1）
- 赤陶火漆印 `#C2593F` — 标志性火漆 SVG 徽记、订阅主按钮、激活芯片边框与聚焦强调
- 窑烧印影深红 `#9B3F28` — 火漆印凹雕外环层次与主按钮悬停深色
- 赤陶浅晕衬底 `#FAF0EC` — 已选频率/主题芯片柔和暖色填充
- 鼠尾草绿校验 `#3F6A52` — 实时合法邮箱校验绿点与克制已验证提示

### 字体排版
- 期刊编排主标题与火漆封缄确认标题：Cormorant Garamond (OFL)，字重 500/600/700
- 主题芯片、邮箱输入框、订阅按钮与 Controls 界面：Inter (OFL)，字重 400/500/600
- 信笺期号、读者订阅体量、示例邮箱与 TSX 代码：IBM Plex Mono (OFL)，字重 400/500

### 布局与动效
- 间距规范：全屏 100dvh 居中弹性画廊舞台，将一枚典藏感暖纸期刊订阅卡正中置于充裕 `#F5F1E8` 亚麻留白中。桌面端卡片宽 `clamp(440px, 40vw, 520px)`，信笺内边距 28px，微细活版内框线，顶部标题配 44px 赤陶火漆印章，3 枚触感主题芯片（间距 8px），利落同行邮箱输入与订阅按钮（触控高 ≥46px）及克制频次底注；390×844 手机端宽 `calc(100vw - 24px)`，订阅按钮通栏叠排、芯片优雅换行且 0px 水平溢出；右下角控制胶囊严格固定于距边 16px（`bottom-4 right-4`）。
- 圆角规范：暖纸信笺外壳 18px 圆角配 1px 毛边细线与柔和暖调影棚阴影；邮箱输入框与订阅按钮 10px 圆角；可选主题芯片与右下角控制胶囊均为 9999px 全圆角。
- 动效：主题芯片切换：180ms 柔和赤陶底晕与细线过渡，伴随轻脆卡纸微响。
- 动效：实时邮箱格式校验：邮箱合法瞬间以 160ms 从容显现鼠尾草绿校验徽标。
- 动效：火漆封缄信封确认：提交后 SVG 信封折盖在 280ms 内柔顺合拢，赤陶火漆以 380ms 物理弹簧过冲（`scale 1.32 -> 0.96 -> 1.0`）稳落封口并奏响柔和 Web Audio 盖章声。
- 动效：减弱动态兼容：遵循 `prefers-reduced-motion: reduce`，表单与确认态干净切换，不触发火漆弹跳或折盖旋转。
- 视觉素材：100% 纯代码定制赤陶火漆 SVG 徽记、几何 SVG 信封折盖插画、活版分隔细线与 Lucide 矢量图标——零外部图片或 CDN 请求。

## 页面与区块
### [BRAND] — 暖纸火漆期刊订阅卡片 (`index.html`)
1. **暖亚麻羊皮纸画廊舞台** — 全视口均匀纯色暖亚麻羊皮纸画布（`#F5F1E8`），零常驻导航栏、零营销首屏文案、零侧边栏、零页脚、零 VibeFather 署名文字，正中优雅呈现暖纸火漆期刊订阅卡片并保留充裕留白。
   布局：`min-h-[100dvh] w-full bg-[#F5F1E8] flex items-center justify-center p-3 sm:p-8 overflow-x-hidden relative`。
   动效：静止均匀纯色 `#F5F1E8` 暖亚麻背景，边缘零纸纹或暗角。
2. **编排信笺顶栏与赤陶火漆印章** — `#FCFBF7` 棉纸卡片上部区域，左侧排布等宽「[BRAND] · [DISPATCH_TAG]」眉标、雅致 Cormorant Garamond 衬线标题「[NEWSLETTER_TITLE]」与凝练两行编排导语（「关于触感界面、隽永排版系统与慢软件的手记——14,800 位创作者共同订阅」），右侧搭配 44px 手绘赤陶 `#C2593F` SVG 火漆徽记。
   布局：`flex items-start justify-between gap-4 pb-5 border-b border-[#DFD7C8]`。
   动效：悬停浮雕赤陶火漆时轻盈微倾 `3deg`。
3. **可选频率与主题标签组** — 卡片中段「选择订阅栏目」交互选择行，陈列 3 枚触感信笺芯片：「每周随笔」（默认选中）、「设计规范」（默认选中）与「案例手记」（自由切换）。已选芯片点亮赤陶 `#C2593F` 边框、暖晕底色 `#FAF0EC` 与精致对勾。
   布局：`my-5 flex flex-col gap-2.5`；芯片组 `flex flex-wrap gap-2`。
   动效：180ms 柔暖浅晕过渡与手势解锁微弱卡纸提示音。
4. **实时校验邮箱栏与火漆封缄确认态** — 下方转化区承载顺滑邮箱输入框（含鼠尾草绿 `#3F6A52` 实时合法校验点、仅在交互后提示的温和格式提醒，以及轻巧一键示例胶囊「试试 clare@monograph.studio」）与赤陶「[CTA_LABEL]」主按钮。提交后在同一卡片尺寸内丝滑切换为火漆封缄确认态：合拢的 SVG 亚麻信封折盖由赤陶火漆纹章封口，展示确认标题、订阅邮箱与栏目摘要及利落「重置表单」按钮。
   布局：`flex flex-col gap-2.5`；输入与按钮行 `flex flex-col sm:flex-row gap-2.5`。
   动效：280ms SVG 信封折盖合拢 + 380ms 赤陶火漆弹簧落印 + 柔和 Web Audio 纸张盖章声。
5. **右下角舞台控制胶囊、参数弹层与可复制 TSX 抽屉（`data-vf-stage-chrome`）** — 严格固定于 `fixed bottom-4 right-4`（距边 16px），外层 `fixed` 容器必须携带精确 HTML 属性 `data-vf-stage-chrome`。默认折叠为一枚极简棉纸象牙悬浮胶囊（高 38px，边框 `#DFD7C8`，`bg-[#FCFBF7]/95 backdrop-blur-md`），包含三个触发器：音频静音/开启（Volume2/VolumeX）、「Controls」（SlidersHorizontal）与「Code」（Code2）。点击「Controls」展开雅致信笺弹层，支持一键切换「预览封缄态」、选择火漆纹章（「花押」/「枝叶」/「星芒」）或「重置卡片」；点击「Code」从右侧滑出代码抽屉，展示干净独立、一键可复制的 shadcn/Tailwind + React TypeScript 组件代码（`WarmPaperNewsletterCard.tsx`）。
   布局：外层包装含 `data-vf-stage-chrome` 且 `fixed bottom-4 right-4 z-30`；Controls 弹层 `fixed bottom-[62px] right-4 w-[296px] max-w-[calc(100vw-24px)]`；Code 抽屉 `fixed inset-y-0 right-0 w-full max-w-[540px] z-50`。
   动效：180ms 弹层缩放淡入与 240ms 代码抽屉滑出，支持 Escape 与点击外部关闭。

## 素材
- icon：通过 npm 安装 `lucide-react`（ISC 协议）提供勾选、信封提示、重置、静音与角落控制栏图标（Check、Mail、Sparkles、RotateCcw、Volume2、VolumeX、SlidersHorizontal、Code2、Copy、X、ArrowRight）。
- font：在 `src/main.tsx` 中通过 `@fontsource/cormorant-garamond`（OFL-1.1）、`@fontsource/inter`（OFL-1.1）与 `@fontsource/ibm-plex-mono`（OFL-1.1）自托管字体，零外部字体请求。

## 禁忌事项
- 严禁省略右下角悬浮控制栏外层 `fixed` 容器（`fixed bottom-4 right-4`）上的精确 HTML 属性 `data-vf-stage-chrome`。
- 严禁在居中暖纸火漆期刊订阅卡片之外渲染任何常驻顶部导航栏、刊头报眉、营销首屏文案、侧边栏或页面页脚。
- 严禁在 `#F5F1E8` 暖亚麻画布边缘绘制触边纸纹边框、咖啡渍或暗角阴影；外层视口必须严格保持均匀纯色 `#F5F1E8`。
- 严禁在在线界面中渲染任何「VibeFather」或「Template by VibeFather」署名文字、徽章或链接——本纯净舞台独立组件不渲染 [CREDIT]。
- 严禁在信笺卡片任意位置显示公历年份（如 2024、2025、2026）或绝对日历日期。
- 严禁向任何外部后端或第三方邮件服务提交表单；所有订阅状态须 100% 在本地 React 中完成。
- 严禁加载外部音频文件、图片、CDN 字体或外部网络请求；须严格通过手势解锁 Web Audio API 合成柔和纸张盖章声，本地打包字体，Vite 须配置 `base: './'` 与 `build.sourcemap: false`。
- 严禁在 390×844 手机端或 1440×900 桌面端出现水平溢出或按钮裁切。
- 严禁在 `WarmPaperNewsletterCard.tsx` 或导出的一键复制 TSX 代码中导入任何演示外框组件。

---
— Prompt by VibeFather · https://vibefather.ai/t/warm-paper-newsletter-card · CC BY-NC 4.0（非商业用途；商用需 VibeFather Pro 授权）· 申诉移除：https://vibefather.ai/takedown
