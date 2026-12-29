> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 包管理器 CLI 安装标签栏

请严格按照下方规范构建本页面。将 `[VARIABLES]` 替换为你自己的内容，其余视觉、布局、字体与动效规范保持不变。

## 简介
为 [BRAND] 打造一款博物馆级独立 UI 组件：极简锐利格栅风格的开发者 CLI 安装命令条，具备跨越 pnpm、npm、yarn、bun 与 curl 五大标签的弹簧滑块指示器、语法高亮包名与可切换参数芯片，以及带合成 Web Audio 机械轻响反馈的触感一键复制对勾形变动效。整个页面仅在纯色统一的画廊白影棚画布（`#FAFAFA`）中央呈现这一枚独立组件，严禁在周围添加任何页眉、侧边栏、营销文案或页脚；将可选控制台及可复制的 React / Tailwind TSX 代码抽屉收纳进固定于视口右下角、外层带有 `data-vf-stage-chrome` 属性的极简悬浮胶囊中。

- 目标受众：希望在开源文档首页、SDK 落地页或快速开始模块嵌入精致一键复制安装条的开源维护者、开发者工具创始人与前端工程师。
- 核心目标：交付一款极具辨识度、零杂讯的锐利格栅 CLI 安装卡片（最大宽度 `600px`），具备实测几何位置的弹簧滑动指示器、高区分度语法高亮、支持五大包管理器的动态参数改写、在 `390px` 移动端同样清爽无溢出，并在角落抽屉中内置可直接复制的 TSX 代码。
- 设计气质：瑞士网格技术精度、利落克制、零赘饰、实体微动开关般干脆的触感反馈。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API 请求。
- 环境配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`，确保任意子路径静态托管正常且不生成 Source Map。
  - 在 `src/main.tsx` 中引入自托管字体包 `@fontsource/space-grotesk`（字重 500、600、700）、`@fontsource/inter`（字重 400、500、600）与 `@fontsource/ibm-plex-mono`（字重 400、500、600）。
  - 将包变量、各包管理器命令生成器、语法 Token 构建逻辑及可切换参数定义集中保存在 `src/content.ts`，修改 `[PACKAGE_NAME]` 或 `[CURL_ORIGIN]` 时五个标签页与导出的 TSX 代码片段均自动同步更新。
  - 通过实测标签按钮 DOM 几何矩形（结合 `offsetLeft`、`offsetWidth` 与 `ResizeObserver`）驱动激活态背景胶囊在桌面端与 `390px` 移动端均能丝滑弹簧滑行。
  - 在 `src/sound.ts` 中通过 Web Audio API 合成细微的机械按键轻响（用于标签切换与参数开关）及清脆双音复制确认提示音，严格在用户首次交互后触发。

## 变量
- [BRAND] — 开发者工具名称（默认：「隼翼套件」）。显示在顶栏右侧精致徽章中的虚构开发者库或 CLI 品牌名。
- [PACKAGE_NAME] — 带作用域的 npm 包名（默认：「@kestrel-kit/core」）。用于 pnpm、npm、yarn 与 bun 安装命令中的包标识符。
- [CURL_ORIGIN] — 虚构安装脚本路径（默认：「get.kestrelkit.dev/install.sh」）。选中 curl 标签时展示的虚构 HTTPS 脚本路径（绝不实际发起请求）。
- [VERSION_META] — 版本号与包体积信息（默认：「v2.4.0 · 14.2 kB gzip」）。展示在底部工具条右侧的紧凑技术读数（不含任何公历日期或年份）。
- [CREDIT] — 保留指向 https://vibefather.ai/t/package-manager-cli-install-tabs 的小型「Template by VibeFather」署名链接（默认：保留；删除此行即可移除）

下方「页面与区块」中的示例文案均基于默认值撰写。若你修改了变量值，请同步改写所有标题、标签与说明文字，保持相近字数、语气与结构；版式、配色、字体与动效规范保持不变。
请将全部文案、命令规则与链接集中保存在单一内容文件（例如 `src/content.ts`）中并按区块索引，方便后续直接替换内容而无需修改组件结构。

## 设计规范
### 色彩系统
- 画廊纯白画布 `#FAFAFA` — 居中锐利格栅组件背后的全视口纯色统一影棚背景
- 建筑纯白卡片 `#FFFFFF` — 组件主外壳与未选中参数芯片表面
- 黑曜石网格主墨 `#09090B` — 主边框、激活滑动胶囊底色与高对比度命令文字
- 精密结构分割线 `#D4D4D8` — 分隔顶栏标签轨、命令区与参数条的 `1px` 利落线条
- 电光钴蓝命令色 `#1D4ED8` — 包管理器主命令二进制语法色与激活态参数描边
- 信号翠绿参数色 `#059669` — CLI 参数（`--save-dev`、`--yes`）语法色、已复制对勾与激活状态点
- 暖琥珀作用域色 `#B45309` — 作用域包名（`@kestrel-kit/core`）与 curl 脚本路径语法色
- 精钢次级标签 `#52525B` — 未选中标签文字、命令行提示符与工具栏辅助文案（满足 WCAG AA 对比度）

### 字体排版
- 卡片顶栏与激活态标签：Space Grotesk (OFL)，字重 500/600/700
- 参数芯片与交互控件：Inter (OFL)，字重 400/500/600
- CLI 命令行与 TSX 代码抽屉：IBM Plex Mono (OFL)，字重 400/500/600

### 布局与动效
- 间距体系：居中影棚舞台（`min-h-screen flex items-center justify-center p-4 sm:p-8`）。独立组件宽度限定为 `max-w-[600px] w-full`，区块间以利落的 `1px` 横向结构线分隔，左右内边距均衡保持 `16px`–`20px`。
- 圆角体系：外层卡片采用克制的 `14px` 建筑圆角，搭配 `1px` 结构边框（`#18181B/15`）与细腻 `4px` 偏移结构阴影；激活滑动标签胶囊与复制按钮圆角 `8px`；参数芯片圆角 `6px`；右下角控制胶囊采用 `9999px` 全圆角。
- 动效：激活标签指示胶囊在 pnpm、npm、yarn、bun 与 curl 之间平滑进行水平位移与宽度形变（`280ms cubic-bezier(0.22, 1.18, 0.36, 1)`）
- 动效：切换标签或开关参数时，命令 Token 以细腻的方向性淡入滑动（`160ms ease-out`）完成更新
- 动效：复制按钮按下具备 `scale(0.96)` 触感微压，剪贴板图标形变为带描边动画的 SVG 对勾（`240ms` `stroke-dashoffset` 绘出），并保持 `1.8s` 翠绿「已复制」反馈
- 动效：通过右下角悬浮控制胶囊一键切换表面极性（浅色锐利格栅 ↔ 黑曜石暗色格栅）
- 动效：完整响应 `prefers-reduced-motion`，将弹簧滑行与图标形变降级为利落即时的状态切换
- 图像与图形：100% 几何排版、极简内联 SVG 对勾/终端符号与 Lucide 图标，零位图与零第三方包管理器商标 Logo。

## 页面与区块
### [BRAND] — 包管理器 CLI 安装标签栏（`index.html`）
1. **纯色影棚舞台画布** — 纯色统一的画廊白背景（`#FAFAFA`），画面中仅呈现居中的包管理器 CLI 安装标签栏组件及右下角极简悬浮控制胶囊。无站点页眉、无文档侧边栏、无营销文字、无页脚。
   布局：全视口弹性居中容器（`min-h-screen w-full flex items-center justify-center bg-[#FAFAFA] p-4 sm:p-8 overflow-x-hidden`），居中包裹带有 `data-vf-component-root` 属性的主卡片（`max-w-[600px] w-full`）。
   动效：首帧即以完整不透明度呈现，默认激活 pnpm 标签并直接展示语法高亮参数。
2. **弹簧滑块包管理器标签轨** — 顶部建筑感工具轨，包含五枚清晰标签（`pnpm`、`npm`、`yarn`、`bun`、`curl`）与极简单色几何符号，右侧配低调技术铭牌 `[BRAND]`（在 `390px` 移动端自动隐去或优雅折叠，确保五个标签不裁切、完整可点）。支持完整 ARIA `tablist` 语义及键盘左右方向键（`ArrowLeft` / `ArrowRight`）切换。
   布局：单行顶栏（`px-3.5 py-2.5 border-b border-[#E4E4E7] bg-[#F4F4F5]/70 flex items-center justify-between gap-2`）。内部标签列表相对定位，背后放置实测尺寸的深色弹簧滑块胶囊（`#09090B`）。
   动效：点击标签或按方向键时，实测 DOM 滑块以清脆弹性缓动平移至目标标签，音效开启时伴随细腻 Web Audio 机械轻响。
3. **语法高亮命令区与触感复制操作** — 核心等宽命令行展示区：以浅色 `$` 终端提示符起首，后接分色语法 Token——电光钴蓝（`#1D4ED8`）渲染运行器命令（如 `pnpm`）、黑曜石墨色（`#09090B`）渲染安装子命令（如 `add`）、暖琥珀（`#B45309`）渲染作用域包名（如 `[PACKAGE_NAME]`）、信号翠绿（`#059669`）渲染激活的 CLI 参数（如 `-D --save-exact`、`--global` 或 curl 的 `-fsSL`）。初始状态默认开启「开发依赖 (-D)」，使首屏即能直观展示语法高亮参数。右侧配备触感复制按钮（「复制」剪贴板图标 → 平滑切换为翠绿「已复制」与描边动画 SVG 对勾）。
   布局：舒展的横向命令槽位（`px-4 sm:px-5 py-5 bg-[#FFFFFF]`），左侧等宽命令容器（`text-[13.5px] sm:text-[14.5px] font-mono leading-relaxed`）在窄屏下优雅换行或水平滚动，右侧为固定宽度的 `shrink-0` 复制按钮，切换文案时绝不引发布局跳动。
   动效：点击复制时 SVG 对勾路径顺滑绘出，边框短暂泛起 `#059669` 翠绿确认微光（剪贴板接口受限时优雅降级）。
4. **交互式 CLI 参数开关与元信息条** — 底部由 `1px` 利落分割线隔开的功能条。左侧提供四枚实时参数切换芯片（「开发依赖 (-D)」「全局安装 (-g)」「锁定版本」「自动确认」）——默认开启「开发依赖 (-D)」——可实时改写 pnpm、npm、yarn、bun 与 curl 对应命令（对「开发依赖」与「全局安装」等互斥参数提供智能即时互斥切换）。右侧以等宽数字低调显示 `[VERSION_META]`。
   布局：紧凑工具条（`px-4 sm:px-5 py-3 bg-[#FAFAFA] border-t border-[#E4E4E7] flex flex-wrap items-center justify-between gap-2`）。每枚参数芯片配备清晰 `1px` 边框、激活态翠绿小圆点且点击高度不低于 `30px`。
   动效：参数芯片点击响应 `140ms` 背景/边框着墨与轻压缩放反馈，音效开启时伴随清脆机械微声。
5. **角落舞台控制条与 TSX 代码抽屉** — 固定在视口右下角（距边缘 `16px`）、外层标注 `data-vf-stage-chrome` 的极简悬浮胶囊。提供三项控制：（1）表面主题切换按钮，在「浅色格栅」（`#FAFAFA`）与「暗色格栅」（`#09090B`）间切换组件与背景极性；（2）Web Audio 微音效静音/开启开关；（3）「代码」按钮，在同一个 `data-vf-stage-chrome` 容器内展开可折叠抽屉，展示排版整洁、可直接复用的 CLI 安装标签栏 React + Tailwind TSX 源码与一键「复制 TSX」功能。
   布局：外层容器 `fixed bottom-4 right-4 z-50` 并带有 `data-vf-stage-chrome`。悬浮胶囊精巧克制不侵入主组件视觉区；展开代码抽屉时位于胶囊上方（`max-w-[520px] w-[calc(100vw-32px)] max-h-[70vh]`）。
   动效：代码抽屉以 `220ms` 弹簧浮层动效展开，点击复制 TSX 呈现翠绿对勾确认。

## 素材
- font：通过 npm 自托管 Space Grotesk（`@fontsource/space-grotesk`）、Inter（`@fontsource/inter`）与 IBM Plex Mono（`@fontsource/ibm-plex-mono`），严禁引入任何 CDN 样式表链接。
- icon：使用 `lucide-react`（ISC）提供 Copy、Check、Terminal、Volume2、VolumeX、Sun、Moon、Code2 与 X 图标，并配合定制的描边动画内联 SVG 对勾。

## 禁忌事项
- 严禁在居中的 CLI 安装组件外围渲染任何文档侧边栏、页眉导航、营销主视觉区、特性网格或页脚。
- 严禁遗漏右下角悬浮控制胶囊与 TSX 代码抽屉外层容器的 `data-vf-stage-chrome` 属性。
- 严禁绘制第三方包管理器注册商标 Logo，或在文案与代码中提及任何真实 SaaS、云厂商或框架品牌名称。
- 严禁在组件任何位置展示公历年份或发布日期。
- 严禁将组件拉伸超出真实可复用的 UI 尺寸比例（严格保持 `max-w-[600px]`）。
- 严禁发起任何外部网络请求、加载 CDN 字体/脚本或在 `dist/` 中输出 Source Map。

---
— 提示词由 VibeFather 出品 · https://vibefather.ai/t/package-manager-cli-install-tabs · CC BY-NC 4.0（非商业用途；商业使用需 VibeFather Pro 授权）· 下架申请：https://vibefather.ai/takedown
