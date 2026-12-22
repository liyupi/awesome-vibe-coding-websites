---
name: "3D 胡桃夹子芭蕾剧院包厢"
name_en: "3D Nutcracker Ballet Theater Box"
colors:
  theater_blackout: "#120508"
  royal_velvet_crimson: "#8E1325"
  baroque_gold_leaf: "#E5BA5C"
  warm_limelight: "#FFF5E0"
  snowflake_frost: "#9FD8FF"
  sugar_plum_rose: "#F4B8D4"
typography:
  opera_theater_title_act_headers_collector_playbill_calligraphy: { family: "Playfair Display", weights: [600, 700] }
  stage_board_controls_act_selector_dedication_form: { family: "Inter", weights: [400, 500, 600] }
  bpm_tempo_cue_numbers_spotlight_angles_film_timer: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "全屏满幅 1440x900 剧场舞台构图：顶部 50px 绯红镶金顶栏（`[THEATER_NAME]`、第一/二/三幕切换胶囊、4 组机位预设、`典藏节目单`、`导出影片`），居中宽广的 3D 镜框舞台包厢视口，底部精致黄铜饰边灯光与乐池控台条（`拉幕/合幕`、`追光色片`色点、`节拍`、`谢幕致敬`、音效开关）。390x844 移动端将金色镜框舞台完整居中呈现于触控幕次与节目单按钮之上。"
radius: "鎏金剧场木作比例：6px 描金按钮、12px 丝绒玻璃抽屉、999px 追光色片圆点。"
---

# 3D 胡桃夹子芭蕾剧院包厢 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **剧场暗场黑** `#120508` — 深邃歌剧院观众厅背景
- **皇家天鹅绒绯红** `#8E1325` — 舞台大幕、当前幕次徽章与谢幕致敬 CTA
- **巴洛克金箔** `#E5BA5C` — 镜框拱门、皇冠徽章、黄铜脚灯与节目单边框
- **暖钨丝舞台光** `#FFF5E0` — 舞台追光照明与清晰展示标题
- **雪花冰霜蓝** `#9FD8FF` — 第二幕冬日追光色片与水晶雪花棱镜
- **糖梅玫瑰粉** `#F4B8D4` — 第三幕宫殿灯光与仙子点缀色

## 字体排版
- **剧院大标题、幕次主标与典藏节目单书法体** — Playfair Display（OFL），字重 600/700。请自托管字体文件。
- **灯光控台按钮、幕次切换与题词表单** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **BPM 节拍、场记编号、追光角度与录像计时器** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：全屏满幅 1440x900 剧场舞台构图：顶部 50px 绯红镶金顶栏（`[THEATER_NAME]`、第一/二/三幕切换胶囊、4 组机位预设、`典藏节目单`、`导出影片`），居中宽广的 3D 镜框舞台包厢视口，底部精致黄铜饰边灯光与乐池控台条（`拉幕/合幕`、`追光色片`色点、`节拍`、`谢幕致敬`、音效开关）。390x844 移动端将金色镜框舞台完整居中呈现于触控幕次与节目单按钮之上。
- 圆角：鎏金剧场木作比例：6px 描金按钮、12px 丝绒玻璃抽屉、999px 追光色片圆点。

## 动效语言
- 三幕编舞芭蕾切换时，带垂坠重量的绯红天鹅绒大幕优雅扫开与合拢。
- 流畅 60fps 关节可动舞者旋转、步调一致的玩具士兵列队行进与舞台转盘旋转。
- 轻盈飘浮的舞台微光浮尘与晶莹雪花粒子，随可调色追光束折射闪耀。

## 视觉与图像风格
100% 程序化 Three.js 鎏金镜框建筑、关节可动 3D 芭蕾微缩雕塑、褶皱天鹅绒大幕、体积舞台追光束与浮雕烫金节目单 Canvas 美术。

## 品牌语气
华丽典雅的剧场怀旧格调：深绯红天鹅绒、温润打磨金箔、微光浮尘与清澈晶莹的钢片琴旋律。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-nutcracker-ballet-theater-box · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
