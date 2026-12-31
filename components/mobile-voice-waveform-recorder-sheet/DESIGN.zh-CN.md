---
name: "移动端语音波形录制浮层"
name_en: "Mobile Voice Waveform Recorder Sheet"
rounded: "full"
colors:
  pure_obsidian_stage: "#07090E"
  smoked_dark_glass_sheet: "#0F141E"
  recessed_acoustic_well: "#090D16"
  tactile_rail_slate: "#151C2B"
  glacial_acoustic_cyan: "#38BDF8"
  spectral_indigo_tail: "#818CF8"
  signal_recording_crimson: "#F43F5E"
  pure_alabaster_ink: "#F8FAFC"
  instrument_silver_muted: "#94A3B8"
typography:
  recorder_header_context_slide_to_cancel_cue_status_pills_and_controls_code_drawer_headings: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  live_tabular_elapsed_timer_00_12_4_real_time_peak_db_meter_14_2_db_scrub_timestamp_readout_playback_speed_1_0x_and_tsx_code_viewer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全视口 100dvh 弹性居中画廊舞台，390px 移动端四周保留至少 16px 外边距，1440x900 桌面端呈现充裕展陈留白；独立暗色玻璃语音录制胶囊优雅扩展至 max-w-[440px] w-full、内边距 24px，兼顾桌面端存在感与移动端舒展贴合。"
radius: "外层暗色玻璃录制浮层 32px，内凹声学波形腔 20px，左滑取消滑槽、免手持锁定开关、圆形操作球与右下角「参数与代码」角标胶囊均为 9999px 全圆角。"
---

# 移动端语音波形录制浮层 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **纯粹黑曜石舞台** `#07090E` — 默认零外围干扰的全视口深黑画廊舞台底色（可在控制浮层切换至纯白玻璃 #FFFFFF）
- **烟熏暗玻璃浮层** `#0F141E` — 半透明暗色磨砂玻璃语音录制胶囊，配背景虚化、1px 细边框与锐利顶部镜面高光缘
- **内凹声学波形腔** `#090D16` — 深陷式 112px 波形可视腔体，配顶部内阴影与校准水平过零基准线
- **触觉轨道岩板灰** `#151C2B` — 左滑取消手势滑槽、免手持锁定胶囊座与次级圆形控制按钮底色
- **冰川声学青蓝** `#38BDF8` — 60fps 响应式波形频谱柱主光色、活跃播放头指针与发送主按钮（由 [ACCENT_HEX] 驱动）
- **光谱靛蓝高音尾** `#818CF8` — 高振幅人声波峰处的次级频率渐变谐波搭档色
- **信号绯红录控色** `#F43F5E` — 呼吸脉冲实时录制指示灯、左滑取消警示过渡色与垃圾桶丢弃迸发色
- **净白雪花石墨** `#F8FAFC` — 等宽录制计时器（00:12.4）、顶栏活跃标题与核心图标（暗底 WCAG AAA）
- **仪器银灰次色** `#94A3B8` — 实时峰值分贝读数（-14.2 dB）、左滑取消引导文案与 12px–13px 次级元数据（符合 WCAG AA）

## 字体排版
- **录制器顶栏上下文、左滑取消提示、状态徽标及「控制/代码」抽屉标题** — Plus Jakarta Sans（OFL），字重 500/600/700。请自托管字体文件。
- **实时等宽计时器（00:12.4）、峰值分贝表（-14.2 dB）、拖拽时间码、播放倍速（1.0x）与 TSX 代码查看器** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全视口 100dvh 弹性居中画廊舞台，390px 移动端四周保留至少 16px 外边距，1440x900 桌面端呈现充裕展陈留白；独立暗色玻璃语音录制胶囊优雅扩展至 max-w-[440px] w-full、内边距 24px，兼顾桌面端存在感与移动端舒展贴合。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的响应式 48 柱声学波形可视化器、发光播放头、动态掀盖垃圾桶图标、脉冲录制 LED 环与 lucide-react 图标。零外部图片或音频文件。

## 形状与圆角
- 圆角规范：外层暗色玻璃录制浮层 32px，内凹声学波形腔 20px，左滑取消滑槽、免手持锁定开关、圆形操作球与右下角「参数与代码」角标胶囊均为 9999px 全圆角。（规范档位：`full`）

## 动效语言
- 持续 60fps 48 柱响应式频率波形，由离线多音节合成人声包络驱动，具备平滑弹簧阻尼柱高与发光峰值顶光
- 交互式左滑取消手势物理：水平拖拽顺滑推动麦克风操作球，波形光色由冰川青插值过渡至信号绯红，达阈值时左侧垃圾桶放大掀盖并触发弹簧丢弃收拢
- 免手持锁定形变：点击或上滑锁定胶囊后，底栏通过弹簧编排平滑由左滑取消条变形为三控锁定与拖拽回放栏（丢弃、暂停/播放带倍速切换、发送）
- 暂停态波形腔支持指针与触控直接水平拖拽定位，配锐利发光竖向播放头指针、实时等宽时间码与青亮/柔暗频谱分割

## 品牌语气
建筑级暗色玻璃极简主义结合声学仪器精度：烟熏黑曜石半透明质感、发丝级镜面高光边缘、冰川青与光谱靛双色频谱柱、信号绯红取消提示与轻盈跟手的手势响应。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/mobile-voice-waveform-recorder-sheet · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
