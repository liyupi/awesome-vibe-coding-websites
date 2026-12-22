---
name: "手作抹茶品鉴室"
name_en: "Artisanal Matcha Tea Tasting Room"
colors:
  hinoki_paper: "#F6F3EC"
  stone_surface: "#ECE6DA"
  raku_ink: "#1C1B18"
  moss_muted: "#5E5A50"
  jade_matcha: "#3D6B3E"
  celadon_tint: "#DCE6D8"
typography:
  display_headings_cultivar_titles: { family: "Fraunces", weights: [400, 500, 600] }
  body_copy_ui_controls: { family: "Plus Jakarta Sans", weights: [400, 500, 600] }
  mill_metrics_water_temp_timers: { family: "IBM Plex Mono", weights: [400, 500] }
spacing: "充裕的建筑感留白（桌面端 py-20 至 py-28），清晰 1px 暖石细线边框（#DDD5C7），max-w-6xl 容器搭配通透的非对称 12 列编辑网格。"
radius: "克制的建筑感微圆角（摄影画幅与按钮采用 2px-6px，模态抽屉采用 8px），保持典雅画廊质感。"
---

# 手作抹茶品鉴室 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **桧木和纸** `#F6F3EC` — 主暖灰泥与和纸页面画布
- **温石台面** `#ECE6DA` — 次级内凹卡片与茶席台面底色
- **乐烧墨黑** `#1C1B18` — 主炭黑正文墨色与标题
- **苔影静灰** `#5E5A50` — 次级图注与风味品鉴笔记文字
- **玉露翠绿** `#3D6B3E` — 主仪式抹茶强调色与交互按钮
- **青瓷浅釉** `#DCE6D8` — 柔和亮点徽章与激活态冲泡胶囊

## 字体排版
- **展示标题与茶种名录** — Fraunces（OFL），字重 400/500/600。请自托管字体文件。
- **正文文案与界面控件** — Plus Jakarta Sans（OFL），字重 400/500/600。请自托管字体文件。
- **石磨参数、水温与计时器** — IBM Plex Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：充裕的建筑感留白（桌面端 py-20 至 py-28），清晰 1px 暖石细线边框（#DDD5C7），max-w-6xl 容器搭配通透的非对称 12 列编辑网格。
- 圆角：克制的建筑感微圆角（摄影画幅与按钮采用 2px-6px，模态抽屉采用 8px），保持典雅画廊质感。

## 动效语言
- 柔和的 600ms ease-out 区块渐显上浮入场
- 切换茶种时平滑插值过渡的 SVG 感官五维雷达图
- 实时 30 秒点茶计时过程中的舒缓环形进度条与 W 字击拂节拍脉动

## 视觉与图像风格
四张由 VibeFather 使用 Nano Banana 生成的暖自然光全幅摄影作品，本地下载至 public/images/ 并通过相对路径 ./images/ 引用。保持摄影画幅完整不裁切，采用标准 16:9 或 4:3 画框并配克制细致的图注。

## 品牌语气
静谧、从容、富有触感且专业深厚——宛如京都建筑专著与石臼茶磨手记，而非浮夸的养生营销。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/artisanal-matcha-tea-tasting-room · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
