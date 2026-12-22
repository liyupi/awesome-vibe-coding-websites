---
name: "3D 探险超级游艇船舶 CAD"
name_en: "3D Explorer Superyacht Naval CAD"
colors:
  deep_maritime: "#0A111D"
  chartroom_slate: "#131C2D"
  teak_champagne: "#D8B986"
  horizon_cyan: "#38BDF8"
  deck_ivory: "#F5F2EB"
  bulkhead_rule: "#233046"
typography:
  luxury_shipyard_vessel_names_and_editorial_headers: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  configurator_options_deck_toggles_and_naval_spec_labels: { family: "Inter", weights: [400, 500, 600, 700] }
  knots_range_nm_displacement_t_pitch_roll_degrees_and_froude_number: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全出血 1440x900 海洋可视化套件：顶部 48px 典藏版/视图模式/天空/导出命令栏，占据主导地位的 3D 海洋与船体视口（附利落的实时纵摇/横摇/航速航海倾角仪徽章），右侧 320px 三标签页船舶检查器（`外观与艉部甲板` / `剖切与内舱` / `海况与静水力`），以及底部 96px 的 20 秒航拍试航导演时间轴 + 节速油门滑块。390x844 移动端将远洋船体视口干净置于上方，下方切换配置/剖切/海况标签页。"
radius: "船厂舰桥级精密感：4px 航海开关、8px 检查器抽屉、999px 视图模式胶囊按钮。"
---

# 3D 探险超级游艇船舶 CAD — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **深邃海事蓝** `#0A111D` — 主暗色航海舰桥环绕背景
- **海图室岩灰** `#131C2D` — 船舶检查器、静水力图表与时间轴轨道
- **柚木香槟金** `#D8B986` — 奢华船体强调色、激活态甲板胶囊按钮与导出主操作按钮
- **海平线天青** `#38BDF8` — 静水力遥测数据、波浪矢量与航速读数
- **甲板象牙白** `#F5F2EB` — 主高可读性航海字体颜色
- **舱壁细线** `#233046` — 1px 细腻海事分割细线

## 字体排版
- **豪华船厂艇名与画册感标题** — Cormorant Garamond（OFL），字重 500/600/700。请自托管字体文件。
- **配置器选项、甲板切换与船舶规格标签** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。
- **航速节数、续航海里、排水量吨数、纵摇/横摇角度与傅汝德数** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：全出血 1440x900 海洋可视化套件：顶部 48px 典藏版/视图模式/天空/导出命令栏，占据主导地位的 3D 海洋与船体视口（附利落的实时纵摇/横摇/航速航海倾角仪徽章），右侧 320px 三标签页船舶检查器（`外观与艉部甲板` / `剖切与内舱` / `海况与静水力`），以及底部 96px 的 20 秒航拍试航导演时间轴 + 节速油门滑块。390x844 移动端将远洋船体视口干净置于上方，下方切换配置/剖切/海况标签页。
- 圆角：船厂舰桥级精密感：4px 航海开关、8px 检查器抽屉、999px 视图模式胶囊按钮。

## 动效语言
- 连续多倍频 GLSL Gerstner 海浪，物理驱动逼真的船体纵摇、横摇与垂荡。
- 液压艉部海滩俱乐部阳台平滑折叠至齐平水面，以及持续旋转的雷达桅杆。
- 丝滑的 4 镜头直升机试航无人机环绕运镜。

## 视觉与图像风格
100% 实时 Three.js 48m 探险超级游艇，具备多甲板剖切内舱与动态 GLSL Gerstner 海浪。

## 品牌语气
北欧超级游艇船厂奢华格调：利落的航海精密感、冷峻钢材与温润柚木的碰撞、宏伟的远洋尺度。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-explorer-superyacht-naval-cad · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
