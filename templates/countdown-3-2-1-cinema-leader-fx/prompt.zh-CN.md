> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 电影级 3-2-1 片头倒计时动效

请严格按照以下规范构建此网站。用你自己的业务内容替换 [VARIABLES] 中的变量默认值；其余视觉、布局与交互规范保持不变。

## 简介
为 [BRAND]（压轴主标「[FINALE_HEADLINE]」、副标题「[SUBTITLE]」、片头编号「[REEL_CODE]」、主题高光色 [ACCENT_COLOR]）构建一款纯展台 60fps 确定性现代黑白电影工作室倒计时开场动效，暴露 renderAt(ctx, width, height, tSeconds, config) 与 window.__VF_RENDER_AT__(t)。锐利精密光学十字准线、双层同心校准环、顺时针 360 度雷达扫掠光扇、克制的确定性银盐胶片颗粒与超大等宽 3-2-1 数字自 t=0.3s 起即清晰亮相，并伴随干脆利落的双叶片机械快门转场揭晓可定制杂志感压轴主标题及可选 Web Audio 1000Hz 影棚同步滴声。集成实时编辑、银盐黑曜 / 透明 Alpha / 负片纸白展台切换、16:9 / 1:1 / 9:16 比例切换、无水印本地 60fps WebM 与 2x PNG 导出，以及收纳于右下角 data-vf-stage-chrome 浮动胶囊内的 Web / HyperFrames / Remotion 代码标签页。

- 目标受众：影片剪辑师、新品发布导演、主题演讲者、直播制片人与创意工程师，用于制作锐利现代的黑白 3-2-1 影院片头倒计时与透明通道视频叠加层。
- 核心目标：交付一款确定性 60fps 高清 Canvas 2D 现代影院倒计时动效工作室，确保十字取景框、雷达扫掠与超大数字 3 在 t=0.3s-0.85s 即清晰居中、明亮醒目（零空白首帧），在 1440x900 桌面端与 390x844 移动端均利落自适应且零裁切、零胶囊重叠，支持真透明通道本地 60fps WebM 与 2x PNG 导出，且零外部网络请求。
- 语气与风格：锐利单色杂志感现代影院：深邃银盐黑曜暗房层次、瑞士建筑级光学取景十字线、纪念碑式高对比排版、精密机械快门节奏与克制克己的影棚秩序感。

## 技术栈
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource-variable/cormorant-garamond (OFL-1.1), @fontsource-variable/space-grotesk (OFL-1.1), @fontsource-variable/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- Setup:
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false, target: 'es2020' }。
  - 在 src/main.tsx 中引入 @fontsource-variable/cormorant-garamond、@fontsource-variable/space-grotesk 与 @fontsource-variable/jetbrains-mono，并在首次画布绘制前等待 document.fonts.ready。
  - 将全部默认变量（[BRAND]、[FINALE_HEADLINE]、[SUBTITLE]、[REEL_CODE]、[ACCENT_COLOR]）、4 套单色杂志感高光预设（光学银白 #F4F4F0、讯号红 #EF4444、钨丝琥珀 #F59E0B、冰川银灰 #CBD5E1）、快门转场样式（'iris-blades'、'split-gate'）、展台底色模式（'dark'、'transparent'、'paper'）与画幅比例（'16:9'、'1:1'、'9:16'）集中维护在 src/content.ts。
  - 在 src/engine/renderCinemaLeaderFx.ts 中构建纯确定性 HTML5 Canvas 2D 影院倒计时引擎，导出 renderAt(ctx, width, height, tSeconds, config)，严禁 Math.random() 调用且零 WebGL 依赖（采用按帧哈希种子伪随机数绘制克制的确定性银盐胶片颗粒与微尘），并在启动时挂载 window.__VF_RENDER_AT__ = (t: number) => void。
  - 等比缩放双层同心校准环（`outerR = min(width, height) * 0.30`）、外围四角 L 形取景框（`inset >= 5.5%`）、雷达圆锥扫掠扇区、居中超大 3-2-1 数字及经 `ctx.measureText` 动态自适应字号的杂志感压轴主标题，确保每个角标序号与快门叶片在 1440x900 桌面端与 390x844 移动端均锐利呈现、零裁切、零胶囊重叠。
  - 在 src/engine/sound.ts 中纯通过 Web Audio API 合成经典清脆的 1000Hz 影棚同步滴声（3、2、1 节拍各触发 55ms 平滑包络正弦脉冲，并在 t = 3.00s 触发利落双谐波机械快门脆响与揭幕音），严格默认静音且仅在用户明确点击后解锁。
  - 在 src/engine/codeExport.ts 中构建与当前参数实时同步的 Web（独立 Canvas/HTML，仅使用本地/系统字体，严禁 CDN URL）、HyperFrames（确定性 5.5s 循环）与 Remotion（60fps TSX 合成）代码生成器。

## 变量
- [BRAND] — 虚构影业工作室或出品方（默认：「巨石影研」）。显示于左上角取景器遥测区与压轴眉标处的虚构工作室或制片厂名。
- [FINALE_HEADLINE] — 快门揭幕后的压轴主标（默认：「正式开映」）。在 3-2-1 机械快门切开后醒目亮相的 1-3 词杂志感主标题。
- [SUBTITLE] — 压轴杂志感副标题（默认：「主片首映 · 卷一」）。位于压轴主标下方的简洁大写追踪副铭文（严禁公历年份）。
- [REEL_CODE] — 取景器卷号与帧率标（默认：「REEL 01 · 60FPS」）。呈现于右上角取景框处的专业电影片头技术标识。
- [ACCENT_COLOR] — 主雷达指针与提示高光色值（默认：「#F4F4F0」）。驱动雷达扫掠指针、节拍提示光环与快门棱边微光的单色银白或讯号高光色。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/countdown-3-2-1-cinema-leader-fx（默认保留；删除本行即可移除）

以下「页面与区块」中的示例文案按变量默认值撰写。若替换为其他业务值，请按同等篇幅、语气与结构重写所有标题、标签与数据；布局、色彩、排版与动效保持不变。
请将全部文案、资源路径与链接集中维护在单一内容文件（如 `src/content.ts`）中并按区块组织，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/countdown-3-2-1-cinema-leader-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
