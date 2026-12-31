> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 35mm 胶片烧灼与半调网点转场特效

严格按照以下规范构建此网站。将 [VARIABLES] 替换为你自己的值；保留其余所有内容。

## 简介
面向 [BRAND] 的纯净无冗余暗房舞台 60fps 确定性胶片转场动效，在两块可自定义的编辑感展示画幅（「[PLATE_A_TITLE]」与「[PLATE_B_TITLE]」，片门边缘印记「[STOCK_CODE]」，主烧灼漏光强调色 [BURN_ACCENT]）之间平滑转场，由导出的 renderAt(ctx, width, height, tSeconds, config) Canvas 2D 引擎与 window.__VF_RENDER_AT__(t) 驱动。将有机的 35mm 琥珀-绯红-钨丝漏光胶片烧灼、利落的程序化斜向半调点阵溶解接缝、带确定性片门微抖动的 35mm 齿孔边框以及细腻银盐胶片颗粒融为一体，并额外提供面向非线性剪辑软件的真透明 Alpha-Key 叠加模式。内置 16:9 与 9:16 比例切换、可拖拽转场曲线预设、本地无水印 60fps WebM 与 2x PNG 导出，以及实时同步的 Web / HyperFrames / Remotion 代码，全部折叠收纳于右下角单个带 data-vf-stage-chrome 属性的悬浮胶囊与工作台抽屉内。

- 目标受众：需要原汁原味 35mm 胶片烧灼与半调溶解转场或透明通道叠加素材的视频剪辑师、创意总监、动效设计师、独立导演与 SaaS 发布短片制作人。
- 核心目标：交付确定性 60fps Canvas 2D 胶片转场工作台，首次加载直接停靠在极具辨识度的半程溶解峰值主帧（t = 2.40s），使形成鲜明冷暖对比的画面 A 与画面 B 标题被锐利半调网点波浪与发光琥珀绯红漏光自然分隔；整段 6 秒循环的每一秒都保持饱满胶片烧灼氛围与清晰可读性（零空白/纯黑/过曝洗白帧）；在 1440x900 桌面端与 390x844 移动端均清晰适配 16:9 与 9:16 比例；Alpha-Key 模式下支持导出真透明通道 WebM 与 2x PNG；全程零外部网络请求。
- 视觉调性：富有触感的 35mm 模拟编辑电影美学——温润钨丝琥珀光学晕影、深绯红乳剂渗色、瑞士印刷级锐利半调网点几何、建筑感暗房克制与画廊级排版对比。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource-variable/cormorant-garamond (OFL-1.1)、@fontsource-variable/space-grotesk (OFL-1.1)、@fontsource-variable/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态文件输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false, target: 'es2020' }。
  - 在 src/main.tsx 中引入 @fontsource-variable/cormorant-garamond、@fontsource-variable/space-grotesk 与 @fontsource-variable/jetbrains-mono，并在首次画布绘制前等待 document.fonts.ready，确保衬线标题与胶片边缘印记测量精准。
  - 在 src/content.ts 中集中管理全部默认变量（[BRAND]、[PLATE_A_TITLE]、[PLATE_B_TITLE]、[STOCK_CODE]、[BURN_ACCENT]）、4 套模拟乳剂烧灼配色预设（钨丝琥珀 #F59E0B、晕影绯红 #E11D48、日灼铜橙 #F97316、玫瑰乳剂 #FB7185）、转场曲线配置（'ease-in-out'、'whip-snap'、'slow-melt'、'linear'）、渲染模式（'composite'、'alpha-key'）、半调网点密度预设（'fine'、'medium'、'bold'）以及画幅比例（'16:9'、'9:16'）。
  - 在 src/engine/renderFilmBurnFx.ts 中构建纯确定性 60fps HTML5 Canvas 2D 渲染器，导出 renderAt(ctx, width, height, tSeconds, config) 与 DURATION_SECONDS = 6.0，严禁调用 Math.random() 且不依赖 WebGL（使用纯哈希确定性伪随机数生成细腻银盐颗粒与光学微尘），并在启动时挂载 window.__VF_RENDER_AT__ = (t: number) => void。
  - 使用干净的离屏 Canvas 2D 缓冲区（按像素尺寸缓存）分别绘制画面 A（午夜靛蓝 #0B101B 底色，配同心光学镜头圆环、极细十字准星网格与高对比象牙白衬线/无衬线标题组合）与画面 B（温润档案象牙白 #F3ECE1 底色，配深棕褐油墨建筑棱镜圆环与纪念碑式衬线/无衬线标题组合），再通过确定性斜向半调点阵揭示遮罩将画面 B 合成至画面 A 上方，确保画面 A 与画面 B 绝不出现重影叠字。
  - 将有机的 35mm 琥珀-绯红漏光胶片烧灼渲染为多层椭圆形/径向光学耀斑：羽化的暖钨丝高光核心（#FDE68A）、饱和琥珀中间调（#F59E0B）与深绯红边缘晕影（#E11D48），随溶解对角线与齿孔边界流动，并严格控制画面中部亮度上限，确保画面 A 与画面 B 标题在每一帧均保持 >= 4.5:1 对比度。
  - 在透明 Alpha-Key 模式（'alpha-key'）下，以完全透明像素清空主画布（屏幕上垫以克制的深色 CSS 透明棋盘格，同时画布缓冲区保持真 alpha=0 透明像素），仅渲染发光的琥珀-绯红胶片烧灼漏光、程序化半调溶解波浪遮罩、片门边缘闪光与微细光学颗粒，使导出的 60fps WebM 与 2x PNG 可直接拖入任意非线性剪辑软件叠加使用。
  - 沿画面左右外缘绘制精致的 35mm 胶片齿孔轨（清晰内嵌于画框内，配边缘印记 [STOCK_CODE] 与实时等宽帧序号 FRM 144），叠加确定性片门纵向微抖动（烧灼峰值扫过时施加 ±1.8px 阻尼脉冲，静止停留段归零），同时在 16:9 桌面端与 9:16 移动端均将两块画幅的全部标题文字安全限定在内侧片门安全区内。
  - 在 src/engine/codeExport.ts 中构建实时参数同步代码生成器，输出 Web（使用本地/系统回退字体的独立 HTML5 Canvas 脚本，零 CDN 链接）、HyperFrames（确定性 6.0s 循环）与 Remotion（基于 useCurrentFrame 的 60fps TSX 合成组件）代码。

## 变量
- [BRAND] — 虚构胶片实验室或编辑厂牌名称（默认：「日冕胶片实验室」）。画布顶部编辑角标中展示的虚构后期厂牌名（绝不使用真实胶片或影视公司品牌）。
- [PLATE_A_TITLE] — 画面 A 编辑展示板主标题（默认：「午夜放映版」）。呈现于深午夜靛蓝画面 A 展示板上的精炼 2-4 字主标题。
- [PLATE_B_TITLE] — 画面 B 编辑展示板主标题（默认：「黄金时刻」）。于温润档案象牙白画面 B 展示板上清晰显现的精炼 2-4 字主标题。
- [STOCK_CODE] — 35mm 片门边缘编码（默认：「35MM · TUNGSTEN 400」）。沿齿孔边轨呈现的简短模拟胶片边缘标注（严禁出现公历年份或真实胶片品牌商标）。
- [BURN_ACCENT] — 35mm 漏光主烧灼十六进制色值（默认：「#F59E0B」）。驱动有机 35mm 漏光晕开与半调接缝辉光的暖琥珀、绯红或铜橙核心色。
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/film-burn-halftone-transition-fx 的小型「Template by VibeFather」署名链接（默认：是；删除此行可移除）

以下「页面与区块」中的文案按默认值编写。如果你的变量值不同，请按相同长度、语气与结构重写每一处标题、段落、标签与画面文案，同时保持布局、配色、字体与动效不变。
将全部文案、素材路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），按区块键名组织，以便后续替换内容而无需改动组件。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/motion/film-burn-halftone-transition-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
