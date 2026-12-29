> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 动态乱码解码文字特效

请严格按照以下规范构建本页面。将 [VARIABLES] 替换为你自己的值；其余设计、布局与动效细节保持不变。

## 简介
一个零多余装饰的深曜石黑精密工作室舞台，呈现前沿 SaaS 风格的字符矩阵密码解码主标题动效：发光翡翠绿扫描光标横向掠过画面，等宽乱码字形逐字锁定为锐利几何无衬线展示字体，并支持鼠标悬停局部重扰涟漪、确定性 60fps window.__vfRenderAt(t) 逐帧播放、本地离线 60fps WebM 与 2x PNG 导出，以及可直接复制的 Web、HyperFrames 与 Remotion 源码。

- 目标受众：开发者工具创始人、前端工程师、产品设计师与视频剪辑师，适用于官网首屏或产品发布视频中开箱即用的高锐度密码解码主标题动效。
- 目标：交付一款极其干净利落的动态解码主标题模块——在 t=0 首帧即具备清晰可读的权威感与活跃扫描动势，对悬停与点击响应敏捷，且可无痛导出为网页代码或视频成片。
- 气质：极客科技感、锋利克制、高精度现代暗黑前沿 SaaS 风格。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL)、@fontsource/inter (OFL)、@fontsource/jetbrains-mono (OFL)
- 构建命令：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 初始化配置：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }，确保静态资源在任意相对子路径下正常解析且不生成 source maps。
  - 在 src/main.tsx 中引入自托管字体 @fontsource/space-grotesk (600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500, 600)，并在首次测量画布字宽前等待 document.fonts.ready。
  - 将默认品牌标识、竖线分隔的主标题序列、状态眉题标签、密码字符集、配色主题与节拍默认参数集中配置于 src/content.ts，任何实时修改均同步更新舞台画面与代码标签页。
  - 将完整动态舞台直接绘制于全视口 HiDPI HTML5 Canvas 2D（devicePixelRatio 上限为 2），确保实时渲染、确定性 window.__vfRenderAt(t) 步进、2x PNG 静图导出与 60fps MediaRecorder WebM 录制 100% 逐像素一致，零字体或 DOM 漂移。
  - 使用纯确定性哈希函数 hashGlyph(phraseIdx, charIdx, tick) 选取乱码字符，确保通过 window.__vfRenderAt(t) 跳转至任意时间戳 t 时每次都能精确复现完全一致的字形。
  - 挂载 window.__vfRenderAt = (t: number) => void，将 7.5s 无缝三标题循环精准步进至任意时刻 t（秒）并同步绘制当前帧。
  - 在右下角控制抽屉内提供纯本地浏览器导出：通过 canvas.toBlob('image/png') 导出清晰 2x PNG 静帧，通过 canvas.captureStream(60) + MediaRecorder 确定性完整录制一个循环导出无水印 60fps WebM 视频。

## 变量
- [BRAND] — 底部精微遥测行中的虚构产品或工作室标识（默认值：「脉冲核心」）。简短凝练的技术品牌标识（避免真实品牌名）。
- [HEADLINES] — 2–4 句以竖线分隔的简洁轮播解码主标题（默认值：「光速部署上线 | 零延迟实时推理 | 精密系统架构」）。每句保持精练，以便在视口中央舒展排布为 1–2 行粗体主标题。
- [EYEBROW_LABEL] — 位于主标题上方的紧凑技术状态徽标（默认值：「信号已锁定 · 60FPS 密码流」）。安静排布于解码区域上方的等宽状态短标。
- [ACCENT_HEX] — 解码激光扫描光标与活跃密码字形的主发光色（默认值：「#10B981」）。用于扫描光束的标志性翡翠绿或电光霓虹强调色。
- [SECONDARY_HEX] — 锁定瞬闪高光与柔和扫描辉光的辅助亮色（默认值：「#34D399」）。与 ACCENT_HEX 搭配呈现活跃解码边界的通透亮调。
- [CREDIT] — 在页脚或抽屉底部保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/kinetic-text-scramble-reveal-fx（默认值：yes；删除本行即可移除）

以下「页面与区块」中的示例文案均基于默认值撰写。若你的变量值不同，请按相同字数、语气和结构重写每一处标题、段落、标签与画面文案，同时保持布局、配色、字体与动效不变。
将所有文案、资源路径与链接集中存放于单一内容文件（例如 `src/content.ts`）中并按区块索引，方便后续无需改动组件代码即可替换内容。

## 设计规范
### 配色
- 深曜石黑 `#06080D` — 纯净均匀的全视口工作室舞台背景
- 钛金属白 `#F8FAFC` — 锁定成型后锐利清晰的 Space Grotesk 展示字符颜色
- 翡翠信号绿 `#10B981` — 主发光纵向扫描光束与活跃密码字符颜色
- 薄荷炽光 `#6EE7B7` — 字符锁定瞬间的高亮闪光光晕与扫描光标核心亮色
- 密文石板灰 `#334155` — 未解码前的低亮度占位字符矩阵与精微 12px 四角定位准星线
- 石墨面板 `#0E131D` — 右下角悬浮舞台胶囊及展开后自定义/代码浮层底色
- 精钢细边 `#1E293B` — 抽屉内部控件、标签页与代码视图间的锐利 1px 分隔边框

### 字体排印
- 锁定展示主标题：Space Grotesk (OFL)，字重 600/700
- 密码矩阵与遥测等宽体：JetBrains Mono (OFL)，字重 400/500/600
- 悬浮控件界面无衬线体：Inter (OFL)，字重 400/500/600

### 布局与动效
- 间距：纯净均匀的 100vw x 100vh 曜石黑舞台，留白充沛。居中排版区最大宽度 1120px（390px 移动端左右各留 24px 边距），解码区四角配四枚纤细 12px 定位折线角标。右下角悬浮控制胶囊固定于距右、底各 16px 处。
- 圆角：全出血无框画布舞台；精微状态标签采用 6px 圆角；右下角悬浮胶囊采用 9999px 全圆胶囊角；展开浮层抽屉采用 16px 圆角。
- 动效：通过 window.__vfRenderAt(t) 暴露的确定性 7.5s 无缝三标题循环（每句 2.5s），带相位偏移使 t=0 直接开启于高光解码中段（首句解码波约推进至 72%：前段文字已以 Space Grotesk 钛白锐利锁定，发光翡翠扫描竖条正掠过末尾词组，其余字符以明亮 JetBrains Mono 密码符号活跃跳动）。
- 动效：单句编排节拍：0.0s-1.15s 从左至右利落的密码解码波配翡翠竖向光束与尾随径向光晕（每字符先以 28Hz 闪烁确定性 ASCII/十六进制密文 180ms，再伴随 200ms 薄荷转白高光闪锁入展示无衬线体），1.15s-2.15s 锐利锁定停留期配微弱斜向光泽扫过与闪烁终端光标，2.15s-2.50s 轻快向外退码切换至下一句标题。
- 动效：悬停局部重扰交互：光标划过任意字符即在周围 4 字符范围内触发平滑密码涟漪，并在 360ms 内干脆回锁为展示体；点击标题任意处立即触发全宽翡翠光束重播。
- 动效：右下角自定义、导出与代码抽屉采用 220ms cubic-bezier(0.22, 1, 0.36, 1) 平滑显隐过渡。
- 动效：尊重 prefers-reduced-motion：定格在清晰点亮的 t=0 展示帧，同时保留悬停响应、手动时间轴拖动与本地导出功能。
- 视觉呈现：100% 纯代码绘制的 2D 画布矢量排版、发光径向/线性渐变扫描光束、精密 1px 四角定位准星与同步等宽进度条，零外部图片或 SVG 下载。

## 页面与区块
### [BRAND] — 动态乱码解码文字特效 (`index.html`)
1. **纯黑舞台与密码解码排版画布** — 全视口 100vw x 100vh 纯净均匀的深曜石黑（#06080D）工作室舞台，零顶部导航栏、零侧栏、零营销文案、零页脚。画面正中以极强建筑精密感呈现轮播解码的两行粗体主标题 [HEADLINES]（「光速部署上线」/「零延迟实时推理」/「精密系统架构」）。主标题上方安静悬浮精微等宽状态条（'[EYEBROW_LABEL]'）与呼吸翡翠绿指示点，标题边界四角由四枚 12px 纤细板岩灰定位折线界定空间而不显繁杂。随着发光翡翠扫描光标匀速扫过，等宽密码符号（#、/、0、1、A-F、<、>、+、=）逐字跃迁锁定为锐利 Space Grotesk 700 钛金属白大字并绽放清脆薄荷光晕；每个字符单元均锚定预测量字宽，绝无水平抖动。标题下方陈列极简等宽遥测条，显示 [BRAND]、实时解码进度读数（如 'DECODE 74%'）及可点击切换的短语刻度点。悬停任意词汇会局部重扰并重新解码触碰到的字符，点击则触发利落的重播光波。
   布局：固定 100vw x 100vh 全出血画布容器铺满 #06080D（隐藏溢出，开启 touch-action: none）。按视口宽度自适应字号计算（从 1440px 桌面端 84px 平滑缩至 390px 移动端 36px），确保双行排版均衡、无裁切且无横向滚动。
   动效：60fps requestAnimationFrame 循环绑定至确定性 renderAt(t) 并叠加按字符衰减的悬停激发数组。在 t=0 时刻首句主标题已解码约 72%，翡翠扫描条正照亮末尾词汇，首帧即满载可读性与动能张力。
2. **右下角悬浮舞台胶囊与抽屉** — 固定于距视口右下角内缩 16px 的单一极简悬浮容器，最外层节点必须携带 data-vf-stage-chrome 属性。默认折叠为紧凑深色磨砂胶囊（#0E131D 92% 透明度 + 1px #1E293B 边框），集成播放/暂停切换、重播图标按钮、带等宽时间戳（'00.0s / 07.5s'）的交互进度滑块、「Customize」自定义按钮、「Code」代码按钮与「Export」导出按钮。展开「Customize」后在胶囊上方浮现 332px 面板，支持实时编辑 [HEADLINES]（多行或竖线分隔）、[BRAND]、[EYEBROW_LABEL]，选择密码字符集（Technical ASCII / Hex Matrix / Binary Stream / Minimal Punctuation），切换 4 套精密主题色（Emerald Signal / Cobalt Ice / Amber Terminal / Violet Flux）或自定义十六进制色值，调节解码速度（0.25x-2.0x）与乱码密度，配一键恢复默认按钮及抽屉底部的可选 [CREDIT] 链接。展开「Export」提供无水印 60fps WebM 视频导出（确定性完整录制一个循环并显示实时进度）与清晰 2x PNG 帧截图。展开「Code」打开分标签源码预览器，内置 Web（独立 React + Canvas TSX）、HyperFrames（确定性 renderAt(t) HTML/JS 代码块）与 Remotion（useCurrentFrame TSX 组件）三套动态同步当前标题、字符集与配色的可直接运行代码，并配一键复制确认状态。
   布局：固定定位 bottom: 16px; right: 16px; z-index: 50; max-width: calc(100vw - 32px)，最外层挂载 data-vf-stage-chrome。抽屉浮层置于胶囊上方 10px，max-height: min(74vh, 560px)，内部平滑滚动。
   动效：抽屉以 220ms cubic-bezier(0.22, 1, 0.36, 1) 顺滑展开；拖动进度条以 60fps 即时触发 window.__vfRenderAt(t) 实现逐帧密码检视。

## 素材
- 图片：100% 程序化 HTML5 Canvas 2D 矢量排版、发光翡翠扫描光束与精密细线定位角标，零外部图片资源。
- 图标：lucide-react (ISC 协议)，用于悬浮控制胶囊与抽屉内的 14px-16px 播控、重播、滑块、导出、代码与复制图标。
- 字体：通过 @fontsource/space-grotesk、@fontsource/jetbrains-mono 与 @fontsource/inter 在 src/main.tsx 中本地自托管 OFL 字体，零外部字体 CDN 请求。

## 禁忌事项
- 严禁在舞台周围添加常驻顶部导航栏、侧边栏、营销段落、价格卡片或页脚。
- 严禁遗漏右下角悬浮控制容器及其抽屉最外层的 data-vf-stage-chrome 属性。
- 严禁在 t=0 呈现空白画面或 100% 不可辨识的乱码字符；必须开场即处于解码中段（约 72% 已解码），让清晰主标题与活跃翡翠扫描光标一眼可辨。
- 严禁在密码字符集中使用可能导致缺字方框的生僻 Unicode 符号或表情符号；仅使用 JetBrains Mono 原生完整支持的洁净 ASCII/十六进制/技术符号。
- 严禁使用外部 CDN 字体、外部图片 URL、第三方乱码库源码、后端请求、统计埋点或 dist/ 中的 source maps。
- 严禁在主标题、代码示例或标签中提及真实品牌名、竞品名称或公历年份。
- 严禁在初始页面加载时默认展开自定义、导出或代码浮层。

---
— 提示词由 VibeFather 提供 · https://vibefather.ai/t/kinetic-text-scramble-reveal-fx · CC BY-NC 4.0（非商业使用；商业用途需 VibeFather Pro 授权）· 版权移除申请：https://vibefather.ai/takedown
