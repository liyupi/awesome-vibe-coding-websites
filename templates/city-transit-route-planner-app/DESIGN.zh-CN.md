---
name: "城市公交与路线规划 App"
name_en: "City Transit & Route Planner App"
colors:
  swiss_transit_white: "#F8FAFC"
  card_pure_white: "#FFFFFF"
  transit_charcoal: "#0F172A"
  metro_blue_line: "#0284C7"
  amber_pier_line: "#D97706"
  emerald_ridge_line: "#059669"
typography:
  swiss_neo_grotesque_signage_and_ui: { family: "Inter", weights: [400, 500, 600, 700] }
  departure_countdowns_platform_numbers_and_route_durations: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "移动端（<768px）将紧凑的路线控件置于交互式线网图与行程卡上方，并在固定 64px 底部标签栏上方保留 80px 安全留白。桌面端（>=1024px）展示瑞士风顶栏 + 分栏工作区（左侧 420px 行程与控制栏 + 右侧自适应可缩放交互 SVG 地铁线网图）。"
radius: "路线与站点卡片 14px、输入框与缩放控件 10px、线路代码徽章（B1、A2、E3）与倒计时胶囊 999px。"
---

# 城市公交与路线规划 App — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **瑞士轨交浅白** `#F8FAFC` — 干净清爽的主画布背景
- **卡片纯白** `#FFFFFF` — 路线行程面板与发车时刻卡片
- **轨交深炭** `#0F172A` — 主排版文字、站点圆环与高对比度徽章
- **地铁蓝湾线** `#0284C7` — 蓝湾线线路描边、主操作按钮与选中标签
- **琥珀码头线** `#D97706` — 琥珀码头线线路描边与运营提示高亮
- **翠岭线绿** `#059669` — 翠岭线线路描边与「准点运行」实时徽章

## 字体排版
- **瑞士新怪诞导视标识与界面文字** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。
- **发车倒计时、站台编号与行程耗时** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：移动端（<768px）将紧凑的路线控件置于交互式线网图与行程卡上方，并在固定 64px 底部标签栏上方保留 80px 安全留白。桌面端（>=1024px）展示瑞士风顶栏 + 分栏工作区（左侧 420px 行程与控制栏 + 右侧自适应可缩放交互 SVG 地铁线网图）。
- 圆角：路线与站点卡片 14px、输入框与缩放控件 10px、线路代码徽章（B1、A2、E3）与倒计时胶囊 999px。

## 动效语言
- 沿已规划路段呈现平滑流淌的 SVG 路线路径高亮动画。
- 实时分钟倒计时徽章配有柔和脉动的翠绿圆点。
- 尊重 prefers-reduced-motion 设置；所有内容首屏立即可见。

## 视觉与图像风格
100% 纯代码绘制的瑞士轨交导视图形：可缩放 18 站几何 SVG 地铁示意图，含海岸线浅色底纹、换乘双环节点、动态路线高亮以及 Lucide 交通图标。

## 品牌语气
瑞士式精密清晰、一目了然的线路色彩层级，沉稳可靠。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/city-transit-route-planner-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
