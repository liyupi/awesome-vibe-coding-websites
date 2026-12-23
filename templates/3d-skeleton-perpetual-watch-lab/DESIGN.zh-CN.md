---
name: "3D 镂空万年历陀飞轮腕表实验室"
name_en: "3D Skeleton Perpetual Watch Lab"
colors:
  velvet_obsidian: "#0A0B0E"
  brushed_slate: "#15171E"
  18k_rose_brass: "#D4A76A"
  synthetic_ruby: "#C81D4E"
  heat_blued_steel: "#2D5DA1"
  atelier_ivory: "#F3EFE6"
typography:
  maison_wordmark_model_heading: { family: "Cormorant Garamond", weights: [600, 700] }
  camera_tabs_alloy_chips_drawer: { family: "Inter", weights: [400, 500, 600] }
  28_800_vph_frequency_power_reserve_explode_caliber_code: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "全幅 1440x900 奢华微距舞台：顶部为精炼 52px 控制栏（`[MAISON_NAME]`、5 组微距机位、4 种表壳合金色片、「导出」），中央呈现熠熠生辉的 3D 镂空腕表，底部悬浮装配控制坞（「爆炸剖视 0%–100%」、「时间倍率 1x/60x/600x」、「旋转上链」、「滴答声效」）。390x844 移动端可在紧凑控制栏上方完整框显腕表主体。"
radius: "瑞士精密倒角雅致比例：按钮 6px、暗色玻璃控制坞 12px、合金色片圆钮 999px。"
---

# 3D 镂空万年历陀飞轮腕表实验室 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **黑曜绒幕** `#0A0B0E` — 制表工坊暗调摄影棚背景
- **拉丝玄岩** `#15171E` — 悬浮 HUD 顶栏与机芯规格抽屉
- **18K 玫瑰金铜** `#D4A76A` — 主齿轮系、玫瑰金表壳与激活态指示
- **人造红宝石** `#C81D4E` — 宝石轴眼轴承与高亮点缀
- **烤蓝精钢** `#2D5DA1` — 蓝钢螺钉、宝玑指针与摆轮点缀
- **工坊象牙白** `#F3EFE6` — 衬线标题与表盘镌刻刻度

## 字体排版
- **制表世家徽标与表款标题** — Cormorant Garamond（OFL），字重 600/700。请自托管字体文件。
- **机位标签、合金色片与规格抽屉** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **28,800 vph 振频、动力储存、爆炸视图百分比与机芯编号** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：全幅 1440x900 奢华微距舞台：顶部为精炼 52px 控制栏（`[MAISON_NAME]`、5 组微距机位、4 种表壳合金色片、「导出」），中央呈现熠熠生辉的 3D 镂空腕表，底部悬浮装配控制坞（「爆炸剖视 0%–100%」、「时间倍率 1x/60x/600x」、「旋转上链」、「滴答声效」）。390x844 移动端可在紧凑控制栏上方完整框显腕表主体。
- 圆角：瑞士精密倒角雅致比例：按钮 6px、暗色玻璃控制坞 12px、合金色片圆钮 999px。

## 动效语言
- 4Hz 持续往复摆动的摆轮、60 秒匀速公转的陀飞轮框架，以及按严格齿比咬合运转的齿轮系。
- 丝滑弹簧插值的 Z 轴爆炸拆解动效，平稳分层展开全部 8 层机芯结构。
- 上链时表冠呈现真实旋拧动效，动力储存指示同步回充。

## 视觉与图像风格
100% 程序化 Three.js 渐开线齿轮网格、红宝石轴承、蓝宝石表镜折射与 PMREM 柔光箱金属反射环境。

## 品牌语气
瑞士高级制表工艺美学：黑曜绒幕质感、璀璨玫瑰金黄铜齿轮、深红宝石轴承与手术级机械精密感。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-skeleton-perpetual-watch-lab · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
