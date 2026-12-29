> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 多端笔电至手机云同步动效

请严格按照以下规范构建此网站。用你自己的业务内容替换 [VARIABLES] 中的变量默认值；其余视觉、布局与交互规范保持不变。

## 简介
为 [BRAND]（「[SYNC_TITLE]」，传输载荷「[PAYLOAD_LABEL]」，确认状态「[SYNC_STATUS]」，流光主题色 [ACCENT_COLOR]）构建一款纯展台 60fps 确定性跨设备接力与云同步动效工作室，暴露 renderAt(ctx, width, height, tSeconds, config) 与 window.__VF_RENDER_AT__(t)。风格化且无商业硬件标识的磨砂玻璃桌面工作区与手持移动终端剪影在 t=0.45s 前即已清晰对称并置，沿凌空发光三次贝塞尔光桥连续发射五枚带彗尾的流光数据包直达手机接收端，伴随实时同步进度条与瞬时径向同步对勾脉冲。集成实时编辑、黑曜暗黑 / 透明 Alpha / 午夜磨砂展台切换、16:9 / 1:1 / 9:16 比例切换、无水印本地 60fps WebM 与 2x PNG 导出，以及收纳于右下角 data-vf-stage-chrome 浮动胶囊内的 Web / HyperFrames / Remotion 代码标签页。

- 目标受众：SaaS 产品创始人、跨端协作团队、产品营销人员与动态视觉设计师，用于制作云端接力演示画面、功能发布短视频与透明通道 UI 叠加层。
- 核心目标：交付一款确定性 60fps 高清 Canvas 2D 跨端同步动效工作室，确保在 t=0.45s-0.85s 已清晰构图并呈现活跃流光数据包传输（零空白首帧或循环断层），严格规避高辨识度商用硬件外观轮廓，在 1440x900 桌面端与 390x844 移动端均利落适配且零裁切、零胶囊重叠，支持真透明通道本地 60fps WebM 与 2x PNG 导出，且零外部网络请求。
- 语气与风格：精密暗黑玻璃 SaaS：黑曜半透平面、发丝级镜面铝边高光、电光冰青数据洪流、翠绿确认通透感与轻盈建筑级对称构图。

## 技术栈
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource-variable/space-grotesk (OFL-1.1), @fontsource-variable/inter (OFL-1.1), @fontsource-variable/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- Setup:
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false, target: 'es2020' }。
  - 在 src/main.tsx 中引入 @fontsource-variable/space-grotesk、@fontsource-variable/inter 与 @fontsource-variable/jetbrains-mono，并在首次画布绘制前等待 document.fonts.ready。
  - 将全部默认变量（[BRAND]、[SYNC_TITLE]、[PAYLOAD_LABEL]、[SYNC_STATUS]、[ACCENT_COLOR]）、4 套精密玻璃流光配色预设（冰晶青 #38BDF8、紫晶棱镜 #A78BFA、信号翠绿 #34D399、电光靛蓝 #6366F1）、底色模式（'dark'、'transparent'、'midnight'）与画幅比例（'16:9'、'1:1'、'9:16'）集中维护在 src/content.ts。
  - 在 src/engine/renderDeviceSyncFx.ts 中构建纯确定性 HTML5 Canvas 2D 跨端同步动效引擎，导出 renderAt(ctx, width, height, tSeconds, config)，严禁 Math.random() 调用且零 WebGL 依赖（确保无头 Chromium 稳定渲染与 WebM/PNG 真实透明通道），并在启动时挂载 window.__VF_RENDER_AT__ = (t: number) => void。
  - 绘制简洁抽象、无商标特征的建筑感磨砂玻璃设备剪影（极简圆角矩形桌面工作区配发丝底座细线与极简圆角矩形手持框，严禁任何商用摄像头挖孔、刘海或真实系统红黄绿窗口圆点）；宽屏下计算水平并排坐标，窄屏/竖屏（`width < 540` 或 `height > width * 1.1`）自动切换为上下错落垂直构图，确保双设备与发光三次贝塞尔数据包光流始终居中充裕、零裁切、零胶囊重叠。
  - 在 src/engine/sound.ts 中纯通过 Web Audio API 合成克制清脆的数据包抵达微响与双音谐波同步完成提示音，严格默认静音且仅在用户明确点击后解锁。
  - 在 src/engine/codeExport.ts 中构建与当前参数实时同步的 Web（独立 Canvas/HTML，仅使用本地/系统字体，严禁 CDN URL）、HyperFrames（确定性 6.0s 循环）与 Remotion（60fps TSX 合成）代码生成器。

## 变量
- [BRAND] — 虚构工作区或云协作应用名（默认：「灵桥协作」）。低调呈现在桌面工作区顶栏中的虚构 SaaS 或云同步品牌。
- [SYNC_TITLE] — 主接力同步标题（默认：「跨端工作区接力」）。显示于发射端桌面工作区卡片与展台微标处的简短标题。
- [PAYLOAD_LABEL] — 同步文件或载荷摘要（默认：「设计规范 · 14.2 MB」）。在桌面端与手机端之间流转的简洁载荷名称与体积标注。
- [SYNC_STATUS] — 同步完成胶囊文案（默认：「已同步 · 12MS」）。同步完成时呈现于手机端对勾脉冲徽章内的简短状态标签。
- [ACCENT_COLOR] — 主发光数据流色值（默认：「#38BDF8」）。驱动发光贝塞尔光桥、彗尾数据包与设备边缘高光的电光主题色。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/multidevice-laptop-to-phone-sync-fx（默认保留；删除本行即可移除）

以下「页面与区块」中的示例文案按变量默认值撰写。若替换为其他业务值，请按同等篇幅、语气与结构重写所有标题、标签与数据；布局、色彩、排版与动效保持不变。
请将全部文案、资源路径与链接集中维护在单一内容文件（如 `src/content.ts`）中并按区块组织，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/multidevice-laptop-to-phone-sync-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
