---
name: "杂志画册 3D 翻页动效"
name_en: "Editorial Magazine Cover Flip"
rounded: "none"
colors:
  museum_cream_table: "#F5F0E6"
  archival_cotton_leaf: "#FCF9F2"
  limestone_binding_sand: "#E4DAC8"
  obsidian_editorial_ink: "#1C1917"
  warm_graphite_stone: "#57534E"
  terracotta_clay_plate: "#B85D3B"
  sunlit_ochre_brass: "#C4954E"
  patina_sage_umber: "#5E6E5B"
typography:
  editorial_monograph_headlines_italic_issue_titles_plate_numerals: { family: "Cormorant Garamond", weights: [400, 500, 600, 700] }
  running_headers_plate_captions_controls_popover_capsule_buttons: { family: "Plus Jakarta Sans", weights: [400, 500, 600] }
  folio_page_numbers_timecode_code_drawer: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "全出血 100vw x 100dvh 暖色博物馆奶油（#F5F0E6）舞台，零页面滚动与常驻工具栏。1440x900 桌面端展开专著居中占约 78% 宽 × 74% 高，配亚麻书封边、叠页切口与中脊阴影；390x844 竖屏移动端居中占约 93% 宽并放大清晰排版比例（胶囊上方预留 >= 72px 安全净空）。右下角唯一折叠胶囊距边缘 16px（高度 <= 40px）。"
radius: "亚麻书封边缘 3px 微圆角，翻动纸页 1px 利落书角；右下角悬浮胶囊 999px 全胶囊圆角；控制/导出弹层 14px；输入框与配色色块 8px。"
---

# 杂志画册 3D 翻页动效 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **博物馆奶油展台** `#F5F0E6` — 全出血 100dvh 暖调典藏画廊桌面，环抱居中展开的建筑专著
- **典藏纯棉书页** `#FCF9F2` — 细腻无涂布哑光纸面，作为左右翻开对页的纯净基底
- **石灰岩装帧沙色** `#E4DAC8` — 精致内凹书封硬壳边缘、叠层切口纸边与柔和暗影过渡
- **黑曜石排印墨黑** `#1C1917` — 高对比经典 Cormorant Garamond 衬线主标、页码数字与 1px 排版细线
- **暖调石墨石青** `#57534E` — 从容克制的页眉栏、图版注释与细腻正文章节节选
- **陶土砖红版画色** `#B85D3B` — ISSUE 01 · FORM 标志性暖调建筑版画主题色与激活控件高亮色
- **日光赭石黄铜** `#C4954E` — ISSUE 02 · LIGHT 对角天光光束建筑版画主题色
- **苔灰胡桃木褐** `#5E6E5B` — ISSUE 03 · CRAFT 极简器物榫卯版画主题色与代码复制勾选确认色

## 字体排版
- **画册专著主标题、斜体期号与版画编号** — Cormorant Garamond（OFL），字重 400/500/600/700。请自托管字体文件。
- **页眉跑马、图版说明、控制弹层与胶囊按钮** — Plus Jakarta Sans（OFL），字重 400/500/600。请自托管字体文件。
- **对页页码、时间码与代码抽屉** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：全出血 100vw x 100dvh 暖色博物馆奶油（#F5F0E6）舞台，零页面滚动与常驻工具栏。1440x900 桌面端展开专著居中占约 78% 宽 × 74% 高，配亚麻书封边、叠页切口与中脊阴影；390x844 竖屏移动端居中占约 93% 宽并放大清晰排版比例（胶囊上方预留 >= 72px 安全净空）。右下角唯一折叠胶囊距边缘 16px（高度 <= 40px）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化高 DPI HTML5 Canvas 2D 暖色博物馆奶油（#F5F0E6）画廊对页：亚麻精装封面、棉纸质感、3 幅原创极简几何建筑版画与 32 条曲面 3D 透视翻页光影。零外部照片或商标。

## 形状与圆角
- 圆角规范：亚麻书封边缘 3px 微圆角，翻动纸页 1px 利落书角；右下角悬浮胶囊 999px 全胶囊圆角；控制/导出弹层 14px；输入框与配色色块 8px。（规范档位：`none`）

## 动效语言
- 严格由流逝秒数 t 驱动的确定性 60fps 7.8 秒无缝循环（468 帧，支持 0.5x–2.0x 变速），经由 renderMagazineFrame(ctx, w, h, t, config) 计算并暴露 window.__vfSeek(t)，确保 3D 翻页折角与光影 100% 可复现。
- 关键第 0 帧即刻典雅展开（0.00s–1.10s）：展开的 ISSUE 01 · FORM 对页在 t = 0.00s 即居中锐利呈现经典衬线主标与陶土拱廊几何版画。
- 第 1 次翻页（1.10s–2.60s）：右页以 32 条曲面网格带在 1.50s 内优雅跨越书脊翻向左侧，完整呈现折脊高光与背阴并平稳落定 ISSUE 02 · LIGHT。
- 第 2 段静赏与第 2 次翻页（2.60s–5.20s）：静赏 ISSUE 02 · LIGHT 后经 1.50s 3D 翻页优雅揭晓 ISSUE 03 · CRAFT 极简木石版画。
- 第 3 段静赏与无痕回归（5.20s–7.80s）：静赏后以 1.50s 翻页无痕回到 ISSUE 01 · FORM；点击书页跳期、空格暂停，遵循 prefers-reduced-motion: reduce 时静停于 t = 0.00s。

## 品牌语气
静奢博物馆建筑专著质感——暖调典藏棉纸、从容经典衬线排版、日光洒落的几何建筑构图与舒缓真实的纸页物理翻折。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/editorial-magazine-cover-flip · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
