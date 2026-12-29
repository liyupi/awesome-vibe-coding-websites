---
name: "私人 KTV 声学包厢预订小程序"
name_en: "Karaoke Private Room Book Mini-App"
rounded: "full"
colors:
  midnight_soundstage: "#070810"
  smoked_glass_panel: "#121424"
  acoustic_baffle_slate: "#1C2038"
  luminous_lyric_white: "#F5F7FF"
  studio_mist: "#98A2C4"
  neon_magenta_pulse: "#FF2E97"
  electric_cyan_halo: "#1CE5FF"
  warm_vinyl_amber: "#FFB020"
typography:
  lounge_brand_mark_suite_titles_active_song_headers_and_primary_action_labels: { family: "Space Grotesk", weights: [500, 600, 700] }
  room_descriptions_track_artist_lines_snack_ingredients_and_helper_captions: { family: "Inter", weights: [400, 500, 600] }
  semitone_key_shift_2_st_reverb_timer_countdowns_room_pins_and_split_bill_math: { family: "JetBrains Mono", weights: [500, 600, 700] }
spacing: "390px 视口内遵循触感 4px 栅格：16px 左右页面边距、12px 玻璃卡片纵向间距、14px 卡片内边距，且每个包厢卡、灯光色卡、升降调/混响步进按钮、拼盘增减键与底部导航均不小于 44px 触控高度。桌面端（>640px）保留 40px 舒展边距，居中并列呈现 410px 同步酒廊总览侧栏与 390px 暗黑玻璃移动视口壳层，间距 52px。"
radius: "主烟熏玻璃包厢卡与点歌台 20px，歌单队列行与小食拼盘行 14px，灯光主题色卡、曲风胶囊与分账徽章全胶囊圆角 9999px，点歌库抽屉顶部圆角 24px，桌面建筑感视口壳层外圆角 36px。"
---

# 私人 KTV 声学包厢预订小程序 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **午夜声场黑** `#070810` — 移动端壳层与桌面展示舞台的深邃曜黑声场主底色
- **烟熏暗玻璃** `#121424` — 带 1px 内沿微光的半透明磨砂暗玻璃卡片、点歌面板与结账抽屉
- **声学吸音灰** `#1C2038` — 内凹滑块轨道、待唱歌曲行、拼盘步进槽与未激活筛选胶囊
- **荧白歌词亮** `#F5F7FF` — 主标题、曲目名、分账金额与高对比度暗色正文色
- **录音室雾灰** `#98A2C4` — 曲目时长、包厢人数说明、声学配置参数与弱化底栏标签
- **霓虹品红脉冲** `#FF2E97` — 主操作发光按钮、默认霓虹脉冲灯光主题与实时峰值电平条
- **电光赛博青** `#1CE5FF` — 赛博青灯光主题、Web Audio 和弦试听频谱流光与升降调高亮徽章
- **暖胶琥珀金** `#FFB020` — 黑胶暖光预设、人气拼盘标签与温暖混响饱和度强调色

## 字体排版
- **酒廊品牌标识、包厢标题、当前曲目头与主操作按钮** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **包厢详情、歌手署名、餐品配料与辅助提示文案** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **半音升降调（+2 st）、混响百分比、计时器、门禁密码与分账金额** — JetBrains Mono（OFL），字重 500/600/700。请自托管字体文件。

## 间距与布局
- 间距系统：390px 视口内遵循触感 4px 栅格：16px 左右页面边距、12px 玻璃卡片纵向间距、14px 卡片内边距，且每个包厢卡、灯光色卡、升降调/混响步进按钮、拼盘增减键与底部导航均不小于 44px 触控高度。桌面端（>640px）保留 40px 舒展边距，居中并列呈现 410px 同步酒廊总览侧栏与 390px 暗黑玻璃移动视口壳层，间距 52px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的霓虹暗黑矢量 SVG 图形与 Lucide 图标，零外部图片。包含为 [BRAND] 打造的几何声波立方徽标、交互式建筑感 SVG 私人声学包厢可视化（含弧形沙发卡座、双电容麦、木质扩散吸音格栅与实时变色 LED 灯带）、点歌台动态 12 柱 SVG 均衡器、6 款霓虹极简矢量拼盘与无酒精饮品图标，以及发光确定性 SVG 包厢门禁矩阵码。

## 形状与圆角
- 圆角规范：主烟熏玻璃包厢卡与点歌台 20px，歌单队列行与小食拼盘行 14px，灯光主题色卡、曲风胶囊与分账徽章全胶囊圆角 9999px，点歌库抽屉顶部圆角 24px，桌面建筑感视口壳层外圆角 36px。（规范档位：`full`）

## 动效语言
- 切换声学灯光主题时，SVG 包厢 LED 灯带辉光、环境暗玻璃柔光与激活描边高光在 280ms ease-out 内平滑过渡。
- 点击 Web Audio 合成和弦试听时，控制台 12 柱频谱均衡条随当前升降调与混响衰减节奏律动。
- 置顶歌曲或调整拼盘数量时触发利落的 160ms 发光脉冲与等宽金额平滑更新。
- 底部导航高亮指示条以 220ms cubic-bezier(0.22, 1, 0.36, 1) 顺滑滑移并伴随细腻霓虹光晕反馈。
- 全部环境辉光、均衡器律动与脉冲特效严格遵循 prefers-reduced-motion: reduce。

## 品牌语气
利落霓虹暗黑夜生活待客之道、触感烟熏玻璃、高保真声学精度，热烈有氛围且在暗光包厢中依然清晰易读。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/karaoke-private-room-book-mini-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
