---
name: "极简瑞士风人物字幕条动效"
name_en: "Minimal Lower Third Name Banner FX"
rounded: "none"
colors:
  documentary_studio_matte: "#0E1015"
  lower_third_slate_plate: "#171A22"
  swiss_grid_hairline: "#2B313F"
  swiss_signal_vermilion: "#E5482E"
  editorial_cobalt_blue: "#2563EB"
  archival_chalk_white: "#F8FAFC"
  subtitle_graphite_silver: "#A1A9B8"
  warm_archival_paper: "#F4F1EA"
  swiss_ink_charcoal: "#14161B"
typography:
  primary_speaker_name_display_control_pill_ui: { family: "Inter Variable", weights: [400, 500, 600, 700] }
  editorial_italic_role_studio_affiliation_accent: { family: "Newsreader Variable", weights: [400, 500] }
  editorial_chapter_kicker_city_index_safe_frame_telemetry_code_tabs: { family: "JetBrains Mono Variable", weights: [500, 600] }
spacing: "全视口锁定零滚动展台画布（`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 pb-20 sm:p-6`）。16:9 广播叠加展台按安全视口比例利落铺展（`max-w-[1280px] w-full aspect-video max-h-[calc(100dvh-108px)]`），将比例考究、体量饱满的瑞士人物字幕条稳妥安放在标题安全边距内，并采用与 `clamp` 等效的画布比例响应字号，确保发言人姓名、职务、机构与右侧索引栏在 1440x900 桌面端与 390x844 移动端均绝不裁切、不怪异折行，亦不与右下角控制胶囊碰撞。"
radius: "2px 锐利瑞士建筑底板转角（刻意保留锋利编辑精度）、0px 基准细线与强调方标、9999px 右下角磨砂控制胶囊，16px 向上浮现 Studio 抽屉。"
---

# 极简瑞士风人物字幕条动效 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **纪录片暗灰展台** `#0E1015` — 默认深色广电展台画布底色，凸显利落的瑞士排版对比与极细线清晰度
- **字幕条岩灰底板** `#171A22` — 托举发言人姓名、头衔与右侧索引栏的建筑感深石墨底板
- **瑞士网格极细线** `#2B313F` — 锐利 1px 结构描边、垂直分栏线与克制的广电安全区四角括号
- **瑞士信号朱红** `#E5482E` — 默认 [ACCENT_HEX]，驱动 4px 垂直锚定柱、动态基准细线扫绘与章节小方标
- **编辑钴蓝** `#2563EB` — 次级瑞士强调色片与柔和广电监视器遥测高光
- **典藏粉笔白** `#F8FAFC` — 暗色底板上的高对比发言人主标题与利落右下角浮动控件图标
- **副标石墨银** `#A1A9B8` — 发言人头衔副标、所属机构、等宽城市索引与等宽时间码读数
- **暖调典藏纸** `#F4F1EA` — 除演播室暗灰与透明 Alpha 棋盘格外的可选明亮纪录片印刷编辑展台预设
- **瑞士墨炭黑** `#14161B` — 切换至暖调典藏纸底色时的高对比主发言人文字与边框墨色

## 字体排版
- **发言人主标题显示与控制胶囊界面** — Inter Variable（OFL），字重 400/500/600/700。请自托管字体文件。
- **编辑斜体头衔与所属机构韵味排版** — Newsreader Variable（OFL），字重 400/500。请自托管字体文件。
- **章节眉标、城市索引、安全框遥测与代码标签页** — JetBrains Mono Variable（OFL），字重 500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全视口锁定零滚动展台画布（`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 pb-20 sm:p-6`）。16:9 广播叠加展台按安全视口比例利落铺展（`max-w-[1280px] w-full aspect-video max-h-[calc(100dvh-108px)]`），将比例考究、体量饱满的瑞士人物字幕条稳妥安放在标题安全边距内，并采用与 `clamp` 等效的画布比例响应字号，确保发言人姓名、职务、机构与右侧索引栏在 1440x900 桌面端与 390x844 移动端均绝不裁切、不怪异折行，亦不与右下角控制胶囊碰撞。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化高清 HTML5 Canvas 2D 瑞士编辑广播动态图形：建筑感岩灰字幕条底板、4px 朱红锚定柱、带流动高光的 1px 基准线扫绘、基线遮罩裁剪的 Neo-Grotesque + Newsreader + JetBrains Mono 排版、右侧结构化索引栏、仅在非透明预览态显示的微妙广电安全区角标，以及透明模式下的利落 CSS Alpha 棋盘格。零外部图片。

## 形状与圆角
- 圆角规范：2px 锐利瑞士建筑底板转角（刻意保留锋利编辑精度）、0px 基准细线与强调方标、9999px 右下角磨砂控制胶囊，16px 向上浮现 Studio 抽屉。（规范档位：`none`）

## 动效语言
- 确定性 60fps renderAt(ctx, width, height, tSeconds, config) 无缝 6.0 秒广播人物底栏循环并挂载至 window.__VF_RENDER_AT__(t)。实时页面立即自 t = 0.78s（完全定格的高清晰呈现态）起播，确保首帧渲染即锐利均衡、一目了然。在 t = 0.0s..0.70s 间瑞士入场编排干脆利落：4px 朱红垂直锚定柱迅捷延展至满高（`t = 0.0s..0.24s`），底板与 1px 水平基准线自左向右顺滑扫出（`t = 0.08s..0.44s`），粗体发言人姓名 `[SPEAKER_NAME]` 穿出基线裁剪遮罩稳健升起（`t = 0.14s..0.54s`，至 `t = 0.40s` 已达 >82% 清晰可读），错落跟进的头衔/机构（`[SPEAKER_ROLE] · [BRAND]`）、章节眉标（`[SHOW_TAG]`）与右侧城市索引（`[LOCATION_TAG]`）于 `t = 0.70s` 彻底定格锐利。启用 prefers-reduced-motion 时静态定格于 t = 0.78s。
- 静谧编辑停留段（`t = 0.70s..4.85s`）：一道极克制的细微光学高光沿 1px 水平基准线单次优雅滑过（`t = 1.6s..2.6s`），同时一条精致 1.5px 朱红微进度线沿底板下边缘由 0% 匀速推进至 100%。
- 精准逆向收束与锚点接缝（`t = 4.85s..6.0s`）：发言人文字顺滑沉回基线遮罩（`t = 4.85s..5.35s`），水平基准线折叠回收至发光朱红锚定柱（`t = 5.35s..5.72s`），锚定柱在循环边界（`t = 5.72s..6.0s` 无缝衔接入 `t = 0.0s`）始终保持克制微亮，杜绝循环接缝出现任何死黑空白帧。

## 品牌语气
瑞士国际主义编辑纪录片气质：建筑级细线精度、克制的朱红强调、美术馆级字体层级，以及静谧利落的机械秩序感。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/minimal-lower-third-name-banner-fx · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
