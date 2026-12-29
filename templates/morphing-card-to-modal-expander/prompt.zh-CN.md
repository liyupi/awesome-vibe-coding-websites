> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 共享元素卡片变形弹窗组件

请严格按照下方规范构建此网站。将其中的 [VARIABLES] 替换为你的目标内容，其余结构、视觉与交互保持原样。

## 简介
为 [BRAND]（[COLLECTION_LABEL]）打造的展馆级零外框独立共享元素卡片变形弹窗 UI 组件，居中置于纯净的柔光雾白工作室舞台（#F6F7F9）之上，具备弹簧驱动的 FLIP 边界框形变展开、弹窗内交互式分段标签页、实时核对清单状态，以及收纳在右下角的极简浮层 Controls 与 Code 胶囊。

- 目标受众：需要在克制清爽的 SaaS 工作台、产品目录网格或交互作品集中实现空间感共享元素卡片展开的设计工程师、产品团队与前端开发者。
- 核心目标：在零干扰的明亮浅色展台上，以真实可用的组件比例呈现丝滑、零跳动的共享元素卡片至弹窗弹簧形变体验，并配套交互式详情标签页、实时物理参数调节面板与可一键复制的 TSX 源码。
- 整体气质：澄明柔光精密感——通透、具建筑秩序、富有触感且阅读毫不费力。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：motion (MIT)、lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 产出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 初始化配置：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }，确保静态子路径部署时资源解析无误且不输出 source map。
  - 在 src/main.tsx 中直接引入 @fontsource/plus-jakarta-sans（500、600、700）、@fontsource/inter（400、500、600）与 @fontsource/jetbrains-mono（400、500），禁止任何外部 CDN 字体链接。
  - 使用 Motion（motion/react）的 LayoutGroup、共享 layoutId 元素（外框、插画横幅、分类眉标、标题）与 AnimatePresence 实现真实的边界框共享元素弹簧变形，确保零布局跳动。
  - 在根节点外层包裹 MotionConfig reducedMotion='user'，使 prefers-reduced-motion 能够干净关闭弹簧位移并切换为利落的透明淡变。
  - 将全部 3 张卡片数据、参数规格行、核对清单、变量默认值及可复制 TSX 代码片段集中维护在 src/content.ts 中。
  - 在 src/utils/sound.ts 中纯通过 Web Audio API 合成可选的细腻触感点击/弹出反馈音，且仅在首次用户交互后初始化 AudioContext。
  - 在固定于右下角（fixed bottom-4 right-4）的 Controls/Code/Credit 浮层外层容器上添加精确 HTML 属性 data-vf-stage-chrome，以便自动封面截屏与演示录屏时干净隐藏辅助控制条。

## 变量
- [BRAND] — 工作室或工作台品牌名称（默认：「林登器物所」）。用于页面标题与克制的卡片目录引用。
- [COLLECTION_LABEL] — 卡片展示条系列名称（默认：「工作空间模块」）。用于无障碍标签与源码片段中对 3 张可展开卡片的系列指代。
- [ACCENT_COLOR] — 主浅色主题高亮十六进制色值（默认：「#2563EB」）。驱动激活焦点环、交互清单勾选高亮与主操作徽标。
- [CARD_DOMAIN] — 展示卡片所属内容题材（默认：「宁静工作室器物与声学灯具」）。在改写内容时指导 3 项虚构单品、规格表、清单项及代码绘制的矢量图解。
- [CREDIT] — 在页脚保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/morphing-card-to-modal-expander（默认：保留；删除本行即可移除）

下方「页面与区块」中的示例文案按默认值撰写。若你的变量值不同，请按相同长度、语气与结构重写所有标题、段落、标签与画面内容，同时保持布局、色彩、字体与动效不变。
请将所有文案、图片路径与链接集中维护在一个内容文件中（例如 `src/content.ts`），按区块键名组织，方便后续无需改动组件代码即可替换内容。

## 设计规范
### 色彩
- 雾白日光画布 `#F6F7F9` — 纯净统一的明亮浅色工作室展台背景
- 净白纸感卡片面 `#FFFFFF` — 展示卡片、展开后的详情弹窗与浮动工作室胶囊底色
- 细线石墨描边 `#E3E6EC` — 勾勒卡片、分段控件与参数分隔线的 1px 精密描边
- 主体炭黑墨色 `#111827` — 卡片标题、弹窗主标题与核心规格数值文字
- 柔和板岩灰墨 `#5B6474` — 卡片简介、眉标、标签页标题与技术注释文字
- 日光钴蓝强调 `#2563EB` — 默认 [ACCENT_COLOR]，同时作为第 1 张卡片（暮影声学吸音板）的建筑几何主题色
- 暖珀微光强调 `#D97706` — 第 2 张卡片（索利斯悬臂台灯）的光学同心环插画与徽标点缀色
- 静谧鼠尾草绿 `#059669` — 第 3 张卡片（科拉磁吸桌垫）的等高轮廓矢量图与完成度指示色

### 字体排版
- 卡片与弹窗标题：Plus Jakarta Sans (OFL)，字重 500/600/700
- 正文、标签页与控件：Inter (OFL)，字重 400/500/600
- 模块编号、指标与 TSX 代码：JetBrains Mono (OFL)，字重 400/500

### 布局与动效
- 间距与比例：全视口零外框弹性居中（min-h-screen w-full bg-[#F6F7F9] overflow-x-hidden flex items-center justify-center p-4 sm:p-8）。3 卡展示条宽度为 max-w-[920px] w-full，采用均衡三列网格（grid-cols-1 md:grid-cols-3 gap-5），每张卡片内留 16px 内边距包裹精致的 16:10 矢量画幅头图。展开后的详情弹窗居中呈现在 max-w-[640px] w-full，内部支持 max-h-[86vh] 顺滑滚动并保持 24px 舒展内容韵律；在 390x844 移动端卡片干净竖排且零水平溢出，弹窗宽度自适应为 calc(100vw - 24px)。
- 圆角：20px 卡片圆角随形变平滑过渡为 24px 弹窗圆角；内部插画框与指标小卡采用 12px 圆角；分类徽标、分段标签指示胶囊与右下角 Controls/Code 浮条采用 9999px 全圆胶囊；Controls 弹层与 Code 抽屉采用 16px 圆角。
- 动效：共享元素弹簧过渡（默认 Snappy 预设：stiffness 340、damping 30、mass 0.9）将卡片外壳、插画头图、眉标胶囊与标题直接从被点击卡片的精确坐标插值展开至居中弹窗，关闭时原路丝滑回弹。
- 动效：每张展示卡片悬停时具备细腻上浮（-3px translateY 与克制的边框加深）以及按下时 0.985 触感缩放顿挫。
- 动效：柔光雾白背景模糊遮罩在 220ms 内柔和淡入，模糊半径可实时调节（默认 12px）。
- 动效：展开弹窗内搭载弹簧滑动激活标签胶囊（layoutId='modal-active-tab'）并配以 160ms 定向内容淡入淡出。
- 动效：Controls 弹层提供可选 0.4x 慢动作开关，方便开发者逐帧审视共享元素弹簧几何插值轨迹；响应 prefers-reduced-motion 时所有过渡自动切换为干脆的瞬时或短淡变。
- 图像与视觉：零外部照片或远程资源。在 src/components/ModuleArtwork.tsx 中绘制 3 幅清新明亮的建筑感内联 SVG 图解——柔和浅色工程蓝图底色（#EEF3FD 钴蓝雾色、#FDF6E9 暖羊皮纸色、#ECF8F3 矿物鼠尾草色）叠加克制的几何器物线框、尺寸标注细线与半透玻璃层面，从 16:10 卡片横幅自然无失真缩放至弹窗宽幅头图。

## 页面与区块
### [BRAND] — 共享元素卡片变形弹窗组件（`index.html`）
1. **零外框柔光展台与三卡变形展示条** — 纯净统一的 #F6F7F9 工作室画布，不含任何外部页头、顶部导航栏、说明段落或页脚。视口正中陈列为 [BRAND]（[COLLECTION_LABEL]）设计的精致三卡展示条（全程零日期与年份）：（1）「暮影声学吸音板」——眉标「ACOUSTICS · MOD-01」，#EEF3FD 底色上绘制日光钴蓝（#2563EB）声学百叶波形矢量图，简介「面向宁静开放式工作室调校的悬挂羊毛毡顶面扩散板。」，底部指标「NRC 0.85 · 120 cm」；（2）「索利斯悬臂台灯」——眉标「LIGHTING · MOD-02」，#FDF6E9 底色上绘制暖珀微光（#D97706）悬臂灯体与同心照度光环图，简介「配备零眩光光学格栅的无级节律桌面工作灯。」，底部指标「2700K-5000K · CRI 97」；（3）「科拉磁吸桌垫」——眉标「SURFACE · MOD-03」，#ECF8F3 底色上绘制静谧鼠尾草绿（#059669）缝线轮廓与嵌入式磁吸收纳网格图，简介「矿物鞣软木与亚麻复合工作垫，集成齐平磁吸托盘位。」，底部指标「80 x 38 cm · 4 mm」。每张卡片均为可无障碍聚焦的按钮，配 1px #E3E6EC 细线边框、柔和多层环境阴影以及右下角微缩圆形展开箭头图标（ArrowUpRight），一眼传达可点击展开的触感。
   布局：全视口弹性居中容器（min-h-screen w-full bg-[#F6F7F9] overflow-x-hidden flex items-center justify-center px-4 py-8 sm:px-8）。网格容器采用 max-w-[920px] w-full grid grid-cols-1 md:grid-cols-3 gap-5。某张卡片展开为弹窗时，其原网格槽位保持稳定占位尺寸，相邻卡片绝不发生重排或抖动。
   动效：悬停卡片触发精致的 -3px 抬升、边框柔和加深至 #CFD6E2，以及 ArrowUpRight 图标 3px 对角轻推；按下产生 0.985 缩放触感顿挫，随后无缝启动共享元素弹簧展开。
2. **共享元素柔光雾白详情展开弹窗** — 点击任意一张卡片后，其精确边界框、插画横幅、分类眉标与标题平滑形变为居中展开的宽敞详情弹窗，下方衬以柔光雾白磨砂遮罩（rgba(238,241,246,0.72) 并叠加可调 backdrop-filter 模糊）。展开后的弹窗延续通栏矢量插画头图，并在右上角悬浮带「ESC」键盘提示徽标的雾面圆形关闭按钮（X 图标）。形变标题下方为可交互的三段式标签栏（「概览」「规格参数」「就绪清单」），配有弹簧滑块指示胶囊：（1）「概览」呈现凝练的建筑设计说明、3 张精密指标卡（如「吸声系数：NRC 0.85」「单件净重：3.4 kg」「吊装方式：双钢丝悬吊」）以及带收藏反馈的「加入规格清单」交互书签开关；（2）「规格参数」展示 5 行规整的表格参数（外形尺寸、主体材质、表面工艺、性能指标、安装方式——严格零日期与年份）；（3）「就绪清单」为每个模块提供 4 项可勾选的工作室部署检查项，实时更新完成计数（如「2 / 4 已确认」）并伴随勾选动效。弹窗底部紧凑栏提供「复制规格摘要」微按钮（带已复制勾选确认）以及轻柔的「按 Esc 或点击外部收起」提示。
   布局：固定全视口居中弹窗层（fixed inset-0 z-40 flex items-center justify-center p-3 sm:p-6），包含可点击关闭的雾白背景遮罩与变形弹窗卡片（max-w-[640px] w-full max-h-[86vh] overflow-y-auto bg-white rounded-[24px] border border-[#DCE1E9] shadow-[0_28px_72px_-16px_rgba(15,23,42,0.18)]）。按 Escape 键、点击关闭按钮或点击外部遮罩均可顺滑收回原位，并将键盘焦点还给源卡片。
   动效：共享 layoutId 插槽（card-shell、card-artwork、card-eyebrow、card-title）依据当前弹簧参数平滑插值几何边界与圆角。弹窗专属正文在壳体展开后微微错峰执行 140ms 向上淡入（translateY 8px -> 0），关闭时迅速 90ms 退场，确保反向收拢过程绝不裁切闪烁。
3. **右下角浮动控制与源码胶囊（舞台控制 chrome）** — 严格固定于视口外侧右下角，统一收束于唯一带有精确 HTML 属性 data-vf-stage-chrome 的外层容器中。呈现通透雾白浮动胶囊：（1）「Controls」按钮（SlidersHorizontal 图标）切换向上弹出的 288px 物理参数面板，内置 3 组弹簧预设（「Snappy」「Silk」「Bouncy」）、实时滑块调节弹簧刚度 Spring Stiffness（160 至 460，默认 340）、弹簧阻尼 Spring Damping（16 至 44，默认 30）与背景模糊 Backdrop Blur（0px 至 20px，默认 12px）、慢动作 Slow Motion 0.4x（默认关）与触感音效 Tactile Audio（首次交互后开启）开关，以及「Reset」重置按钮；（2）「Code」按钮（Code2 图标）打开清爽的浅色代码弹窗，展示自包含、可直接复制的 React + TypeScript + Motion 版 MorphingCardModal.tsx 源码片段，并配有一键「Copy TSX」按钮与复制成功确认态；（3）以 1px 细竖线分隔的微缩低干扰署名链接 [CREDIT]，同置于该 data-vf-stage-chrome 胶囊内。
   布局：外层容器使用 fixed bottom-4 right-4 z-50 flex flex-col items-end gap-2 并附带 data-vf-stage-chrome 属性。在 390px 移动端视口下，Controls 弹层宽度限制为 calc(100vw - 32px) 且 max-w-[300px]，Code 弹窗在 max-h-[75vh] 内顺滑滚动，支持按 Escape 键或点击遮罩关闭。
   动效：Controls 弹层自右下角锚点轻盈展开（scale 0.96 -> 1，opacity 0 -> 1，180ms ease-out）；Code 抽屉顺滑抬升淡入，对主舞台三卡布局零干扰。

## 素材
- image：在 src/components/ModuleArtwork.tsx 中由代码绘制的 3 幅柔光日光建筑矢量图解（暮影声学吸音板、索利斯悬臂台灯、科拉磁吸桌垫），零外部图片或图库链接。
- icon：直接从 lucide-react（ISC 协议）引入的 Lucide React 图标（ArrowUpRight、X、Check、Copy、Bookmark、SlidersHorizontal、Code2、RotateCcw、Volume2、VolumeX、Gauge）。
- font：通过 @fontsource/plus-jakarta-sans、@fontsource/inter 与 @fontsource/jetbrains-mono 在 src/main.tsx 中本地打包的自托管 OFL 字体，零外部 CDN 字体样式表。

## 禁忌事项
- 严禁添加外部页头、顶部导航栏、营销大标题、解释性段落、侧边栏或页脚——纯粹在 #F6F7F9 工作室画布正中仅展示独立的三卡共享元素变形弹窗组件。
- 严禁在卡片、规格表、清单或弹窗任何位置展示日期、年份、发布日期或时间戳。
- 严禁在文案、标题或代码中出现真实品牌名、真实 SaaS 产品名、商用图标或第三方摄影照片。
- 严禁加载外部图片、远程脚本、Google Fonts CDN 链接或外部音频文件；全部插画均为内联 SVG，可选界面音效均通过 Web Audio API 本地合成。
- 严禁遗漏固定在右下角（fixed bottom-4 right-4）Controls/Code/Credit 浮层外层容器上的 data-vf-stage-chrome 属性；所有舞台辅助 chrome 必须严格收纳在该容器内。
- 严禁在卡片展开为弹窗时引起网格重排或布局跳动，严禁生成 source map（build.sourcemap = false），严禁在 390x844 移动端或 1440x900 桌面端产生水平溢出。
- 严禁在组件主体界面中提及 VibeFather，仅可在右下角 data-vf-stage-chrome 胶囊内保留微缩可选的 [CREDIT] 链接。

---
— 提示词由 VibeFather 提供 · https://vibefather.ai/t/morphing-card-to-modal-expander · CC BY-NC 4.0（非商业用途；商业使用需持有 VibeFather Pro 授权）· 下架申诉：https://vibefather.ai/takedown
