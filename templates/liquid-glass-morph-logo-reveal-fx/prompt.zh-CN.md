> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 液态玻璃融聚标志揭示动效

请严格按照以下规范构建此网站。用你自己的业务内容替换 [VARIABLES] 中的变量默认值；其余视觉、布局与交互规范保持不变。

## 简介
为 [BRAND]（首字母徽记「[MONOGRAM]」，副标「[TAGLINE]」，主液态极光色 [TINT_PRIMARY]，次级极光色 [TINT_SECONDARY]）构建一款纯展台 60fps 确定性液态玻璃液滴标志揭示片头动效工作室，暴露 renderAt(ctx, width, height, tSeconds, config) 与 window.__VF_RENDER_AT__(t)。六颗晶亮折射的水银玻璃液珠经由丝滑的粘性光学融球（Metaball）混合顺畅凝聚，于 t=0.85s 前定格为锐利雕塑感几何玻璃徽章与品牌字标，伴随斜向掠过的镜面高光、内部菲涅尔玻璃边缘焦散与轻盈环绕微露珠。支持实时编辑品牌字标/首字母/副标/液态色调、徽章形态切换（Squircle / Prism / Orb）、黑曜暗黑 / 透明 Alpha / 磨砂象牙展台切换、16:9 / 1:1 / 9:16 比例切换、无水印本地 60fps WebM 与 2x PNG 导出，以及收纳于单一紧凑右下角 data-vf-stage-chrome 浮动胶囊内的 Web / HyperFrames / Remotion 代码标签页。

- 目标受众：品牌视觉设计师、动态导演、独立产品创始人与视频剪辑师，用于打造通透高级的透明通道品牌标志片头、频道过场与暗黑玻璃首屏开场。
- 核心目标：交付一款确定性 60fps 高清 HTML5 Canvas 2D 液态玻璃融球标志动效工作室，具备真实折射水银玻璃光学质感，在 t=0.4s 已呈现饱满凝聚液态形态并于 t=0.85s 达到 100% 锐利可读（零空白首帧与循环黑缝），在 1440px 桌面端与 390px 移动端均采用竖屏感知的饱满居中构图，支持真透明通道本地 WebM 与 2x PNG 导出且零外部请求。
- 语气与风格：流光液态水银暗夜极光气质：黑曜丝绒深邃景深、丝滑熔融玻璃表面张力、青紫菲涅尔光谱色散，以及从容克制的光学极简美学。

## 技术栈
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource-variable/syne (OFL-1.1), @fontsource-variable/inter (OFL-1.1), @fontsource-variable/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- Setup:
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false, target: 'es2020' }。
  - 在 src/main.tsx 中引入 @fontsource-variable/syne、@fontsource-variable/inter 与 @fontsource-variable/jetbrains-mono，并在首次画布绘制前等待 document.fonts.ready。
  - 将默认变量（[BRAND]、[MONOGRAM]、[TAGLINE]、[TINT_PRIMARY]、[TINT_SECONDARY]）、4 套液态极光光学预设（水银极光 #38BDF8/#C084FC、翡翠泻湖 #34D399/#22D3EE、玫瑰液铬 #FB7185/#A78BFA、香槟琉璃 #F6D38B/#67E8F9）、徽章轮廓（'squircle'、'prism'、'orb'）、画幅比例（'16:9'、'1:1'、'9:16'）以及展台底色模式（'obsidian'、'transparent'、'ivory'）集中维护在 src/content.ts。
  - 在 src/engine/renderLiquidLogoFx.ts 中构建确定性高清 HTML5 Canvas 2D 液态玻璃融球引擎，导出 renderAt(ctx, width, height, tSeconds, config)，严禁调用 Math.random() 且零 WebGL 依赖，并在挂载时注册 window.__VF_RENDER_AT__ = (t: number) => void。
  - 通过高速确定性标量场融球（Metaball）表面求解器呈现真正丝滑可信的液态水银玻璃融聚效果（在徽章周边约 220x220 离屏类型化像素缓冲上计算 6 颗环绕液滴与中央雕塑感超椭圆/棱镜核的 smooth-min / 反距离势场，精确求取二维场梯度以生成拟真 3D 穹顶法线、菲涅尔边缘增亮、青/紫兰色散边缘、深邃内部全反射暗环、左上角明亮镜面玻璃穹顶月牙高光与右下角焦散回光，随后以平滑双线性插值叠加至高清主画布并辅以矢量外缘 1px 玻璃轮廓光泽，确保 2x DPI 下边缘锐利且保留 100% 真实透明通道）。
  - 在融聚完成的玻璃容器内部叠加锐利矢量几何徽章细环与镌刻 `[MONOGRAM]` 字形（严格裁切于徽章内部并配细腻内部折射阴影），其下自然呈现宽字距 `[BRAND]` 展示字标与 `[TAGLINE]` 副标题，一道斜向光谱镜面高光清晰掠过，四周点缀 4 颗轻盈环绕的折射微露珠。保持展台 100% 画廊纯净度，绝不在画面中烘焙任何冗余 HUD 文案或帧率印记。
  - 在 src/engine/sound.ts 中通过 Web Audio API 合成极克制的水晶液滴谐波轻鸣，于 t = 0.72s 液珠融聚瞬间轻响，默认静音且仅在用户手势后解锁。
  - 在 src/engine/codeExport.ts 中构建与当前参数实时同步的 Web（HTML5 Canvas）、HyperFrames（确定性 6.0s 标志片头）与 Remotion（60fps 透明通道 TSX 合成）代码生成器。

## 变量
- [BRAND] — 虚构品牌字标名称（默认：「溯光」）。在凝聚完成的液态玻璃徽章下方利落浮现的 1-2 词精炼品牌名称。
- [MONOGRAM] — 中央玻璃徽章单字母印记（默认：「S」）。在折射水银玻璃容器内部通透雕琢的 1-2 字符徽记。
- [TAGLINE] — 品牌副标题说明（默认：「光学精密系统」）。沉静锚定在品牌字标下方的 2-3 词宽字距副标。
- [TINT_PRIMARY] — 主液态极光高光色（默认：「#38BDF8」）。驱动液态弯月面主青蓝光学色散高光与镜面扫光前沿。
- [TINT_SECONDARY] — 次级兰紫焦散色（默认：「#C084FC」）。驱动对侧液态玻璃斜切边缘与底部焦散光晕的次级光谱折射色。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/liquid-glass-morph-logo-reveal-fx（默认保留；删除本行即可移除）

以下「页面与区块」中的示例文案按变量默认值撰写。若替换为其他业务值，请按同等篇幅、语气与结构重写所有标题、标签与数据；布局、色彩、排版与动效保持不变。
请将全部文案、资源路径与链接集中维护在单一内容文件（如 `src/content.ts`）中并按区块组织，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/liquid-glass-morph-logo-reveal-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
