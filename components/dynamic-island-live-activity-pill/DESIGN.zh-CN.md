---
name: "灵动岛实时活动变形胶囊"
name_en: "Dynamic Island Live Activity Pill"
rounded: "full"
colors:
  studio_alabaster_light: "#F6F7F9"
  obsidian_matte_pill: "#0A0B0E"
  frosted_daylight_glass: "#FFFFFF"
  ink_primary: "#0F172A"
  capsule_white: "#F8FAFC"
  capsule_muted: "#94A3B8"
  pulse_emerald: "#34D399"
  signal_sky: "#38BDF8"
  route_amber: "#F59E0B"
  hangup_coral: "#F43F5E"
typography:
  primary_ui_labels_track_titles_merchant_caller_names: { family: "Inter", weights: [400, 500, 600, 700] }
  tabular_timestamps_upload_percentages_transfer_rates_eta_countdowns_and_tsx_code_view: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全视口弹性居中布局（min-h-dvh w-screen bg-[#F6F7F9] flex items-center justify-center p-4）。变形胶囊与下方紧凑的磨砂玻璃模式切换坞以 20px 垂直间距成组居中陈列。胶囊内边距随各形态自然舒展：待机态 10px 18px、音乐态 18px 20px、上传态 16px 20px、配送态 16px 20px、通话态 16px 18px。角落浮标严格固定在 fixed bottom-4 right-4（距边缘 16px）。"
radius: "随形态连续插值的有机胶囊几何：紧凑待机 22px、音乐播放器 36px、实时上传 30px、配送倒计时 34px、语音通话 32px；磨砂玻璃模式切换坞、圆形媒体/通话按钮以及角落 Controls/Code 胶囊采用 9999px 全圆角。"
---

# 灵动岛实时活动变形胶囊 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **摄影棚浅灰白** `#F6F7F9` — 纯净均匀的零冗余边框摄影棚画布底色
- **曜石哑光胶囊** `#0A0B0E` — 主变形胶囊主体色，配 1px rgba(255,255,255,0.09) 顶部内高光描边
- **磨砂日光玻璃** `#FFFFFF` — 78% 透明度磨砂玻璃模式切换坞与角落控件底色，配背景虚化与 1px rgba(15,23,42,0.08) 细边框
- **墨黑主文字** `#0F172A` — 浅色磨砂玻璃表面上的高对比度图标与标签文字
- **胶囊纯白** `#F8FAFC` — 深色胶囊内部的主标题文字、播放图标与激活态标签
- **胶囊柔和灰** `#94A3B8` — 深色胶囊内部的歌手副标题、传输速率与计时次要信息
- **脉冲祖母绿** `#34D399` — 立体声 EQ 频谱高光、待机呼吸点、上传完成光环与实时通话声波主色
- **信号天蓝** `#38BDF8` — 上传中圆形进度环描边与次级音频频谱渐变色
- **路线琥珀橙** `#F59E0B` — 配送预计送达时间徽章与路线进度条柔光色
- **挂断珊瑚红** `#F43F5E` — 语音通话挂断圆钮与麦克风静音状态提示色

## 字体排版
- **界面主标签、曲目标题、商户与联系人名称** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。
- **等宽时间戳、上传百分比、传输速率、送达倒计时与 TSX 代码预览** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全视口弹性居中布局（min-h-dvh w-screen bg-[#F6F7F9] flex items-center justify-center p-4）。变形胶囊与下方紧凑的磨砂玻璃模式切换坞以 20px 垂直间距成组居中陈列。胶囊内边距随各形态自然舒展：待机态 10px 18px、音乐态 18px 20px、上传态 16px 20px、配送态 16px 20px、通话态 16px 18px。角落浮标严格固定在 fixed bottom-4 right-4（距边缘 16px）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 矢量 SVG 与 CSS 精工绘制——零外部照片、零手机边框、零刘海硬件轮廓。包含 3 套程序化几何黑胶/棱镜专辑封面、SVG 圆形上传进度环、带滑移骑手图标的配送进度轨、几何联系人字母徽章以及锐利 Lucide 微图标。

## 形状与圆角
- 圆角规范：随形态连续插值的有机胶囊几何：紧凑待机 22px、音乐播放器 36px、实时上传 30px、配送倒计时 34px、语音通话 32px；磨砂玻璃模式切换坞、圆形媒体/通话按钮以及角落 Controls/Code 胶囊采用 9999px 全圆角。（规范档位：`full`）

## 动效语言
- 胶囊外壳通过弹簧物理（默认 stiffness: 380、damping: 30、mass: 0.9）同步插值 width、height 与 borderRadius，呈现流畅有机的舒展与收束，绝无生硬跳变。
- 内部视图采用 AnimatePresence mode='popLayout' 配合 170ms 轻柔模糊缩放淡换（opacity 0 -> 1、scale 0.96 -> 1、filter blur 6px -> 0px），使文字与图标在胶囊缩放过程中丝滑过渡。
- 音乐播放器激活态以错峰纵向缩放驱动 6 根立体声 EQ 柱律动，同时缓慢旋转程序化黑胶几何封面；点击暂停后 EQ 柱即刻平滑收束为静止圆点。
- 上传态实时驱动 SVG strokeDashoffset 圆环自 64% 平滑推进至 100% 并伴随等宽数字跳动，抵达 100% 时触发祖母绿对勾弹性弹跳与轻柔 Web Audio 提示和弦。
- 配送态沿发光路线进度条平滑移动定制 SVG 骑手定位标，同步实时更新 ETA 倒计时并支持交互推进配送节点。
- 语音通话态由多层正弦谐波驱动 14 根对称 SVG 声波条实时起伏，点击麦克风静音后平滑收敛为安静的水平细线。
- 五态磨砂玻璃坞站采用共享 motion layoutId 深色药丸高亮块，在 Idle、Music、Upload、Delivery、Call 间弹性滑移并伴随 0.97 按压微阻尼。
- 完整遵守 prefers-reduced-motion：切换为干净的 120ms 透明度过渡并暂停装饰性频谱/声波持续跳动，同时保留所有交互形态完整可用。

## 品牌语气
极简磨砂日光触感摄影棚：纯净 #F6F7F9 浅色画布、带极细高光描边的哑光曜石黑 #0A0B0E 胶囊、轻盈弹性物理反馈、零视觉噪点。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/dynamic-island-live-activity-pill · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
