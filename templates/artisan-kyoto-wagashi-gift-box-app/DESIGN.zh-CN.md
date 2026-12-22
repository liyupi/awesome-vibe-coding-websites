---
name: "京都匠心和菓子礼盒 App"
name_en: "Artisan Kyoto Wagashi Gift Box App"
colors:
  unbleached_washi: "#F5EFE4"
  hinoki_cypress: "#E7DAC3"
  urushi_lacquer: "#1E1A18"
  uji_matcha: "#4B6E47"
  camellia_vermilion: "#B83B35"
  yuzu_gold: "#D9A84E"
typography:
  atelier_wordmark_confection_names_washi_blessing_card: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  mobile_tabs_flavor_notes_furoshiki_picker_ctas: { family: "Plus Jakarta Sans", weights: [400, 500, 600] }
  compartment_indices_01_06_tasting_weight_wrap_status: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "均衡的日光 1440x900 分栏布局：利落 50px 和纸顶栏（`[ATELIER_NAME]`、`古筝音效`、`分享 #gift=`、`导出礼盒`）、左侧交互式 3D 和菓子礼盒舞台（约 56%，支持柔缓环视与俯视切换），以及右侧精致 390px 移动精品终端（约 44%）。在 390x844 移动端则直接渲染为全屏原生 App，标签页上方无缝嵌合交互式 3D 预览。"
radius: "日式细腻触感：26px 移动终端外框、14px 和纸卡片、999px 朱红/漆黑操作胶囊。"
---

# 京都匠心和菓子礼盒 App — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **本色和纸白** `#F5EFE4` — 温润日光工作室与移动应用画布底色
- **浅淡桧木色** `#E7DAC3` — 移动端卡片、漆盒木缘与细腻托盘边框
- **炭黑大漆** `#1E1A18` — 主衬线墨色文字、漆盒内壁与深色主按钮
- **宇治抹茶绿** `#4B6E47` — 季节限定徽章与抹茶菓子点缀
- **山茶朱红** `#B83B35` — 印章朱泥、水引绳结与礼盒主操作按钮
- **浅柚流金** `#D9A84E` — 金箔点缀与细腻镜面高光

## 字体排版
- **工坊字标、和菓子名称与和纸祝语笺** — Cormorant Garamond（OFL），字重 500/600/700。请自托管字体文件。
- **移动端标签页、风味说明、风吕敷选择与操作按钮** — Plus Jakarta Sans（OFL），字重 400/500/600。请自托管字体文件。
- **礼盒格位编号（01–06）、赏味克重与包袱状态** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：均衡的日光 1440x900 分栏布局：利落 50px 和纸顶栏（`[ATELIER_NAME]`、`古筝音效`、`分享 #gift=`、`导出礼盒`）、左侧交互式 3D 和菓子礼盒舞台（约 56%，支持柔缓环视与俯视切换），以及右侧精致 390px 移动精品终端（约 44%）。在 390x844 移动端则直接渲染为全屏原生 App，标签页上方无缝嵌合交互式 3D 预览。
- 圆角：日式细腻触感：26px 移动终端外框、14px 和纸卡片、999px 朱红/漆黑操作胶囊。

## 动效语言
- 更换各漆盒格位内的 3D 精雕和菓子时，呈现轻盈清脆的弹簧跃入动效。
- 点击包裹/解开时，呈现如仪式般行云流水的真丝风吕敷折叠与水引绳结系合动画。
- 柔和日光障子窗影摇曳，移动端和菓子卡片悬停时呈现轻柔微倾反馈。

## 视觉与图像风格
100% 程序化 Three.js 精雕和菓子、桧木木纹、提花真丝肌理，以及 2x 礼盒画册 PNG 导出。

## 品牌语气
静谧京都侘寂奢华——日光温润和纸、浅淡桧木杉香、深邃大漆对比与从容克制的编辑排版。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/artisan-kyoto-wagashi-gift-box-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
