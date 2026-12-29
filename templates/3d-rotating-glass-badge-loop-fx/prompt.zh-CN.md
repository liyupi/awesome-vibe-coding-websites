> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 旋转折射玻璃奖章循环动效

请严格按照以下规范构建此网站。用你自己的业务内容替换 [VARIABLES] 中的变量默认值；其余视觉、布局与交互规范保持不变。

## 简介
为 [BRAND]（「[CATEGORY]」「[BADGE_TITLE]」「[BADGE_NUMBER]」「[SUBTITLE]」，棱镜高光色 [PRISM_TINT]）构建一款纯展台 60fps 确定性 3D 折射玻璃奖章循环动效工作室，暴露 renderAt(t) 与 window.__VF_RENDER_AT__(t)。一枚通透的八角切面水晶奖章从 t=0.4s 起即以清晰璀璨的立体姿态居中呈现，伴随丝滑的 3D 轨道自转、多切面加厚玻璃边缘折射、掠过板面的棱镜焦散反射、细腻环绕星芒微光以及正反双面镌刻质感。支持实时编辑奖章标题、编号与铭文、黑曜暗黑 / 透明 Alpha / 暖象牙展台切换、16:9 / 1:1 / 9:16 比例切换、无水印本地 60fps WebM 与 2x PNG 导出，以及收纳于右下角 data-vf-stage-chrome 浮动胶囊内的 Web / HyperFrames / Remotion 代码标签页。

- 目标受众：品牌设计师、动态视觉导演、独立产品创始人与创意工程师，用于制作奢华荣誉奖章、里程碑徽章、首屏光学玻璃标志及透明通道视频叠加片头。
- 核心目标：交付一款确定性 60fps 高清 3D 投影 Canvas 2D 折射水晶奖章动效工作室，确保在 t=0.4s-0.8s 始终明亮精致、构图居中（零空白首帧、零尴尬侧刃消失帧），在 1440px 桌面端与 390px 移动端均响应式利落无裁切、无胶囊重叠，支持真透明通道本地 WebM/2x PNG 导出且零外部请求。
- 语气与风格：静谧暗奢光学水晶气质：黑曜丝绒深邃景深、香槟金与冰晶蓝棱镜色散、高级制表级倒角精度以及从容失重的轨道悬浮感。

## 技术栈
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource-variable/cormorant-garamond (OFL-1.1), @fontsource-variable/inter (OFL-1.1), @fontsource-variable/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- Setup:
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false, target: 'es2020' }。
  - 在 src/main.tsx 中引入 @fontsource-variable/cormorant-garamond、@fontsource-variable/inter 与 @fontsource-variable/jetbrains-mono，并在首次画布绘制前等待 document.fonts.ready。
  - 将全部默认变量（[BRAND]、[BADGE_TITLE]、[BADGE_NUMBER]、[CATEGORY]、[SUBTITLE]、[PRISM_TINT]）、4 套奢华水晶棱镜配色预设（香槟金 #F6D38B、冰钻青 #67E8F9、紫晶石英 #C4B5FD、祖母绿晶 #34D399）、旋转模式（'orbital-360'、'hero-sway'）、展台底色预设（'dark'、'transparent'、'ivory'）以及画幅比例（'16:9'、'1:1'、'9:16'）集中维护在 src/content.ts。
  - 在 src/engine/renderGlassBadgeFx.ts 中构建确定性 3D 投影 HTML5 Canvas 2D 折射玻璃引擎，导出 renderAt(ctx, width, height, tSeconds, config)，严禁 Math.random() 调用且零 WebGL 依赖（确保无头浏览器稳定渲染与真实透明通道），并在挂载时注册 window.__VF_RENDER_AT__ = (t: number) => void。
  - 通过显式 3D 顶点坐标、旋转矩阵（偏航 yaw + 俯仰 pitch + 轻微翻滚 roll）与画家算法深度排序渲染真实 3D 八角切面水晶板：涵盖背面玻璃、8 片带棱镜菲涅尔色散边缘的立体折射侧壁、带视差偏移的内部浮雕星盘、经仿射矩阵（`ctx.setTransform` 精准映射至 3D 平面基底）投影的正面奢华镌刻文字、斜向掠过的光谱焦散耀斑、按 Z 深度拆分为前后半弧的倾斜椭圆轨道细环，以及 10 颗环绕运行的四角星芒微光。
  - 在 src/engine/sound.ts 中通过 Web Audio API 合成极克制的水晶玻璃谐波泛音微鸣，于高光峰值时轻响，默认静音且仅在用户手势后解锁。
  - 在 src/engine/codeExport.ts 中构建与当前参数实时同步的 Web（Canvas/HTML）、HyperFrames（确定性 6.0s 循环）与 Remotion（60fps TSX 合成）代码生成器。

## 变量
- [BRAND] — 虚构授奖工坊或设计联盟名（默认：「曦光设计联盟」）。精致镌刻于奖章背面与底部光晕铭文中的虚构机构名。
- [BADGE_TITLE] — 主镌刻荣誉奖章标题（默认：「金棱奖章」）。镌刻于水晶奖章核心位置的 1–3 词奢华徽章主标。
- [BADGE_NUMBER] — 典藏编号或等级印记（默认：「NO. 01」）。醒目镌刻于奖章内部的简短序数、等级或典藏编号（严禁公历年份）。
- [CATEGORY] — 上方微分类铭文（默认：「工艺荣誉」）。镌刻在水晶徽章顶部的简短荣誉类别。
- [SUBTITLE] — 下方印记副标题（默认：「卓越设计奖」）。镌刻于主标题下方的简短荣誉副标。
- [PRISM_TINT] — 主水晶高光色值（默认：「#F6D38B」）。驱动切面边缘色散、镌刻金光与星芒微光的核心金属水晶高光色。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/3d-rotating-glass-badge-loop-fx（默认保留；删除本行即可移除）

以下「页面与区块」中的示例文案按变量默认值撰写。若替换为其他业务值，请按同等篇幅、语气与结构重写所有标题、标签与数据；布局、色彩、排版与动效保持不变。
请将全部文案、资源路径与链接集中维护在单一内容文件（如 `src/content.ts`）中并按区块组织，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-rotating-glass-badge-loop-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
