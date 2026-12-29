---
name: "侘寂水墨笔触标题动效"
name_en: "Wabi-Sabi Ink Brush Reveal Motion"
rounded: "full"
colors:
  unbleached_washi_paper: "#F3EFE6"
  aged_mulberry_edge: "#E5DEC9"
  deep_sumi_charcoal: "#1C1A18"
  diluted_ink_wash: "#4E4942"
  kiln_ash_stone: "#7D766A"
  vermilion_hanko_seal: "#C43B2B"
  moss_patina_ink: "#556852"
typography:
  poised_serif_title_quiet_craft_editorial_edition_subtitle: { family: "Cormorant Garamond", weights: [400, 500, 600, 700] }
  tracked_atelier_micro_note_controls_popover_capsule_labels: { family: "Inter", weights: [400, 500, 600] }
  geometric_hanko_engraving_accent_timecode_code_drawer: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "全出血 100vw x 100dvh 本色未漂白和纸（#F3EFE6）舞台，零页面滚动与常驻工具栏。1440x900 桌面端以宽裕留白环抱直径约 440px 的手刷水墨圆相弧、居中衬线主标与右下象限 54px 朱砂印章；390x844 竖屏移动端居中占约 76% 宽（胶囊上方预留 >= 72px 安全净空）。右下角唯一折叠胶囊距边缘 16px（高度 <= 40px）。"
radius: "朱砂几何印章边缘 4px 手工微蚀刻圆角；右下角悬浮胶囊 999px 全胶囊圆角；控制/导出弹层 14px；输入框、预设与色块 8px。"
---

# 侘寂水墨笔触标题动效 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **未漂白原浆和纸** `#F3EFE6` — 全出血 100dvh 原生手工和纸舞台，织入细腻程序化楮皮纤维
- **陈年楮皮纸边** `#E5DEC9` — 温润手抄纸缘暗角与若隐若现的天然植物纤维点缀
- **深润松烟炭墨** `#1C1A18` — 湿润浓墨圆相主笔锋、沉静 Cormorant Garamond 主标题与清晰排印
- **淡墨水韵晕染** `#4E4942` — 沿纸纹毛细渗化的柔和墨韵触须与次级干笔飞白拉丝
- **窑灰石青** `#7D766A` — 雅致副标字距、1px 书法校准细线与轻盈漂浮窑灰微尘
- **朱砂落款印泥** `#C43B2B` — 手工雕刻画角几何篆刻印章、激活控件高亮与画龙点睛之暖朱砂
- **苔藓青黛墨** `#556852` — 备选和纸主题的静谧草木点缀色与代码抽屉复制成功勾选确认色

## 字体排版
- **从容衬线主标题（QUIET CRAFT）与卷册副标** — Cormorant Garamond（OFL），字重 400/500/600/700。请自托管字体文件。
- **宽字距工坊微注、控制弹层与胶囊标签** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **几何落款印刻细节、时间码与代码抽屉** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：全出血 100vw x 100dvh 本色未漂白和纸（#F3EFE6）舞台，零页面滚动与常驻工具栏。1440x900 桌面端以宽裕留白环抱直径约 440px 的手刷水墨圆相弧、居中衬线主标与右下象限 54px 朱砂印章；390x844 竖屏移动端居中占约 76% 宽（胶囊上方预留 >= 72px 安全净空）。右下角唯一折叠胶囊距边缘 16px（高度 <= 40px）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化高 DPI HTML5 Canvas 2D 未漂白和纸（#F3EFE6）构图：楮皮纸纤维、28 束手刷松烟墨圆相弧配飞白、毛细淡墨触须、朱砂几何印章与浮游窑灰微尘。零外部笔刷或商标。

## 形状与圆角
- 圆角规范：朱砂几何印章边缘 4px 手工微蚀刻圆角；右下角悬浮胶囊 999px 全胶囊圆角；控制/导出弹层 14px；输入框、预设与色块 8px。（规范档位：`full`）

## 动效语言
- 严格由流逝秒数 t 驱动的确定性 60fps 7.5 秒无缝循环（450 帧，支持 0.5x–2.0x 变速），经由 renderWabiInkFrame(ctx, w, h, t, config) 计算并暴露 window.__vfSeek(t)，保证笔锋与墨韵 100% 可复现。
- 关键第 0 帧即刻从容成画（0.00s–1.20s）：t = 0.00s 时 28 束松烟墨圆相弧已绘制至 82%，QUIET CRAFT · VOLUME I 衬线主标与朱砂几何印章即已清晰落定。
- 干笔尾锋收笔与墨韵毛细渗化（0.00s–2.20s）：前 1.80s 干笔飞白延展至 100% 同时 18 缕淡墨触须沿纸纤维柔缓渗出 6px–18px。
- 朱砂落款印章钤印微震（2.20s–3.40s）：朱砂印章以 1.07 -> 1.00 克制压印并渗出极淡吸墨光晕，与可选寺钟泛音精准同步。
- 禅意静驻与无痕回环（3.40s–7.50s）：28 枚窑灰微尘缓缓上浮，末段外梢干笔纤丝轻缓呼气回到 t = 0.00s；遵循 prefers-reduced-motion: reduce 时静停于 t = 2.80s。

## 品牌语气
沉静内敛的日式侘寂器物美学——未漂白手工和纸、深润松烟炭墨笔锋、克制朱砂印章点睛以及极具呼吸感的建筑留白。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/wabi-sabi-ink-brush-reveal-motion · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
