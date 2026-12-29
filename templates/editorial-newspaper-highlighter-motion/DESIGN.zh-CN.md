---
name: "报刊社论荧光笔划词动效"
name_en: "Editorial Newspaper Highlighter Motion"
rounded: "none"
colors:
  warm_archival_newsprint: "#F4EFE3"
  aged_rag_margin: "#E8DFCC"
  letterpress_carbon_ink: "#191714"
  graphite_column_ink: "#595248"
  translucent_amber_marker: "#F5B82E"
  vermilion_editorial_marker: "#E24A2B"
  archival_hairline_rule: "#C7BAA3"
  documentary_spotlight_umber: "#211C16"
  studio_slate_capsule: "#26221D"
  signal_moss_confirm: "#15803D"
typography:
  broadsheet_masthead_editorial_headline: { family: "Playfair Display", weights: [600, 700, 800] }
  featured_newspaper_column_pull_quote: { family: "Newsreader", weights: [400, 500, 600] }
  controls_popover_labels_preset_buttons: { family: "Inter", weights: [400, 500, 600] }
  timeless_edition_folio_marginal_callout_badge_code_drawer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全出血 100vw x 100dvh 暖调档案新闻纸（#F4EFE3）舞台，零页面滚动、零常驻顶栏/侧栏/底栏。1440x900 桌面端略带 3D 微倾的宽幅报刊占约 86% 宽 × 84% 高，呈现地道多栏层级（核心聚焦主栏 + 低对比度辅助侧栏 + 右侧页边批注区）；390x844 移动端与 9:16 竖屏模式无缝切换为锐利竖版单栏剪报，占据约 90% 宽 × 82% 高，大号 Playfair Display 标题（有效尺寸 >= 28px）配舒展 Newsreader 正文（有效尺寸 >= 16px），页边批注徽章工整落位于引文正下方，零裁切、零遮挡、零大片死白。右下角唯一折叠态悬浮胶囊距视口边缘 16px（高度 <= 40px）。"
radius: "报刊剪报纸张边缘采用 4px 利落纸切小圆角；朱红页边批注印章采用 6px 圆角；右下角悬浮胶囊采用 999px 全胶囊圆角；暖炭控制/导出弹层采用 16px 圆角；墨水色板、实时输入框与代码标签页采用 10px 圆角。"
---

# 报刊社论荧光笔划词动效 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖调档案新闻纸** `#F4EFE3` — 全出血 100dvh 纹理棉浆新闻纸底色与报刊主纸基
- **陈旧棉浆纸边** `#E8DFCC` — 细腻纸纤维噪点、档案版面外缘泛黄渐变与折痕微阴影
- **凸版炭黑油墨** `#191714` — 高对比度主衬线大标题、双线报头与核心社论段落油墨色
- **石墨副栏字墨** `#595248` — 周边陪衬报纸正文、首字下沉细节与永恒版次眉脚字色
- **半透明琥珀记号笔** `#F5B82E` — 第一道正片叠底半透明斜头毡尖荧光笔触与自然墨水渗透高亮
- **朱红编辑记号笔** `#E24A2B` — 第二道醒目荧光划词笔触、页边批注强调徽章与手绘括号线
- **档案细分割线** `#C7BAA3` — 清晰 1px 报刊分栏细线、报头双横线与页边引导线
- **纪录片聚光深褐** `#211C16` — 柔和半透明径向压暗暗角，突出当前正在高亮的核心金句
- **暖炭石板胶囊** `#26221D` — 在暖色新闻纸上清晰反差的右下角深炭玻璃悬浮胶囊与弹层底色
- **信号苔绿确认色** `#15803D` — 代码抽屉复制成功勾选提示与活跃播放确认微光

## 字体排版
- **报刊报头与社论大标题** — Playfair Display（OFL），字重 600/700/800。请自托管字体文件。
- **核心新闻专栏正文与引文** — Newsreader（OFL），字重 400/500/600。请自托管字体文件。
- **控制弹层标签与预设按钮** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **永恒卷期眉脚、页边批注徽章与代码抽屉** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全出血 100vw x 100dvh 暖调档案新闻纸（#F4EFE3）舞台，零页面滚动、零常驻顶栏/侧栏/底栏。1440x900 桌面端略带 3D 微倾的宽幅报刊占约 86% 宽 × 84% 高，呈现地道多栏层级（核心聚焦主栏 + 低对比度辅助侧栏 + 右侧页边批注区）；390x844 移动端与 9:16 竖屏模式无缝切换为锐利竖版单栏剪报，占据约 90% 宽 × 82% 高，大号 Playfair Display 标题（有效尺寸 >= 28px）配舒展 Newsreader 正文（有效尺寸 >= 16px），页边批注徽章工整落位于引文正下方，零裁切、零遮挡、零大片死白。右下角唯一折叠态悬浮胶囊距视口边缘 16px（高度 <= 40px）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化高 DPI HTML5 Canvas 2D 暖调档案新闻纸（#F4EFE3）宽幅报刊视觉：离屏缓存的确定性棉浆纤维噪点与微细网点纸纹、无公历日期的双线报头与分栏线、锐利 Playfair Display 与 Newsreader 铅印排版、带正片叠底与端头积墨质感的多层斜头毡尖荧光笔触、手绘页边括号徽章及纪录片柔光暗角。零外部照片、零位图、零真实报社商标。

## 形状与圆角
- 圆角规范：报刊剪报纸张边缘采用 4px 利落纸切小圆角；朱红页边批注印章采用 6px 圆角；右下角悬浮胶囊采用 999px 全胶囊圆角；暖炭控制/导出弹层采用 16px 圆角；墨水色板、实时输入框与代码标签页采用 10px 圆角。（规范档位：`none`）

## 动效语言
- 严格由流逝秒数 t 驱动的确定性 60fps 7.5 秒纪录片无缝循环（450 帧，支持 0.5x–2.0x 变速），经由 renderBroadsheetFrame(ctx, w, h, t, config) 纯函数计算并对外暴露 window.__vfSeek(t)，确保每道斜头荧光笔多边形、镜头微推进、聚光暗角与页边徽章滑入 100% 可复现。
- 关键第 0 帧即刻登场（0.00s–0.80s）：纹理档案报刊栏、报头（THE MERIDIAN LEDGER · VOL. XIV · EDITION NO. 42）、粗体 Playfair Display 大标题（Why Focused Teams Outbuild Giants）与清晰 Newsreader 核心段落于 t = 0.00s 即在 -2.0° 纪录片微倾镜头下 100% 锐利呈现，同时半透明琥珀荧光笔（#F5B82E）已然划过 [HIGHLIGHT_1]（「ship ten times faster」）约 55% 进度，令首帧瞬间传达鲜明纪录片划词张力。
- 琥珀笔触落位与聚光锁定（0.00s–2.20s）：有机斜头琥珀荧光笔依托确定性 Mulberry32 随机羽化笔锋、18° 斜切起落笔端、起止点轻微积墨与真实 Canvas 正片叠底混合完成 [HIGHLIGHT_1] 全程划词，确保铅印炭黑字母 100% 锐利透出；与此同时镜头平滑微推（1.00x -> 1.045x），暖深褐聚光暗角柔和压暗四周辅助栏位。
- 朱红二段划词与页边批注显现（2.20s–4.50s）：明快半透明朱红荧光笔（#E24A2B）自左向右动态扫过 [HIGHLIGHT_2]（「zero design debt」），伴随手绘档案括号线勾勒成形并将 [MARGIN_NOTE]（「KEY FINDING · 01」）徽章利落滑入页边（竖屏移动端稳妥锚定于引文下方）。
- 纪录片定格与无缝回归（4.50s–7.50s）：4.50s–6.30s 期间双色荧光笔触、锐利衬线专栏与页边批注徽章伴随 3px 级微幅纪录片镜头漂移稳健停留便于阅读；6.30s–7.50s 朱红笔触柔滑褪回、镜头无缝复位至 t = 0.00s 琥珀划词进行态。遵循 prefers-reduced-motion: reduce 时定格于双色高亮巅峰帧（t = 4.90s），同时保持实时改字、拖轨与导出完全可用。

## 品牌语气
档案感、权威、纪录片质感、触感温润——温暖棉浆新闻纸上的铅印炭黑字迹，被通透的琥珀与朱红毡尖荧光笔触点亮。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/editorial-newspaper-highlighter-motion · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
