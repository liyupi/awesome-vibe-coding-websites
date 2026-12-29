> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 动感降价促销冲击动效

请严格按照以下规范构建本网站。将其中的 [VARIABLES] 替换为你自己的值，其余布局、样式与交互保持不变。

## 简介
面向 [BRAND] 打造的纯舞台 60fps 确定性降价促销冲击动效工作台，暴露 `renderAt(t)` 与 `window.__VF_RENDER_AT__(t)`。置身于富有俏皮弹性张力的暗黑伏特金融舞台，高光优惠卡片在 `t=0.4s` 即已清晰明亮成画，随后动态斜向激光划痕利落斩断 [ORIGINAL_PRICE]，大号优惠价 [OFFER_PRICE] 携弹性冲击波环、确定性几何火花爆发、[OFFER_BADGE] 锁定徽章与手势解锁的 Web Audio 重击提示音震撼砸落舞台中央。支持响应式 16:9 / 1:1 / 9:16 构图、透明通道/纯暗底背景切换、实时编辑文案/价格/强调色、无水印本地导出 60fps WebM 与 2x PNG，以及 Web / HyperFrames / Remotion 代码片段复制。

- 目标受众：打造高冲击力首发降价短视频、定价公布片头与透明促销叠加层的 SaaS 创始人、独立产品开发者、增长营销人员及动效编辑。
- 核心目标：交付占据 85%+ 视口面积的确定性 60fps 高分屏 Canvas 2D 降价冲击工作台，确保主视觉优惠卡与字标在 `t=0.4s-0.8s` 即明亮清晰成画，兼顾手机竖屏与桌面宽屏零裁切适配、真透明 WebM/PNG 导出及零外部网络请求。
- 语气风格：灵动俏皮的动能张力融合电光伏特暗黑精密质感：醒目超大等宽价格、利落曜黑卡片反光、高对比霓虹酸绿与珊瑚红光束爆发，零冗余干扰。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource-variable/space-grotesk (OFL-1.1)、@fontsource-variable/inter (OFL-1.1)、@fontsource-variable/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 以及 `build: { sourcemap: false, target: 'es2020' }`。
  - 在 `src/main.tsx` 中直接引入 `@fontsource-variable/space-grotesk`、`@fontsource-variable/inter` 与 `@fontsource-variable/jetbrains-mono`，并在首次画布绘制前等待 `document.fonts.ready`。
  - 将全部默认变量（[BRAND]、[OFFER_BADGE]、[ORIGINAL_PRICE]、[OFFER_PRICE]、[ACCENT_COLOR]）、可编辑 CTA 副标（「终身专业版授权 · 即刻解锁」）、强调色色板、背景模式（`'volt-dark'`、`'obsidian'`、`'transparent'`）、画幅比例（`'16:9'`、`'1:1'`、`'9:16'`）与界面文案集中维护在 `src/content.ts`。
  - 在 `src/engine/renderPriceSlamFx.ts` 中构建确定性 HTML5 Canvas 2D 动效引擎并导出 `renderAt(ctx, width, height, tSeconds, config)`，全程禁止调用 `Math.random()`（所有火花与冲击波粒子均由确定性三角函数/哈希种子驱动），同时在挂载时绑定 `window.__VF_RENDER_AT__ = (t: number) => void`，方便自动化逐帧采集或外部时间轴精准跳转至任意秒数 `t`。
  - 在 `src/engine/sound.ts` 中通过 Web Audio API 合成干脆的激光划斩呼啸音、阻尼低频砸落重击与清亮首发和弦提示音，严格在用户手势后解锁且默认静音。
  - 在 `src/engine/codeExport.ts` 中构建实时随参数同步的 Web（独立 Canvas/HTML）、HyperFrames（确定性时间轴合成）与 Remotion（60fps TSX 合成）代码片段生成器。

## 变量
- [BRAND] — 产品或优惠方案名称（默认：「脉动套件 Pro」）。醒目展示于主优惠卡片顶部的虚构产品或方案标题。
- [OFFER_BADGE] — 折扣徽章胶囊文案（默认：「立省 75% · 首发特惠」）。悬浮于砸落优惠价上方或一侧的利落促销徽章（不含日期与年份）。
- [ORIGINAL_PRICE] — 原始划线标价（默认：「¥199」）。将被动态斜向激光划痕斩断的折扣前原价。
- [OFFER_PRICE] — 冲击砸落优惠价（默认：「¥49」）。携弹性冲击波震撼落入舞台中央的超大折后价。
- [ACCENT_COLOR] — 核心电光强调色 HEX（默认：「#B6FF3B」）。驱动优惠价辉光、扩散冲击波环与省钱徽章的伏特金融核心高亮色。
- [CREDIT] — 在页脚（Studio 抽屉底部）保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/kinetic-price-drop-discount-slam-fx（默认：保留；删除此行可移除）

以下「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、语气和结构改写每一处标题、段落、标签与图示；布局、配色、字体与动效严格保持不变。
请将全部文案、素材路径与链接集中存放在单个内容文件（如 `src/content.ts`）并按区块键名组织，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/kinetic-price-drop-discount-slam-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
