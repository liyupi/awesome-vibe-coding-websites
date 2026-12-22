---
name: "3D 极光冰屋圣诞庇护所"
name_en: "3D Aurora Igloo Christmas Sanctuary"
colors:
  polar_sky_void: "#030812"
  frosted_dome_glass: "#0D1928"
  aurora_emerald: "#2CEAA3"
  solstice_violet: "#8B5CF6"
  hearth_ember_amber: "#FFAE52"
  lapland_snow: "#EAF6FF"
typography:
  sanctuary_wordmark_wish_constellation_titles_postcard_cover: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  camera_toggles_aurora_spectrum_buttons_wish_form: { family: "Inter", weights: [400, 500, 600] }
  kp_aurora_index_polar_latitude_wish_count_film_timer: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "全宽 1440x900 静谧北极视口：利落 50px 半透明顶栏（`[SANCTUARY_NAME]`、`室外环绕` / `步入穹顶` / `壁炉特写` / `仰望天顶` 镜头胶囊、3 枚极光光谱色点、`放飞心愿`、`导出影片`）、开阔无遮挡的 3D 极光与玻璃冰屋世界，以及精致悬浮的底部极地氛围栏（`极光强度`滑块、`雪量`、`壁炉暖光`、冰川竖琴音效开关）。390x844 移动端将冰屋与腾跃极光丝带清晰框于触控视角与许愿按钮之上。"
radius: "北欧极简玻璃几何：霜雾 HUD 工具栏 10px，深色玻璃抽屉 14px，极光光谱与镜头胶囊 999px。"
---

# 3D 极光冰屋圣诞庇护所 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **极夜苍穹** `#030812` — 深邃北极暮夜背景色
- **霜雾穹顶玻璃** `#0D1928` — 半透明庇护所 HUD 控件与许愿抽屉
- **极光翡翠绿** `#2CEAA3` — 主北极光光幕与当前视角辉光
- **冬至极冠紫** `#8B5CF6` — 高空极光丝带顶部辉彩与星辰点缀
- **壁炉余烬琥珀** `#FFAE52` — 暖光冰屋室内、铸铁柴火炉与许愿天灯
- **拉普兰霜雪** `#EAF6FF` — 清晰通透的衬线大标题与雪原高光

## 字体排版
- **庇护所字标、许愿星座标题与明信片封面** — Cormorant Garamond（OFL），字重 500/600/700。请自托管字体文件。
- **视角切换按钮、极光光谱按钮与许愿表单** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **Kp 极光指数、极地纬度、心愿计数与影片计时器** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：全宽 1440x900 静谧北极视口：利落 50px 半透明顶栏（`[SANCTUARY_NAME]`、`室外环绕` / `步入穹顶` / `壁炉特写` / `仰望天顶` 镜头胶囊、3 枚极光光谱色点、`放飞心愿`、`导出影片`）、开阔无遮挡的 3D 极光与玻璃冰屋世界，以及精致悬浮的底部极地氛围栏（`极光强度`滑块、`雪量`、`壁炉暖光`、冰川竖琴音效开关）。390x844 移动端将冰屋与腾跃极光丝带清晰框于触控视角与许愿按钮之上。
- 圆角：北欧极简玻璃几何：霜雾 HUD 工具栏 10px，深色玻璃抽屉 14px，极光光谱与镜头胶囊 999px。

## 动效语言
- 持续 60fps 流畅的多层光幕 GLSL 极光摇曳起伏与偶发流星划过夜空。
- 丝滑运镜从户外雪地林间径直穿入温暖的测地线玻璃穹顶内部。
- 放飞的许愿天灯如诗般轻盈升空，最终绽放化作闪烁的命名星辰。

## 视觉与图像风格
100% 程序化 Three.js 测地线玻璃冰屋、自定义 GLSL 体积极光光幕、温暖室内壁炉与云杉树、冉冉升空的天灯以及 2x 北极明信片画面。

## 品牌语气
超然澄澈的北欧静谧美学——翡翠与紫罗兰流光极光、柴火炉琥珀暖意、凛冽冰晶雪花与空灵玻璃竖琴和声。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-aurora-igloo-christmas-sanctuary · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
