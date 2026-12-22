---
name: "3D 霓虹赛博朋克东京雨夜飞驰"
name_en: "3D Neon Cyberpunk Tokyo Rain Drive"
colors:
  rain_night_void: "#05060E"
  cockpit_slate: "#0E1122"
  wet_neon_cyan: "#00E5FF"
  tailbar_magenta: "#FF2A85"
  sodium_overpass: "#FFB020"
  raindrop_glint: "#E9F5FF"
typography:
  expressway_title_neon_poster_radio_channel_banners: { family: "Space Grotesk", weights: [500, 600, 700] }
  camera_switches_palette_selectors_gantry_drawer: { family: "Inter", weights: [400, 500, 600] }
  live_km_h_speedometer_rpm_bar_fm_mhz_timecode: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "满版 1440x900 驾驶影院舞台：50px 深色霓虹细线顶栏（`[LOOP_NAME]`、含 `驾驶舱视角` 在内的 4 组机位、3 套雨夜色盘、`编辑龙门架`、`导出 20 秒影片`）、满版湿滑沥青高架 3D 画布，以及利落底部驾驶与 FM 控制栏（`←/→ 转向`、`涡轮增压`、实时 `km/h`、`雨势` 滑块、3 频道合成波 FM 切换）。390x844 移动端在道路下方增加利落的触控转向与涡轮按钮。"
radius: "赛博车载 HUD 规范：切角边框 4px、玻璃抽屉 10px、涡轮与 FM 胶囊 999px。"
---

# 3D 霓虹赛博朋克东京雨夜飞驰 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **雨夜虚空** `#05060E` — 赛博朋克夜空背景
- **舱内岩灰** `#0E1122` — 半透明电台与驾驶 HUD 面板
- **湿滑霓青** `#00E5FF` — 车道发光线、涡轮遥测与 HUD 高亮
- **尾灯洋红** `#FF2A85` — 跑车贯穿 LED 尾灯、霓虹招牌与涡轮/录制主按钮
- **高架钠灯** `#FFB020` — 暖色路灯与琥珀银翼雨夜主题色
- **雨丝莹白** `#E9F5FF` — 高对比度时速表与雨丝高光

## 字体排版
- **高速环线标题、霓虹海报与电台频道横幅** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **机位切换、色盘选择与龙门架定制抽屉** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **实时 km/h 时速表、RPM 转速条、FM 兆赫频段与时间码** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：满版 1440x900 驾驶影院舞台：50px 深色霓虹细线顶栏（`[LOOP_NAME]`、含 `驾驶舱视角` 在内的 4 组机位、3 套雨夜色盘、`编辑龙门架`、`导出 20 秒影片`）、满版湿滑沥青高架 3D 画布，以及利落底部驾驶与 FM 控制栏（`←/→ 转向`、`涡轮增压`、实时 `km/h`、`雨势` 滑块、3 频道合成波 FM 切换）。390x844 移动端在道路下方增加利落的触控转向与涡轮按钮。
- 圆角：赛博车载 HUD 规范：切角边框 4px、玻璃抽屉 10px、涡轮与 FM 胶囊 999px。

## 动效语言
- 持续 60fps 无尽湿滑沥青路面向后飞掠，伴随波光闪烁的霓虹镜面倒影。
- 灵敏的变道车身侧倾、涡轮 FOV 推拉缩放冲击与过往车流光轨模糊。
- 驾驶舱第一视角中随节奏摆动、刮除画面雨水的挡风玻璃雨刷器。

## 视觉与图像风格
100% 程序化 Three.js 霓虹东京高架高速、精雕楔形跑车、湿滑路面反光条带、动态雨幕以及复古海报 PNG 导出。

## 品牌语气
令人沉醉的午夜霓虹疾驰：镜面湿润沥青、电光青与洋红虚化光斑、温暖座舱仪表微光与律动十足的合成波节奏。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-neon-cyberpunk-tokyo-rain-drive · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
