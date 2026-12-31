---
name: "3D 瑞士机械八音盒工坊"
name_en: "3D Swiss Mechanical Music Box Atelier"
rounded: "full"
colors:
  vellum_parchment: "#F5EFE4"
  linen_bench: "#EAE0CE"
  ivory_cardstock: "#FDFBF6"
  walnut_ink: "#221812"
  umber_muted: "#5E5146"
  burnished_gilt_brass: "#C59338"
  billiard_emerald: "#165242"
  burgundy_wax: "#8C2F39"
  blued_spring_steel: "#566370"
typography:
  display_headings_atelier_wordmark_lid_plaque_engraving_and_keepsake_title: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  ui_controls_camera_pills_composer_tabs_finish_cards_and_body_text: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  musical_pitch_labels_g3_g6_bpm_readout_cylinder_degrees_mainspring_percentage_and_share_hash: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "桌面端采用全视口分栏工作区（100dvh，无页面多余滚动），包含 60px 顶部工坊标尺栏、左侧 64% 无遮挡 3D 工作台舞台与右侧 36%（440–490px）象牙纸编曲台，中间以 1px 鎏金细线（#D9CBB4）分隔；卡片内边距 16–20px，胶囊间距 8px。小于 1024px 视口平滑切换为纵向滚动布局，350–400px 3D 首屏视口下方衔接标签式编曲与琴盒定制面板，外边距 16px。"
radius: "柔和传世器物几何圆角：卡片与抽屉面板 12px，机位与旋律选择胶囊 999px，18×32 音钉格 4px 俐落倒角。"
---

# 3D 瑞士机械八音盒工坊 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **羊皮纸米白** `#F5EFE4` — 暖纸质感工坊画布、工作台底色与浅色页面主表面
- **亚麻工作台** `#EAE0CE` — 内凹绘图面板、钢琴卷帘未激活格、胶囊轨道与细腻分隔底色
- **象牙卡纸** `#FDFBF6` — 悬浮编曲卡片、机械遥测条、弹窗与高对比度页脚署名底托
- **胡桃墨褐** `#221812` — 高对比度主标题、正文字色与深胡桃木琴盒基调
- **棕褐次墨** `#5E5146` — 次级技术注释、音高标签与说明文字（在暖纸上满足 WCAG AA）
- **鎏金黄铜** `#C59338` — 3D 音钉黄铜滚筒、齿轮、发条钥匙、激活音钉与嵌线描边
- **台球祖母绿** `#165242` — 琴盒天鹅绒内衬、首屏桌垫强调色、主播放按钮与激活态
- **勃艮第火漆红** `#8C2F39` — 播放头指针、音齿拨动高光、火漆印章与活动指示色
- **烤蓝弹簧钢** `#566370` — 18 齿声学钢梳、精密螺钉与钟表细线点缀

## 字体排版
- **展示标题、工坊标识字、盒盖铭牌刻字与纪念卡标题** — Cormorant Garamond（OFL），字重 500/600/700。请自托管字体文件。
- **界面控件、机位胶囊、编曲标签页、材质卡片与正文** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **音高标签（G3–G6）、BPM 读数、滚筒转角、发条储能与分享哈希** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：桌面端采用全视口分栏工作区（100dvh，无页面多余滚动），包含 60px 顶部工坊标尺栏、左侧 64% 无遮挡 3D 工作台舞台与右侧 36%（440–490px）象牙纸编曲台，中间以 1px 鎏金细线（#D9CBB4）分隔；卡片内边距 16–20px，胶囊间距 8px。小于 1024px 视口平滑切换为纵向滚动布局，350–400px 3D 首屏视口下方衔接标签式编曲与琴盒定制面板，外边距 16px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码程序化 Three.js 3D 雕塑与 512px–1024px 高清 CanvasTexture 工艺贴图，零外部位图、HDRI 或 CDN：覆盖胡桃瘤木、高山樱桃木与望加锡乌木镶嵌木纹、钟表珍珠纹黄铜底板、车床径向拉丝黄铜滚筒、定向拉丝弹簧钢 18 齿音梳、祖母绿/酒红短绒毛毡，以及可动态重绘的盒盖内侧黄铜铭牌。

## 形状与圆角
- 圆角规范：柔和传世器物几何圆角：卡片与抽屉面板 12px，机位与旋律选择胶囊 999px，18×32 音钉格 4px 俐落倒角。（规范档位：`full`）

## 动效语言
- 物理驱动的黄铜滚筒连续旋转，与 32 拍播放头角度（每循环 0 至 2*PI 弧度）严格同步。
- 每当凸起黄铜音钉掠过拨弦线，18 枚拉丝钢音齿均触发独立阻尼简谐弹簧振动并闪现鎏金/火漆红齿尖反光。
- 啮合黄铜齿轮组与双叶空气阻尼调速风叶按速率成比例旋转，暂停或储能耗尽时顺滑惯性停转。
- 斜角水晶观景盒盖平滑缓动开合（默认敞开 74 度；闭合至 0 度伴随柔和木质落锁感）。
- 点击上弦发条时蝴蝶形黄铜钥匙平滑旋转四分之一圈，并与 3 声清脆 Web Audio 棘轮拟音精准同步。
- 在全景鉴赏、音梳微距、齿轮机芯与顶视蓝图机位间执行平滑三次缓动运镜，并保留完整 OrbitControls 交互。
- 遵循 prefers-reduced-motion 偏好，关闭待机微摆、机位即时切换，并以简洁齿尖高亮脉冲替代高频抖动。

## 品牌语气
精雅的瑞士制表工艺感、暖调羊皮纸编辑级精密排版与沉静愉悦的感官体验，绝不杂乱或浮夸。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-swiss-mechanical-music-box-atelier · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
