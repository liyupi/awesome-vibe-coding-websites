---
name: "非线性浏览器视频编辑器 NLE 实验室"
name_en: "Nonlinear Browser Video Editor NLE Lab"
colors:
  calibrated_darkroom: "#0C0D11"
  suite_panel: "#14171F"
  video_clip_cyan: "#0EA5E9"
  title_track_violet: "#A855F7"
  audio_stem_emerald: "#10B981"
  playhead_vermilion: "#FF3B1F"
typography:
  studio_brand_mark_and_kinetic_canvas_titles: { family: "Space Grotesk", weights: [500, 600, 700] }
  media_bin_grading_sliders_and_track_labels: { family: "Inter", weights: [400, 500, 600, 700] }
  smpte_timecode_00_00_06_24_clip_durations_db_meters_and_ire_scope_ticks: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "纯正的 1440x900 桌面后制布局：顶部 46px 序列/画幅/撤销/渲染命令栏，上半区三栏工作空间（`260px` 媒体箱与转场 | 居中主控节目监视器含播放传输与立体声 VU 电平表 | `320px` 多标签检查器：`色彩与示波器` / `片段与变换` / `字幕`），以及底部停靠的 `240px` 4 轨交互式 NLE 时间线（`T1 / V2 / V1 / A1`）配选择/剃刀/磁吸/缩放工具栏。390x844 移动端将节目监视器清晰堆叠于时间线/色彩/媒体标签页上方。"
radius: "后制精密倒角：时间线片段与轨道开关 3px，监视器与示波器边框 6px。"
---

# 非线性浏览器视频编辑器 NLE 实验室 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **校色暗房** `#0C0D11` — 中性深暗 NLE 调色环境底色
- **工作站面板** `#14171F` — 媒体箱、检查器、示波器与时间线轨道背景
- **视频片段青** `#0EA5E9` — V1/V2 时间线视频片段块与激活工具状态
- **字幕轨道紫** `#A855F7` — T1 动态文字字幕片段块
- **音频分轨翡翠** `#10B981` — A1 波形片段块与标准 VU 电平表
- **播放头朱红** `#FF3B1F` — 时间线播放头指针与导出母带 WebM 主操作按钮

## 字体排版
- **工作室品牌标识与画布动态字幕** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **媒体箱、调色滑块与轨道标签** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。
- **SMPTE 时间码（00:00:06:24）、片段时长、dB 电平表与 IRE 示波器刻度** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：纯正的 1440x900 桌面后制布局：顶部 46px 序列/画幅/撤销/渲染命令栏，上半区三栏工作空间（`260px` 媒体箱与转场 | 居中主控节目监视器含播放传输与立体声 VU 电平表 | `320px` 多标签检查器：`色彩与示波器` / `片段与变换` / `字幕`），以及底部停靠的 `240px` 4 轨交互式 NLE 时间线（`T1 / V2 / V1 / A1`）配选择/剃刀/磁吸/缩放工具栏。390x844 移动端将节目监视器清晰堆叠于时间线/色彩/媒体标签页上方。
- 圆角：后制精密倒角：时间线片段与轨道开关 3px，监视器与示波器边框 6px。

## 动效语言
- 60fps 多轨实时合成，同步渲染转场、动态字幕与实时调色。
- 实时 RGB 分量示波器与亮度波形图逐帧连续刷新。
- 干脆利落的磁吸时间线拖动、片段修剪与剃刀分割视觉反馈。

## 视觉与图像风格
100% 实时 60fps Canvas2D 多轨程序化电影片段、调色合成画面、动态字幕及广播级实时 RGB 分量/亮度波形示波器。

## 品牌语气
权威的后制剪辑室质感——中性校色暗房、利落精准的时间线人体工学与实时广播级示波器。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/nonlinear-browser-video-editor-nle-lab · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
