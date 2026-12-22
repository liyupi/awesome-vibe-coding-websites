---
name: "播客与音频播放器 App"
name_en: "Podcast & Audio Player App"
colors:
  midnight_plum: "#120F1D"
  elevated_plum: "#1C172B"
  warm_lilac: "#A78BFA"
  coral_pink: "#F472B6"
  soft_ivory: "#F8F7FC"
  muted_lavender: "#9F96B8"
typography:
  display_headings_and_episode_titles: { family: "Space Grotesk", weights: [500, 600, 700] }
  body_copy_and_controls: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  timestamps_chapter_markers_and_speed_pills: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "移动端（<768px）为底部 64px 标签栏及其上方 64px 常驻迷你播放器预留清晰安全留白。桌面端（>=1024px）呈现 232px 左侧导航栏、自适应中央收听工作区，以及 340px 右侧「接下来播放」与「正在播放」常驻栏。"
radius: "封面艺术卡片与「正在播放」全屏抽屉 16px，单集列表行与队列条目 12px，倍速胶囊与分类筛选芯片 999px。"
---

# 播客与音频播放器 App — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **午夜深梅** `#120F1D` — 夜间收听主应用背景底色
- **浮层梅紫** `#1C172B` — 节目卡片、迷你播放器与桌面端侧边面板
- **暖丁香紫** `#A78BFA` — 激活标签页、进度条填充、倍速胶囊与章节聚焦态
- **珊瑚粉红** `#F472B6` — 播放/暂停悬浮主按钮、动态均衡器律动条与书签强调色
- **柔象牙白** `#F8F7FC` — 主标题与时间码数字
- **雾薰衣草** `#9F96B8` — 节目简介、时长与次级元信息

## 字体排版
- **展示标题与单集名称** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **正文文案与操作控件** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **时间码、章节标记与倍速胶囊** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：移动端（<768px）为底部 64px 标签栏及其上方 64px 常驻迷你播放器预留清晰安全留白。桌面端（>=1024px）呈现 232px 左侧导航栏、自适应中央收听工作区，以及 340px 右侧「接下来播放」与「正在播放」常驻栏。
- 圆角：封面艺术卡片与「正在播放」全屏抽屉 16px，单集列表行与队列条目 12px，倍速胶囊与分类筛选芯片 999px。

## 动效语言
- 「正在播放」全屏抽屉采用顺滑上滑展开动画，播放期间同步律动 SVG 音频波形条。
- 「接下来播放」队列支持触感顺手的排序按钮与 HTML5 拖拽高亮反馈。
- 全面遵循 prefers-reduced-motion，所有内容即刻可见。

## 视觉与图像风格
6 张风格统一的 1:1 方形风格化 3D 静物播客封面艺术图，以午夜深梅、暖丁香紫与珊瑚粉录音室轮廓光打光，画面零文字与零标志。

## 品牌语气
温润、夜色感、触感细腻、录音室匠造的编排音频美学。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/podcast-audio-player-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
