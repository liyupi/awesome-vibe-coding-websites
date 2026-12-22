---
name: "3D 圣诞火车站大厅"
name_en: "3D Christmas Train Station Grand Hall"
colors:
  terminal_shadow: "#14110E"
  travertine_warmth: "#DEC9A4"
  celestial_vault_teal: "#194D54"
  concourse_brass: "#E8BD5B"
  garland_crimson: "#A61E2B"
  sunbeam_cream: "#FFF3D6"
typography:
  terminal_crest_architectural_headings_boarding_pass_title: { family: "Cormorant Garamond", weights: [600, 700] }
  camera_switches_light_moods_board_customizer: { family: "Inter", weights: [400, 500, 600] }
  split_flap_tile_lettering_track_25_readouts_live_clock: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全幅 1440x900 宏伟车站大厅：50px 顶栏（`[STATION_NAME]`、含“翻牌微距”在内的 4 组机位视图、3 种光影氛围、“编辑信息板”、“导出 20 秒短片”）、无遮挡日光 3D 大厅视口，以及利落底部大厅控制栏（“翻转祝福信息板！”、“光束”开关、“敲响站台钟”、钢琴声开关）。390x844 移动端将宏伟大厅清晰呈现于触控控制栏上方。"
radius: "Beaux-Arts 铁路黄铜质感：6px 斜角按键、12px 深铜色抽屉、999px 机位胶囊。"
---

# 3D 圣诞火车站大厅 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **车站幽影** `#14110E` — 暖深青铜石材背景
- **洞石暖光** `#DEC9A4` — 沐浴阳光的 Beaux-Arts 石灰岩墙面与大理石地面
- **星空穹顶青** `#194D54` — 标志性彩绘星座筒状穹顶天花
- **大厅黄铜金** `#E8BD5B` — 四面中央大钟、翻牌点缀与翻牌主按钮
- **花环绯红** `#A61E2B` — 阳台丝绒蝴蝶结与登车票印鉴
- **日光奶油白** `#FFF3D6` — 体积光束与清晰展示衬线标题

## 字体排版
- **车站徽章、建筑标题与登车票抬头** — Cormorant Garamond（OFL），字重 600/700。请自托管字体文件。
- **机位切换、光影氛围与信息板自定义器** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **翻牌字母块、25 号站台读数与实时时钟** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：全幅 1440x900 宏伟车站大厅：50px 顶栏（`[STATION_NAME]`、含“翻牌微距”在内的 4 组机位视图、3 种光影氛围、“编辑信息板”、“导出 20 秒短片”）、无遮挡日光 3D 大厅视口，以及利落底部大厅控制栏（“翻转祝福信息板！”、“光束”开关、“敲响站台钟”、钢琴声开关）。390x844 移动端将宏伟大厅清晰呈现于触控控制栏上方。
- 圆角：Beaux-Arts 铁路黄铜质感：6px 斜角按键、12px 深铜色抽屉、999px 机位胶囊。

## 动效语言
- 利落有节奏的逐字符机械翻牌翻动，与咔嗒咔嗒拟音 1:1 精准同步。
- 被阳光点亮的微尘在高耸拱窗光柱中慵懒漂浮。
- 在星空穹顶、四面黄铜大钟与微距出发信息板之间平滑切换 4 组建筑运镜。

## 视觉与图像风格
100% 程序化 Three.js Beaux-Arts 大理石候车大厅、星空穹顶贴图、体积日光光束、动态翻牌画布信息板与复古登车纪念票 PNG。

## 品牌语气
宏伟 Beaux-Arts 永恒格调：日光暖洞石、青金星空穹顶、闪耀铁路黄铜、清脆机械翻牌声与动人归乡情怀。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-christmas-train-station-grand-hall · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
