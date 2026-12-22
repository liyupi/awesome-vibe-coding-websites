---
name: "AI 语音笔记会议纪要应用"
name_en: "AI Voice Notes Meeting Summary App"
colors:
  deep_plum_ink: "#111019"
  frosted_studio_surface: "#1B1928"
  elevated_plum_card: "#242136"
  signal_coral: "#FF5C5C"
  action_mint: "#34D399"
  soft_lavender_accent: "#A78BFA"
  crisp_chalk: "#F4F3FA"
  subtle_plum_hairline: "#2D2942"
typography:
  app_mark_note_titles_and_section_headers: { family: "Plus Jakarta Sans", weights: [600, 700] }
  summaries_transcript_dialogue_and_task_descriptions: { family: "Inter", weights: [400, 500, 600] }
  recording_timer_waveform_timestamps_04_18_duration_pills_and_tags: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "真正的全屏响应式 PWA（绝不嵌套在装饰性手机外壳模型中！）。桌面端 1440x900 采用清爽的三栏自适应布局：220px 窄左侧栏（品牌、新建录音 CTA、导航、标签、工作区统计）+ 330px 可搜索笔记信息流 + 宽敞的当前笔记详情与波形工作室面板。移动端 390x844 采用紧凑顶栏（<= 56px）、全宽当前视图，以及原生 64px 四标签底部栏（笔记、录音、行动项、搜索）配凸起珊瑚红录音按钮。"
radius: "温润触感的消费级应用几何：音频播放器与摘要卡片 16px、笔记列表项与逐字稿气泡 12px、录音按钮/标签胶囊与进度滑块 999px。"
---

# AI 语音笔记会议纪要应用 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **深梅墨黑** `#111019` — 主全屏深色录音室画布底色
- **磨砂录音室表层** `#1B1928` — 笔记卡片、逐字稿面板、摘要块与移动端底部导航栏
- **浮层梅紫卡片** `#242136` — 选中笔记行、交互式波形播放器与激活态胶囊
- **信号珊瑚红** `#FF5C5C` — 录音按钮、实时录音脉冲、播放中波形柱与重点书签
- **行动薄荷绿** `#34D399` — 已完成行动项勾选标记、AI 摘要校验徽章与 Markdown 导出轻提示
- **柔薰衣草紫** `#A78BFA` — 次要说话人徽章与当前时间戳高亮
- **澄澈粉笔白** `#F4F3FA` — 高对比度主要文字
- **微光梅紫细线** `#2D2942` — 锐利 1px 分栏分割线

## 字体排版
- **应用标识、笔记标题与区块标题** — Plus Jakarta Sans（OFL），字重 600/700。请自托管字体文件。
- **会议摘要、逐字稿对话与任务描述** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **录音计时器、波形时间戳（04:18）、时长胶囊与标签** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：真正的全屏响应式 PWA（绝不嵌套在装饰性手机外壳模型中！）。桌面端 1440x900 采用清爽的三栏自适应布局：220px 窄左侧栏（品牌、新建录音 CTA、导航、标签、工作区统计）+ 330px 可搜索笔记信息流 + 宽敞的当前笔记详情与波形工作室面板。移动端 390x844 采用紧凑顶栏（<= 56px）、全宽当前视图，以及原生 64px 四标签底部栏（笔记、录音、行动项、搜索）配凸起珊瑚红录音按钮。
- 圆角：温润触感的消费级应用几何：音频播放器与摘要卡片 16px、笔记列表项与逐字稿气泡 12px、录音按钮/标签胶囊与进度滑块 999px。

## 动效语言
- 录音与音频波形条播放期间呈现流畅的 60fps 模拟声学波形画布动效。
- 干脆的行动项勾选弹性反馈与移动端上滑录音面板（prefers-reduced-motion 下即时呈现）。

## 视觉与图像风格
丰富的代码绘制声学工作室视觉元素：支持点击章节书签的高 DPI 交互式波形进度条、动态实时录音频谱画布，以及为每位参会说话人定制的极简 SVG 编辑风肖像头像（零纯字母圆圈占位！）。

## 品牌语气
静谧深夜录音室的音频工艺感、清晰利落的字体排印，以及富有触感的珊瑚红/薄荷绿反馈。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/ai-voice-notes-meeting-summary-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
