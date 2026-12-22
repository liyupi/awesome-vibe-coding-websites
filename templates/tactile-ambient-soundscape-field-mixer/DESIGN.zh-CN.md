---
name: "触感环境声景现场混音器"
name_en: "Tactile Ambient Soundscape Field Mixer"
colors:
  anodized_brushed_silver: "#E4E5E2"
  matte_console_slate: "#1C2024"
  warm_amber_vu_glow: "#F59E0B"
  forest_olive: "#2F5E4E"
  vu_parchment_face: "#FDF6E3"
  machined_groove: "#C4C7C2"
typography:
  hardware_nameplate_scene_titles: { family: "Space Grotesk", weights: [500, 600, 700] }
  channel_labels_preset_descriptions: { family: "IBM Plex Sans", weights: [400, 500, 600] }
  db_gain_markings_cutoff_hz_sleep_timer_countdown: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "1440x900 桌面端采用居中的触感现场录音机整机甲板布局，完整落于首屏内（顶部铭刻面板 -> 双模拟 VU 表 + 主控暖度/定时器舱 -> 6 路垂直推子组 -> 场景预设与已存混音条）；390x844 移动端自适应为利落的 2 列/堆叠控制排版。"
radius: "16px 机加工铝合金机身（四角带六角螺丝细节）、8px 内凹 VU 视窗圆角与 4px 触感推子帽圆角。"
---

# 触感环境声景现场混音器 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **阳极拉丝银** `#E4E5E2` — 精密机加工现场录音机铝合金外机身主色
- **哑光控台深灰** `#1C2024` — 内凹混音通道条、推子键帽与铭刻控制标签
- **暖琥珀 VU 背光** `#F59E0B` — 模拟 VU 表背光玻璃、运行电源指示灯与主播放状态指示
- **森林橄榄绿** `#2F5E4E` — 激活态场景预设键帽与自然声道强调标记
- **VU 羊皮纸表盘** `#FDF6E3` — 温暖点亮的复古模拟 VU 电平表刻度底面
- **机加工接缝灰** `#C4C7C2` — 利落的 1px 铣削铝材分缝线与 dB 分贝刻度线

## 字体排版
- **硬件铭牌与场景标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **声道标签与预设说明** — IBM Plex Sans（OFL），字重 400/500/600。请自托管字体文件。
- **dB 增益刻度、截止频率 Hz 与睡眠定时倒计时** — IBM Plex Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：1440x900 桌面端采用居中的触感现场录音机整机甲板布局，完整落于首屏内（顶部铭刻面板 -> 双模拟 VU 表 + 主控暖度/定时器舱 -> 6 路垂直推子组 -> 场景预设与已存混音条）；390x844 移动端自适应为利落的 2 列/堆叠控制排版。
- 圆角：16px 机加工铝合金机身（四角带六角螺丝细节）、8px 内凹 VU 视窗圆角与 4px 触感推子帽圆角。

## 动效语言
- 60fps 弹簧阻尼双模拟 VU 指针，实时响应 Web Audio AnalyserNode 的真实 RMS 电平（暂停或开启 prefers-reduced-motion 时轻柔归位停靠）
- 静音（Mute）、独奏（Solo）与场景预设键帽上的利落背光 LED 状态切换

## 视觉与图像风格
定制机加工 SVG 立体声双模拟 VU 电平表（-20 至 +3 dB 暖琥珀刻度，含红色峰值区）、旋钮式铝合金暖度/音量旋钮，以及带精确 dB 刻度的拟真垂直声道推子轨道。

## 品牌语气
精密便携广播级录音机——拉丝银铝合金机身、温暖背光琥珀色 VU 表盘与令人安心的模拟硬件触感。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/tactile-ambient-soundscape-field-mixer · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
