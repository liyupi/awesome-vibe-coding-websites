---
name: "3D 电影摄影机镜头剖面光学"
name_en: "3D Cinema Camera Lens Cutaway Optics"
colors:
  darkroom_matte: "#0A0B0F"
  metrology_slate: "#141721"
  ar_coating_emerald: "#10B981"
  laser_amber: "#F59E0B"
  dispersion_cyan: "#38BDF8"
  engraved_white: "#F8FAFC"
typography:
  precision_german_industrial_lens_headings_and_model_codes: { family: "Space Grotesk", weights: [500, 600, 700] }
  optical_inspector_controls_and_metrology_descriptions: { family: "Inter", weights: [400, 500, 600] }
  t_stops_t1_2_focus_m_dof_range_mtf_lp_mm_ior_and_timecode: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全幅 1440x900 光学实验台：48px 顶部焦段/机位/爆炸/导出栏、居中占主导的 Three.js 电影镜头剖面与 3D 光线追踪视口、320px 右侧计量与控制检查器（`T 档与对焦环`、`RGB 色散模式`、`实时虚化光斑盘`、`MTF 曲线`、`景深计算器`），以及 92px 底部 18 秒光学导演时间轴（`拉焦测试 → 收缩光圈 → 镜组爆炸`）。390x844 移动端将镜头剖面置于「控制 / MTF / 影片」标签页上方。"
radius: "精密机加工光学硬件质感：计量面板 3px、卡片 6px、焦段胶囊 999px。"
---

# 3D 电影摄影机镜头剖面光学 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暗房哑光黑** `#0A0B0F` — 主光学实验台环境背景
- **计量深岩灰** `#141721` — 检查器卡片、MTF 曲线图与虚化光斑预览底色
- **镀膜翡翠绿** `#10B981` — 光学镀膜点缀与合焦锁定读数
- **激光琥珀金** `#F59E0B` — 主 3D 光学射线、黄铜齿轮刻度与导出 WebM 主按钮
- **色散天青蓝** `#38BDF8` — 对焦距离环与 MTF 弧矢曲线
- **铭文纯白** `#F8FAFC` — 清晰锐利的镜筒刻字与遥测数据排版

## 字体排版
- **德系精密工业镜头标题与型号编码** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **光学检查器控件与计量说明** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **光圈 T 档（T1.2）、对焦米数、景深范围、MTF lp/mm、折射率 IOR 与时间码** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：全幅 1440x900 光学实验台：48px 顶部焦段/机位/爆炸/导出栏、居中占主导的 Three.js 电影镜头剖面与 3D 光线追踪视口、320px 右侧计量与控制检查器（`T 档与对焦环`、`RGB 色散模式`、`实时虚化光斑盘`、`MTF 曲线`、`景深计算器`），以及 92px 底部 18 秒光学导演时间轴（`拉焦测试 → 收缩光圈 → 镜组爆炸`）。390x844 移动端将镜头剖面置于「控制 / MTF / 影片」标签页上方。
- 圆角：精密机加工光学硬件质感：计量面板 3px、卡片 6px、焦段胶囊 999px。

## 动效语言
- 平滑的 9 叶片机械光圈收缩以及内部浮动玻璃镜组的真实轴向平移。
- 瞬时 60fps 3D 光学射线重算，清晰汇聚于 CMOS 传感器平面。
- 切换 T 档光圈时触发利落具触感的机械咔嗒定位音效。

## 视觉与图像风格
100% 实时 Three.js 50mm 电影镜筒剖面、11 片镀膜玻璃镜片、9 叶片光圈、发光 3D 折射光线束以及实时 MTF/焦外虚化图形。

## 品牌语气
德系光学工程的精密冷峻：哑光黑曜石阳极氧化金属、翠绿镜头镀膜与凌厉如刃的金色激光光束。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-cinema-camera-lens-cutaway-optics · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
