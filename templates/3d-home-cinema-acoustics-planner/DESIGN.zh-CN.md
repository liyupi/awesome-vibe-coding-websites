---
name: "3D 家庭影院声学规划器"
name_en: "3D Home Cinema Acoustics Planner"
colors:
  velvet_obsidian: "#11100F"
  acoustic_walnut_dark: "#1B1917"
  timber_hairline: "#2E2A26"
  linen_ink: "#F4F1EA"
  cove_brass: "#C89B54"
  dispersion_cyan: "#38BDF8"
typography:
  atelier_wordmark_screening_suite_headers: { family: "Cormorant Garamond", weights: [500, 600] }
  controls_material_swatches_spec_tabs: { family: "Plus Jakarta Sans", weights: [400, 500, 600] }
  rt60_seconds_hz_room_modes_viewing_angles_db_spl_bom: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "全出血 1440x900 暗调奢华工作室：顶部 52px 命令栏、左侧 268px 房间尺寸/阵列/声学处理控制栏、中央 Three.js 剖切放映厅（下方紧贴精炼的 172px 实时 6 频段 RT60 与轴向驻波声学分析仪条带），以及右侧 292px 观影几何（SMPTE 视角 / 地台视线 / 皇帝位声压级）、灯光与分项影音 BOM 栏。390x844 移动端将极具张力的 46vh 3D 放映厅置于房间/声学/BOM 标签抽屉之上。"
radius: "奢华声学克制：2px 工程图表、6px 卡片与控件、999px 声道阵列与射线叠加胶囊。"
---

# 3D 家庭影院声学规划器 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **丝绒黑曜石** `#11100F` — 主放映厅工作台画布背景
- **声学深胡桃** `#1B1917` — 侧边栏、声学图表与 BOM 卡片底色
- **原木细框线** `#2E2A26` — 1px 建筑级边框与图表坐标轴
- **亚麻暖白** `#F4F1EA` — 主标题、声学指标读数与控件标签
- **暗槽黄铜金** `#C89B54` — 观影视线光束、激活态高亮与主操作按钮
- **声学扩散青** `#38BDF8` — 3D 扬声器覆盖声锥与 RT60 最优衰减曲线

## 字体排版
- **工坊字标与放映厅套件标题** — Cormorant Garamond（OFL），字重 500/600。请自托管字体文件。
- **控件、材质色板与规范标签页** — Plus Jakarta Sans（OFL），字重 400/500/600。请自托管字体文件。
- **RT60 秒数、Hz 房间模态、观影视角 °、声压级 dB SPL 与 BOM 报价** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：全出血 1440x900 暗调奢华工作室：顶部 52px 命令栏、左侧 268px 房间尺寸/阵列/声学处理控制栏、中央 Three.js 剖切放映厅（下方紧贴精炼的 172px 实时 6 频段 RT60 与轴向驻波声学分析仪条带），以及右侧 292px 观影几何（SMPTE 视角 / 地台视线 / 皇帝位声压级）、灯光与分项影音 BOM 栏。390x844 移动端将极具张力的 46vh 3D 放映厅置于房间/声学/BOM 标签抽屉之上。
- 圆角：奢华声学克制：2px 工程图表、6px 卡片与控件、999px 声道阵列与射线叠加胶囊。

## 动效语言
- 平滑阻尼 Three.js 相机运镜（3/4 剖切、皇帝位主观视角、顶视平面、侧视视线）。
- 在检视光 / 映前暖光 / 暗场影院氛围间切换时的建筑暗槽灯带与银幕亮度实时调光。
- 添加声学吸音板与低频陷阱时，SVG RT60 曲线即刻重绘落入祖母绿目标区间。

## 视觉与图像风格
100% 程序化 Three.js 建筑级家庭影院、胡桃木格栅 PBR 贴图、半透明扬声器扩散锥与科学 RT60 图表。

## 品牌语气
私人奢华放映工坊与瑞士电声工程的融合：触手可及的温润质感、精准发光的几何光束，摒弃任何廉价霓虹感。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-home-cinema-acoustics-planner · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
