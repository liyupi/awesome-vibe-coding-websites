---
name: "3D 建筑别墅日照轨迹 CAD"
name_en: "3D Architectural Villa Sun-Path CAD"
colors:
  studio_limestone: "#F1EEE7"
  card_alabaster: "#FAF8F3"
  drafting_obsidian: "#161920"
  heliodon_amber: "#D97706"
  pool_teal: "#0E7490"
  hairline_travertine: "#DBD5C9"
typography:
  editorial_architectural_project_titles_and_studio_wordmark: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  cad_controls_room_properties_and_export_labels: { family: "Inter", weights: [400, 500, 600, 700] }
  azimuth_altitude_angles_lux_readings_m_area_bom_metrics_and_solar_time: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全宽 1440x900 建筑工程工作站：48px 顶部项目/视图/镜头/导出命令栏、居中的主导级 Three.js 3D 别墅视口（支持切换停靠式 2D 互动蓝图分屏视图）、320px 右侧标签式属性检查器（`体量与材质` / `日照与照度` / `BOM 与能耗`），以及 96px 底部天文太阳轨迹时间轴推杆（`05:30 → 20:30` + `播放 20 秒日照电影`）。390x844 移动端将沐浴日光中的 3D 别墅首图视口置于紧凑的蓝图/日照/BOM 标签页之上。"
radius: "瑞士建筑制图般克制锐利：制图开关 3px，属性卡片 6px，节气胶囊 999px。"
---

# 3D 建筑别墅日照轨迹 CAD — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **工作室石灰岩** `#F1EEE7` — 温润浅色建筑制图界面底色
- **雪花石膏卡片** `#FAF8F3` — 属性检查器卡片、2D 蓝图托盘与 BOM 弹窗
- **制图黑曜墨** `#161920` — 锐利主文字与深色演示强调色
- **日照仪焦琥珀** `#D97706` — 3D 太阳轨迹弧、太阳时游标与激活态遮阳控件
- **泳池青碧** `#0E7490` — 玻璃幕墙/水体遥测指标与蓝图选中描边
- **洞石细线** `#DBD5C9` — 1px 建筑标尺与尺寸标注线

## 字体排版
- **编辑风建筑项目标题与工作室字标** — Cormorant Garamond（OFL），字重 500/600/700。请自托管字体文件。
- **CAD 控件、房间属性与导出标签** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。
- **方位角/高度角、照度 lux 读数、m² 面积、BOM 工程指标与太阳时** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：全宽 1440x900 建筑工程工作站：48px 顶部项目/视图/镜头/导出命令栏、居中的主导级 Three.js 3D 别墅视口（支持切换停靠式 2D 互动蓝图分屏视图）、320px 右侧标签式属性检查器（`体量与材质` / `日照与照度` / `BOM 与能耗`），以及 96px 底部天文太阳轨迹时间轴推杆（`05:30 → 20:30` + `播放 20 秒日照电影`）。390x844 移动端将沐浴日光中的 3D 别墅首图视口置于紧凑的蓝图/日照/BOM 标签页之上。
- 圆角：瑞士建筑制图般克制锐利：制图开关 3px，属性卡片 6px，节气胶囊 999px。

## 动效语言
- 实时定向太阳阴影旋转与从破晓晨雾到暮色琥珀的瑞利散射天空色彩流转。
- 自定义 GLSL 无边泳池水面波纹与动态阳光焦散折射。
- 在首图、剖面剖切、屋顶平面与庭院人视镜头之间平滑阻尼样条过渡。

## 视觉与图像风格
100% 实时 Three.js 程序化 PBR 现代主义建筑模型、动态水面着色器、3D 天球日照穹顶与互动式 2D CAD 平面图。

## 品牌语气
博物馆级瑞士建筑软件气质——严谨克制的制图几何、温煦的地中海日光、利落精确的量化指标。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-architectural-villa-sun-path-cad · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
