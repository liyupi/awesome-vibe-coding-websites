---
name: "黑胶唱片店与试听应用"
name_en: "Vinyl Record Shop & Listening App"
colors:
  sleeve_cream: "#F5EFE4"
  linen_counter: "#E8DEC9"
  kissa_walnut: "#261A14"
  cartridge_vermilion: "#C83E2B"
  tonearm_brass: "#D9A441"
  emerald_pressing: "#1F4A42"
typography:
  shop_wordmark_album_cover_typography_gift_sleeve_note: { family: "Fraunces", weights: [600, 700] }
  tracklists_crate_tabs_liner_notes: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  33_3_rpm_pitch_catalog_cat_01_stereo_vu_meters: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "温暖的 1440x900 试听吧工作台：50px 米白顶栏（`[SHOP_NAME]`、`赠予此黑胶`、`导出封面/短片`），主工作台左右分屏，左侧为舒展的**直驱旋转唱机与唱臂舞台**（约占 55%），右侧为交互式**3D 木质唱片箱与内页手记**（约占 45%），底部衔接富有手感的唱机控制带（`落针`、`33/45 RPM`、`音高`、`底噪` 滑块、VU 表）。390x844 移动端将唱机清晰叠放于可滑动翻阅的唱片封套上方。"
radius: "模拟 Hi-Fi 工艺圆角：14px 胡桃木唱机底座圆角、6px 卡纸 LP 封套、999px 音高旋钮与转速开关。"
---

# 黑胶唱片店与试听应用 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **封套米白** `#F5EFE4` — 沐浴阳光的档案纸张试听吧背景
- **亚麻吧台** `#E8DEC9` — 唱机控制条、内页手记与木箱底座
- **喫茶胡桃** `#261A14` — 木质唱片箱、深色文字墨色与唱机机身
- **唱头朱红** `#C83E2B` — 落针播放主按钮、激活提示灯与 Obi 侧标点缀
- **唱臂黄铜** `#D9A441` — 机加工黄铜唱臂、配重锤与烫金工艺
- **翠绿压盘** `#1F4A42` — 压盘批次徽标与立体声状态指示光

## 字体排版
- **唱片店字标、专辑封面字样与赠礼封套寄语** — Fraunces（OFL），字重 600/700。请自托管字体文件。
- **曲目单、唱片箱标签与内页手记** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **33.3 RPM、音高百分比、目录编号 CAT-01 与立体声 VU 表** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：温暖的 1440x900 试听吧工作台：50px 米白顶栏（`[SHOP_NAME]`、`赠予此黑胶`、`导出封面/短片`），主工作台左右分屏，左侧为舒展的**直驱旋转唱机与唱臂舞台**（约占 55%），右侧为交互式**3D 木质唱片箱与内页手记**（约占 45%），底部衔接富有手感的唱机控制带（`落针`、`33/45 RPM`、`音高`、`底噪` 滑块、VU 表）。390x844 移动端将唱机清晰叠放于可滑动翻阅的唱片封套上方。
- 圆角：模拟 Hi-Fi 工艺圆角：14px 胡桃木唱机底座圆角、6px 卡纸 LP 封套、999px 音高旋钮与转速开关。

## 动效语言
- 顺滑的 3D 唱片箱封套翻动与富有手感的黑胶从纸封套横向滑出动画。
- 逼真的铰接黄铜唱臂轻盈摆动并落上 60fps 高光旋转音纹。
- 灵敏的模拟 VU 表指针随程序化 Web Audio 混音实时跳动。

## 视觉与图像风格
100% 程序化 Canvas2D 现代主义 8 张 LP 专辑封面艺术、旋转彩胶音纹与 2x 藏家封套 PNG 导出。

## 品牌语气
东京爵士喫茶的模拟温情：日光米白纸张、手工打磨胡桃木唱片箱、泛着光泽的彩胶纹路与真挚考究的音乐手作感。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/vinyl-record-shop-listening-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
