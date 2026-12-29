> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

## 纯净极简单品展示舞台（最高优先级视觉与架构规范）
- **全屏极简纯色画布**：首屏加载时（桌面端 1440×900 与移动端 390×844）铺满 100dvh 的纯粹极黑画布（#040507），仅在玻璃按钮背后保留克制柔和的菲涅尔光晕。
- **零干扰居中主角（杜绝工具台杂讯）**：画面正中央只放大陈列**这一个可交互原子组件本体**（占画面视觉重心 55%～68%，四周留足高级呼吸留白）。首屏**不要**放通栏顶部导航条，**不要**铺开多排预设与滑块控制面板，**不要**展开底部代码条，**绝对不要**出现任何页脚或 "Template by VibeFather" 字样。
- **角落极简折叠胶囊**：仅在右下角放置一枚克制轻盈的半透明悬浮胶囊（`Controls` 调参 + `Code` 源码按钮，高度 ≤ 40px，默认收起）。点击 `Controls` 弹出轻盈玻璃浮层（含唯一统一材质/主题切换、实时参数调节与点击触发式音效开关）；点击 `Code` 滑出极简源码抽屉，支持一键复制自包含的 React 19 + Tailwind CSS v4 TSX（零外部 CDN 链接）。

---

# 镜面光学玻璃交互按钮

请严格按照以下规范构建该网站。将文中的 `[VARIABLES]` 替换为你自己的内容，其余设计、布局、动效与工程约束保持完全一致。

## 简介
这是一个面向 `[BRAND]` 的单页原子化 UI 组件工坊，整个视口聚焦于一枚旗舰级交互主行动按钮（CTA）。画布首屏居中呈现一枚大比例光学玻璃按钮，结合光标追踪菲涅尔边缘折射高光、流体阻尼按压深度与空闲/加载/成功三态丝滑形变，并配备四种可切换材质表面、极简实时属性微调条、纯 Web Audio API 合成的触觉微音效，以及底部可折叠的 React / Tailwind CSS v4 / shadcn TSX 一键复制抽屉。

- 目标受众：需要一枚高质感旗舰 CTA 按钮的前端工程师、设计工程师与产品设计师，可在工坊中实时微调参数并一键复制进 React 与 Tailwind v4 代码库。
- 核心目标：让访问者在首屏即刻上手体验光学折射边缘、真实按压阻尼与异步状态形变，在三种画布背景下横向对比四种表面材质，实时调试核心属性，并一键复制零外部 CDN 的 shadcn 风格 TSX 代码。
- 气质与语气：精密、具触感、工业级组件工坊的克制明晰——冷静笃定、零营销废话，每一个微标签皆服务于交互本身。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS v4
- 依赖库：react (MIT), react-dom (MIT), lucide-react (ISC), @tailwindcss/vite (MIT), clsx (MIT), tailwind-merge (MIT), @fontsource-variable/space-grotesk (OFL-1.1), @fontsource-variable/plus-jakarta-sans (OFL-1.1), @fontsource-variable/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API 调用。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `@vitejs/plugin-react` 与 `@tailwindcss/vite`，设置 `base: './'` 以及 `build: { sourcemap: false, minify: 'esbuild' }`，确保 `dist/` 完全自包含并兼容相对路径托管。
  - 在 `src/main.tsx` 中引入 `@fontsource-variable/space-grotesk`、`@fontsource-variable/plus-jakarta-sans` 与 `@fontsource-variable/jetbrains-mono`，并在 `src/index.css` 中通过 Tailwind v4 `@theme` 映射到 `--font-display`、`--font-sans` 与 `--font-mono`。
  - 构建清晰的模块化多文件工程架构，至少拆分 15 个职责单一的源文件：`src/main.tsx`、`src/App.tsx`、`src/index.css`、`src/content.ts`、`src/types/button.ts`、`src/lib/cn.ts`、`src/lib/materials.ts`、`src/lib/sound.ts`、`src/lib/code-generator.ts`、`src/hooks/usePointerOptics.ts`、`src/hooks/useButtonLifecycle.ts`、`src/hooks/useReducedMotion.ts`、`src/components/SpecularActionButton.tsx`、`src/components/StudioHeader.tsx`、`src/components/StudioStage.tsx`、`src/components/ControlDock.tsx` 与 `src/components/CodeDrawer.tsx`。
  - 将全部默认品牌文案、按钮状态标签、材质说明与提示语集中管理在 `src/content.ts` 中，替换变量即可同步更新整站工坊与生成的代码片段。
  - 在 `src/index.css` 中实现光学菲涅尔边缘 CSS 自定义属性（`--pointer-x`、`--pointer-y`、`--rim-angle`、`--fresnel-strength`）与关键帧动画（轨道进度环描边、对勾路径绘制、微星芒散射、焦散光扫过），并提供完整的 `@media (prefers-reduced-motion: reduce)` 降级方案。
  - 仅通过浏览器原生 Web Audio API 在 `src/lib/sound.ts` 中纯代码合成细腻触觉音效（振荡器叠加短促滤波白噪实现机械按压段落感，高 Q 值轻脆滴答用于悬停/切换，柔和双正弦五度和弦提示成功态）。仅在用户首次手势后延迟初始化 `AudioContext`，并严格遵守顶栏静音开关。
  - 在 `src/lib/code-generator.ts` 中根据当前实时状态（材质、尺寸、标签文案、菲涅尔强度、强调色）动态生成可复制的 TSX、调用示例与 CSS Token 代码，代码字符串内部严禁出现任何外部 CDN URL 或硬编码平台名称。

## 变量
- [BRAND] — 极简顶栏中展示的工坊或产品品牌名（默认：「棱镜云」）。请使用虚构的软件、音频、硬件或设计工具品牌名称。
- [CTA_LABEL] — 按钮默认空闲状态文案（默认：「发布版本」）。2 至 4 个利落的行动词，展示在核心按钮内部。
- [LOADING_LABEL] — 按钮进入加载形变状态时的提示文案（默认：「校验构建中」）。与 `CTA_LABEL` 呼应的简短进行时短语。
- [SUCCESS_LABEL] — 按钮形变为确认成功状态时的提示文案（默认：「版本已上线」）。配合动画 SVG 对勾展示的简短完成短语。
- [ACCENT_HEX] — 用于菲涅尔高光与激活控件的棱镜主强调色 HEX 值（默认：`#2563EB`）。请选用在浅色与深色画布上均具高识别度的饱和宝石色或电光色。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/specular-glass-action-button（默认：保留；删除本行即可移除）

下方「页面与区块」中的文案按默认值编写。如果你的变量值不同，请按相同长度、语气与结构重写每一处标题、标签与示例文案；版式、配色、字体与动效规范保持不变。
请将全部文案、路径与链接集中维护在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需改动组件即可整体替换内容。

## 设计规范
### 色彩
- 黑曜石舞台 `#080B14` — 深靛蓝基调的暗色工坊主画布背景
- 釉瓷工坊 `#F2F5FA` — 叠加微细建筑点阵网格的浅色工坊画布底色
- 电光钴蓝 `#2563EB` — 核心菲涅尔镜面边缘高光与激活控件主强调色（`[ACCENT_HEX]`）
- 棱镜青 `#06B6D4` — 辅助折射焦散边色与液态玻璃内缘高光
- 拉丝黄铜 `#D4A64A` — 拉丝黄铜材质的暖缎面金属基底与边缘高光
- 瑞士朱红 `#E11D48` — 瑞士纸张材质的利落机械指示圆点强调色
- 翠绿确认 `#10B981` — 成功形变态的确认光晕、SVG 对勾描边与复制成功反馈
- 墨岩灰 `#0F172A` — 浅色画布与瑞士纸张表面上的高对比度主文字色

### 字体排印
- 展示标题与按钮标签：Space Grotesk Variable (OFL)，字重 500/600/700
- 工坊界面与属性控件：Plus Jakarta Sans Variable (OFL)，字重 400/500/600
- 代码抽屉与光学遥测读数：JetBrains Mono Variable (OFL)，字重 400/500

### 布局与动效
- 间距：舒展的单屏工坊构图——顶部 56px 精简栏，居中自适应主舞台（桌面端 `min-height: 460px`，移动端 `320px`），为核心按钮四周留足至少 110px 呼吸空间；悬浮控件胶囊之间保持 16px 间距，底部收敛为可折叠代码抽屉。
- 圆角：旗舰按钮在液态玻璃、黑曜石辉光与拉丝黄铜三种材质下采用全光学胶囊几何（`9999px`），切换至瑞士纸张时刻意转为利落的 10px 建筑硬朗倒角；悬浮控制坞采用 16px 外圆角搭配 `9999px` 内胶囊。
- 动效：光标追踪菲涅尔边缘高光与轻微磁吸位移（最大 ±6px 平移）经由 `requestAnimationFrame` 弹簧插值平滑驱动（刚度 0.18，阻尼 0.78），呈现如物理惯性般的顺滑跟随。
- 动效：具重量的按压段落反馈在 90ms `cubic-bezier(0.2, 0, 0, 1)` 内将按钮压缩至 `scale(0.965)` 与 `translateY(2px)`，松开时伴随轻盈弹簧回弹。
- 动效：空闲、加载（SVG 轨道进度弧 + 周圈流动微光）与成功（SVG 路径绘制对勾 + 6 枚微细径向星芒刻线）三态在 340ms `cubic-bezier(0.22, 1, 0.36, 1)` 内平滑形变并维持稳定视觉重心。
- 动效：4 个材质切换胶囊与 3 种画布背景模式均配备弹簧滑移激活指示胶囊。
- 动效：所有动画严格遵循 `prefers-reduced-motion: reduce`，在减弱动态模式下关闭磁吸漂移、焦散扫光与弹簧回弹，同时保留清晰的焦点环与瞬时状态切换。
- 视觉与图像：100% 纯代码精密绘制——多层 CSS 镜面遮罩、径向/锥形菲涅尔光影渐变、内联 SVG 拉丝金属噪点滤镜、矢量轨道进度环、路径绘制对勾及 Lucide 图标，零外部位图。

## 页面与区块
### [BRAND] — 镜面光学玻璃交互按钮工坊 (`index.html`)
1. **极简工坊顶栏** — 左侧组合：18x18 自定义几何 SVG 棱镜品牌标志（锚点使用 `href="#"`）、`[BRAND]` 品牌字标、细分隔斜线与「镜面光学按钮」标识。右侧组合：三段式画布背景切换器（`浅色`、`暗色`、`渐变`——默认选中 `渐变`，使液态玻璃折射在首屏即刻惊艳呈现）、Web Audio 触觉音效开关（使用 `Volume2` / `VolumeX` Lucide 图标，首次手势后启用）以及控制底部代码抽屉展开收起的精简 `</> TSX` 按钮。
   布局：顶置全宽通透导航栏（最大宽度 1180px 居中，高度 56px，移动端水平内边距 20px，桌面端 32px），采用 `flex justify-between items-center` 紧凑胶囊编排，桌面端单行排布，390px 移动端优雅换行且零横向溢出。
   动效：背景切换器内置平滑滑移指示胶囊；音效按钮按压时具 0.94 缩放手感并在开启态触发清脆 Web Audio 轻响。
2. **首屏原子组件核心舞台** — 占据首屏核心视野的唯一视觉主角：一枚大比例实时可交互的 `SpecularActionButton`（默认 `LG` 尺寸，最小高度 60px，水平内边距 36px，17px Space Grotesk 600 字重）。舞台框右上角设有一枚克制的实时光学坐标微标（如 `Fresnel 142° · 82%`），随光标在按钮表面滑行柔和更新；按钮下方仅保留一行 12px 柔和操作提示：「滑动表面追踪菲涅尔边缘高光 · 点击触发 空闲 → 加载 → 成功 状态形变」。完整还原四种差异鲜明的表面材质：（1）`液态玻璃（Liquid Glass）`——多层磨砂半透明光学玻璃叠加 `backdrop-blur`、棱镜青/钴蓝菲涅尔亮边、内部斜向焦散扫光与深邃柔和接触阴影；（2）`黑曜石辉光（Obsidian Glow）`——缎面碳黑胶囊搭配电光钴蓝至青色阳极氧化边缘辉光及通透内高光倒角；（3）`瑞士纸张（Swiss Paper）`——具纸感重量的棉白建筑按钮（`#FBFBF9`）、锐利 `#0F172A` 1.5px 描边、瑞士朱红 `#E11D48` 状态指示点与机械 4px 底部硬偏移阴影（按压时物理压低至 1px）；（4）`拉丝黄铜（Brushed Brass）`——定向缎面香槟金金属渐变叠加内联 SVG 发丝拉丝肌理、深青铜墨色字标与日光镜面扫光。点击即运行真实异步周期：`[CTA_LABEL]`（空闲）→ `[LOADING_LABEL]` 伴随旋转 SVG 轨道进度弧（1.4s）→ `[SUCCESS_LABEL]` 伴随路径绘制 SVG 对勾与径向星芒微爆（1.8s）→ 平滑回归空闲态。
   布局：居中舞台容器（最大宽度 960px，`rounded-3xl` 工坊舞台框，叠加微细点阵纹理并随所选背景切换氛围光场：渐变模式下呈现钴蓝/青色/靛蓝棱镜极光，浅色模式为纯净建筑釉瓷点阵，暗色模式为深邃聚光晕影）。充裕的垂直居中留白确保按钮主体与材质切换栏在 1440×900 桌面端与 390×844 移动端均完整呈现于首屏内。
   动效：连续 RAF 平滑光标追踪实时写入菲涅尔高光角度、内部焦散偏移与 ±6px 磁吸微拉 CSS 变量；按压压缩至 0.965 并瞬时收紧底部阴影；三态切换图标丝滑交叉淡入淡出且平滑过渡胶囊宽度，无布局抖动。
3. **材质切换栏与实时属性微调条** — 紧贴舞台核心下方堆叠的两排精致悬浮控件。第一排「材质表面胶囊」：4 枚触觉材质切换胶囊（`液态玻璃`、`黑曜石辉光`、`瑞士纸张`、`拉丝黄铜`），每枚前置 12px 圆形实物色样点直观反映表面质感。第二排「极简实时属性条」（严格限定 4 项）：（1）`尺寸` 分段选择器（`SM` / `MD` / `LG` / `XL`）；（2）`标签` 内联文本输入框，默认填充 `[CTA_LABEL]`，支持实时改写按钮文字；（3）`菲涅尔强度` 滑动条（`0%`–`100%`，默认 `82%`），实时调节边缘辉光亮度与磁吸牵引强度；（4）`状态模式` 选择器（`自动周期` / `空闲` / `加载` / `成功`），既支持点击自然走完异步形变，也可锁定任意状态细看光学细节。
   布局：居中悬浮磨砂控制坞（最大宽度 880px，配色随当前画布背景自适应）。材质胶囊桌面端单排居中（390px 移动端转为整齐 2×2 网格）；4 项属性控件桌面端呈均衡 4 列条状，390px 移动端自适应为 2 列/堆叠布局，所有触控目标高度 >= 44px。
   动效：切换材质时核心按钮触发细腻光学微闪并伴随 Web Audio 切换清响；拖动菲涅尔滑块时锥形亮边实时增强或柔和衰减。
4. **底部可折叠代码与 shadcn TSX 抽屉** — 锚定于工坊底部的精简代码抽屉，初始默认收起为 52px 高的质感工具条（展示 `</> React · Tailwind v4 · shadcn TSX`、当前材质与尺寸状态徽章、一键 `复制 TSX` 主按钮及 `已复制` 翠绿对勾反馈、`展开代码` 切换按钮），确保首屏完全由核心按钮舞台主导。点击展开后展示清晰语法高亮的 3 标签代码面板：（1）`SpecularActionButton.tsx`（完整开箱即用的 TypeScript + Tailwind v4 + shadcn 风格组件，包含 `cn()` 与 `forwardRef`）；（2）`Usage.tsx`（随当前材质、尺寸、文案与菲涅尔强度实时联动的极简调用 JSX）；（3）`tokens.css`（完整关键帧与光学变量样式，零外部远程导入）。抽屉下方附单行克制工坊注脚（`[BRAND] · 触觉交互组件工坊`，若加链接仅用 `href="#"`，绝不出现公历年份）。
   布局：居中容器（最大宽度 960px，底部留白 28px），采用 CSS `grid-rows`（`0fr` 至 `1fr`）丝滑折叠展开。代码区最大高度 380px，配细腻自定义滚动条、行号与 `JetBrains Mono Variable` 等宽字体，移动端横向滚动严格限制在代码容器内，确保 390px 整页零溢出。
   动效：300ms `cubic-bezier` 平滑抽屉展收、箭头图标旋转及复制按钮翠绿成功态形变。

## 素材
- font：通过 npm 包 `@fontsource-variable/space-grotesk` (OFL-1.1)、`@fontsource-variable/plus-jakarta-sans` (OFL-1.1) 与 `@fontsource-variable/jetbrains-mono` (OFL-1.1) 自托管，在 `src/main.tsx` 中本地引入。严禁加载任何远程字体样式表。
- icon：通过 `lucide-react` (ISC) 提供界面控制图标（`Sun`、`Moon`、`Sparkles`、`Volume2`、`VolumeX`、`Code2`、`Copy`、`Check`、`ChevronDown`、`ArrowRight`、`RotateCcw`、`SlidersHorizontal`）；自定义内联 SVG 绘制棱镜品牌标志、轨道加载弧、动画对勾描边及成功态径向星芒。
- image：无需任何外部位图图片。所有光学玻璃焦散、点阵工坊网格、氛围极光光场与拉丝黄铜微肌理均由纯 CSS 与内联 SVG 滤镜生成，并将所用依赖包与自托管字体记录至 `ASSETS.md`。

## 禁忌事项
- 严禁在 HTML、CSS、TypeScript、注释乃至代码抽屉中展示的可复制代码字符串内写入任何外部 CDN URL（例如 `cdn.jsdelivr.net`、`unpkg.com`、`cdnjs.cloudflare.com`、`fonts.googleapis.com` 或 `fonts.gstatic.com`）。
- 严禁在 `<a>` 标签上使用 `href="./"`；站内品牌或页脚锚点统一使用 `href="#"`，交互控制统一使用原生 `<button>`。
- 严禁将本工坊扩张为多区块营销落地页、后台仪表盘或多组件大杂烩——首屏居中始终只保留唯一一枚旗舰交互按钮。
- 严禁引入外部 `.mp3` / `.wav` 音频文件；全部触觉微音效必须仅在用户首次手势后通过 Web Audio API 纯代码合成，并配备一眼可见的静音开关。
- 严禁在演示界面、工坊控件或可复制代码字符串中硬编码出现 VibeFather 字样（页脚可选 `[CREDIT]` 链接除外）。
- 严禁出现公历年份、具体日期、真实知名品牌名、商标、商业受限组件库源码或高辨识度商用硬件外观轮廓。
- 严禁在 `dist/` 中输出 source maps、后端代码、外部 API 请求或未压缩产物；确保在 1440×900 桌面端与 390×844 移动端均保持零控制台报错与零横向溢出。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/specular-glass-action-button · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
