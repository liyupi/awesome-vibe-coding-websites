---
name: "电影院排片网站"
name_en: "Movie Theater Showtimes Website"
colors:
  house: "#150A0E"
  velvet: "#5E1520"
  ticket: "#C13A47"
  cream: "#F2E7CE"
  bulb: "#FFD98A"
  dim: "#6B5335"
  line: "#3A1B22"
typography:
  display_marquee_and_film_titles: { family: "Bungee", weights: [400] }
  body_program_text: { family: "Karla", weights: [400, 500, 700] }
  mono_showtimes_seats_tallies: { family: "Courier Prime", weights: [400, 700] }
spacing: "区块上下内边距桌面端 py-24 / 移动端 py-16；容器 max-w-[1160px] px-6；海报网格间距 gap-8；卡片内边距 p-5 至 p-8。"
radius: "海报与面板为 rounded-md (6px)；会员卡片为 rounded-xl；星期芯片与场次胶囊为 rounded-full。"
---

# 电影院排片网站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暗厅黑** `#150A0E` — 页面底色，带梅子调的近黑色
- **丝绒红** `#5E1520` — 幕布、灯箱招牌底板、会员面板
- **影票红** `#C13A47` — 主按钮、当前星期芯片、悬停链接
- **奶油白** `#F2E7CE` — 节目单正文、深底标题
- **暖灯黄** `#FFD98A` — 点亮的灯箱灯泡、已选座位、高亮提示
- **暗铜棕** `#6B5335` — 熄灭态灯泡、招牌边框、安静细线
- **暗红线** `#3A1B22` — 细分隔线、卡片边框

## 字体排版
- **展示字体 / 灯箱与影片片名** — Bungee（OFL），字重 400。请自托管字体文件。
- **正文字体 / 节目单说明** — Karla（OFL），字重 400/500/700。请自托管字体文件。
- **等宽字体 / 场次时间、座号、票价合计** — Courier Prime（OFL），字重 400/700。请自托管字体文件。

## 间距与圆角
- 间距：区块上下内边距桌面端 py-24 / 移动端 py-16；容器 max-w-[1160px] px-6；海报网格间距 gap-8；卡片内边距 p-5 至 p-8。
- 圆角：海报与面板为 rounded-md (6px)；会员卡片为 rounded-xl；星期芯片与场次胶囊为 rounded-full。

## 动效语言
- 灯箱灯泡柔和闪烁：每颗圆点在 2.6s 内以 120ms 沿边框交错在 bulb 与 dim 间切换；仅变化不透明度（1 至 0.45），不缩放、不频闪。
- 灯箱下方的热映走马灯以 40s 循环向左滚动片名（使用 CSS translateX 关键帧配合重复一份内容实现无缝衔接）。
- 滚动显现：各区块在 400ms 内淡入并上浮 20px，交错 60ms（Motion whileInView，仅触发一次）。
- 座位交互：悬停抬升 2px，按压缩放至 0.9，选中在 150ms 内填充为 bulb 色并实时重算总价。
- 胶片颗粒静止保持 5% 不透明度且永不动效；悬停影片卡片时边框升亮为 dim 色，海报在 300ms 内缩放至 1.02。
- 遵循 prefers-reduced-motion：灯泡定格为 70% 点亮的静态样式，走马灯停止并改为自动换行的静态行，入场动画即时显示；选座仍正常切换状态但不做位移缩放。

## 视觉与图像风格
完全不使用实拍照片。全部视觉由代码绘制：丝绒幕布渐变（多层 linear-gradient 叠加柔和褶皱阴影）、聚光灯光锥（低不透明度圆锥渐变）、灯泡点阵灯箱边框、六张几何 SVG 电影海报、影厅选座图与银幕弧线，以及统一整页质感的 5% 胶片颗粒遮罩。

## 品牌语气
温暖且略带剧场感，像一位深受喜爱的老检票员：灯箱标语精炼，节目单介绍走心，没有刻板的商业套话。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/movie-theater-showtimes-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
