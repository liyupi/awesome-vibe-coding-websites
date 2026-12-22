---
name: "音乐节伴侣移动应用"
name_en: "Music Festival Companion Mobile App"
colors:
  midnight_stage: "#0B091A"
  amplifier_plum: "#16132B"
  border_violet: "#2A254B"
  acid_lime: "#C8FF2E"
  hot_coral: "#FF4D6D"
  stage_cyan: "#38BDF8"
  pure_chalk: "#F8FAFC"
  lavender_fog: "#A5A3C2"
typography:
  festival_wordmark_stage_headers_headliner_names: { family: "Syne", weights: [600, 700, 800] }
  body_ui_artist_bios_filters: { family: "Inter", weights: [400, 500, 600, 700] }
  set_timestamps_walking_etas_live_countdown: { family: "JetBrains Mono", weights: [500, 600] }
spacing: "真正的三断点响应式布局：<768px 为全视口移动端外壳，配吸顶日期/舞台筛选条与 64px 固定底部标签栏（点击热区 >=44px）；>=768px 为常驻 240px 左侧导航栏 + 宽敞的双栏日程与详情工作区。"
radius: "12px 触感艺人卡片、16px 底部抽屉/面板，以及 999px 筛选胶囊。"
---

# 音乐节伴侣移动应用 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **午夜舞台** `#0B091A` — 主全屏应用画布背景
- **功放暗紫** `#16132B` — 抬升艺人卡片、日程区块与底部抽屉表面
- **边框紫罗兰** `#2A254B` — 1px 分隔线、未激活筛选胶囊与时间表网格线
- **酸性青柠** `#C8FF2E` — 主操作强调色、激活标签高亮、已收藏「我的阵容」心形图标与实时脉冲指示
- **炽热珊瑚** `#FF4D6D` — 次级音乐节强调色、时段冲突警告徽章与压轴艺人高亮
- **舞台青蓝** `#38BDF8` — 免费饮水补给站、次级舞台标签色与地图步行路线
- **纯净粉笔白** `#F8FAFC` — 高对比度主艺人标题与演出时间
- **薰衣草雾灰** `#A5A3C2` — 曲风副标签、演出时长与次级元数据

## 字体排版
- **音乐节字标、舞台标题与压轴艺人名** — Syne（OFL），字重 600/700/800。请自托管字体文件。
- **正文 UI、艺人简介与筛选器** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。
- **演出时间戳、步行预计用时与实时倒计时** — JetBrains Mono（OFL），字重 500/600。请自托管字体文件。

## 间距与圆角
- 间距：真正的三断点响应式布局：<768px 为全视口移动端外壳，配吸顶日期/舞台筛选条与 64px 固定底部标签栏（点击热区 >=44px）；>=768px 为常驻 240px 左侧导航栏 + 宽敞的双栏日程与详情工作区。
- 圆角：12px 触感艺人卡片、16px 底部抽屉/面板，以及 999px 筛选胶囊。

## 动效语言
- 点击心形 / 加入阵容按钮及切换激活标签时呈现清脆的 180ms 弹性按压反馈
- 「正在演出」时段呈现细腻的酸性青柠色脉冲直播圆点（在 prefers-reduced-motion 下为静止圆点）
- 点击任意艺人卡片时，移动端平滑上滑展开底部抽屉（桌面端平滑展开右侧详情面板）

## 视觉与图像风格
为每位艺人生成专属几何 SVG 舞台海报艺术徽章（独一无二的色彩编码黑胶/声波纹章），搭配可交互多层 SVG 音乐节场地地图——零外部图库 URL。

## 品牌语气
充满电音张力、暗夜质感、高对比度且极致易读——专为户外单手拇指操作而生。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/music-festival-companion-mobile-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
