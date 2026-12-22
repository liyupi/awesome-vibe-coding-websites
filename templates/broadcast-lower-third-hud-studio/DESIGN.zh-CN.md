---
name: "直播字幕条 HUD 工作室"
name_en: "Broadcast Lower-Third HUD Studio"
colors:
  control_room_black: "#0B0D12"
  switcher_graphite: "#151922"
  on_air_tally_red: "#EF4444"
  preview_bus_emerald: "#10B981"
  broadcast_cyan: "#38BDF8"
  monitor_white: "#F8FAFC"
typography:
  bold_broadcast_display_lower_thirds_and_chapter_slates: { family: "Space Grotesk", weights: [500, 600, 700] }
  copy_editor_forms_switcher_labels_and_ticker_copy: { family: "Inter", weights: [400, 500, 600, 700] }
  on_air_timecode_hotkey_badges_1_6_safe_zone_specs_and_chroma_hex: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "纯正 1440x900 广电导播台布局：顶部 48px 主题包/背景/安全框/导出栏、主导型 16:9 播出主监视器、下方利落 128px 触感 6 键播出切换母线（`[1]`..`[6]` 配实时 ON AIR 提示灯 + `播放 16 秒编排演示`），以及右侧 316px 实时文案与品牌色检查器。390x844 移动端将 16:9 主监视器置顶于紧凑的「切换台 / 文案 / 导出」标签页上方。"
radius: "广电控台严谨尺度：触感切换按键与输入框 4px，主监视器边框 8px，ON-AIR 状态胶囊 999px。"
---

# 直播字幕条 HUD 工作室 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **导播室墨黑** `#0B0D12` — 广电导播台主背景
- **切换台石墨** `#151922` — 触发按键阵列、文案检查器与监视器边框
- **播出指示绯红** `#EF4444` — 激活 ON AIR 播出灯与录制 WebM 主行动按钮
- **预监母线祖母绿** `#10B981` — 抠像模式指示器与就绪状态 LED
- **广电信号青** `#38BDF8` — 安全框十字准星与激活包装主题徽章
- **监视器纯白** `#F8FAFC` — 锐利清晰的界面与播出叠加层文字

## 字体排版
- **醒目广电展示风下三分之一字幕条与章节转场板** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **文案编辑表单、切换台按键标签与滚动快讯文案** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。
- **ON-AIR 时间码、快捷键徽章（1–6）、安全框参数与抠像色值** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：纯正 1440x900 广电导播台布局：顶部 48px 主题包/背景/安全框/导出栏、主导型 16:9 播出主监视器、下方利落 128px 触感 6 键播出切换母线（`[1]`..`[6]` 配实时 ON AIR 提示灯 + `播放 16 秒编排演示`），以及右侧 316px 实时文案与品牌色检查器。390x844 移动端将 16:9 主监视器置顶于紧凑的「切换台 / 文案 / 导出」标签页上方。
- 圆角：广电控台严谨尺度：触感切换按键与输入框 4px，主监视器边框 8px，ON-AIR 状态胶囊 999px。

## 动效语言
- 为全部 6 路广电图文叠加层配备利落遮罩擦入、色条扫掠与平滑撤出状态机。
- 无缝水平跑马灯滚动快讯，全程零掉帧卡顿。
- 即刻响应的发光播出提示灯与可选的细腻 Web Audio 转场提示音。

## 视觉与图像风格
100% 实时 60fps Canvas2D 广电图文叠加层，干净合成于模拟演播室柔焦背景、抠像绿幕、抠像蓝幕或 Alpha 棋盘格之上。

## 品牌语气
权威严谨的广电导播室——精准的播出指示灯、丝滑的遮罩文字擦除、杜绝一切业余杂乱感。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/broadcast-lower-third-hud-studio · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
