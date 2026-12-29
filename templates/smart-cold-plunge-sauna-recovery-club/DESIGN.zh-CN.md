---
name: "智能冷浸桑拿冷热疗愈恢复俱乐部"
name_en: "Smart Cold Plunge Sauna Recovery Club"
rounded: "full"
colors:
  birch_mist: "#F5F2EC"
  mineral_linen: "#EAE4D8"
  deep_slate: "#1E292B"
  roasted_cedar: "#9C5B34"
  glacial_teal: "#1C6E73"
  eucalyptus_sage: "#4E6E62"
  stone_hairline: "#D4CCBE"
  weathered_ash: "#525E5D"
typography:
  editorial_display_headlines_and_chamber_titles: { family: "Cormorant Garamond", weights: [400, 500, 600, 700] }
  body_copy_protocol_instructions_schedules_and_controls: { family: "DM Sans", weights: [400, 500, 600, 700] }
  chamber_temperatures_live_countdowns_and_session_time_slots: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "舒展克制的北欧建筑呼吸感：桌面端区块纵向间距 80px–112px（移动端 56px–72px），容器 `max-w-[1200px] mx-auto px-5 sm:px-8`，1px `#D4CCBE` 构图细线，24px–32px 卡片内边距。"
radius: "柔和有机建筑倒角：首屏视觉画框与协议工作台 `20px`（`rounded-2xl`），温控室与会员卡 `14px`（`rounded-xl`），筛选胶囊与主按钮 `9999px`（`rounded-full`）。"
---

# 智能冷浸桑拿冷热疗愈恢复俱乐部 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **桦木微雾** `#F5F2EC` — 主暖石灰岩编辑感页面背景画布
- **矿石亚麻** `#EAE4D8` — 排期表容器、温控室卡片与生理指南微凹表层
- **深岩板青** `#1E292B` — 主建筑墨色、高对比标题与深色桑拿核心功能带
- **焙烤雪松** `#9C5B34` — 温暖木质强调色，象征干蒸高温与热疗阶段计时环
- **冰川深青** `#1C6E73` — 清冽冷浸强调色，用于冷浸计时环、预约交互态与水波纹
- **尤加利鼠尾草** `#4E6E62` — 静息呼吸阶段强调色、实时余位指示与植物线描
- **岩纹细线** `#D4CCBE` — 精致 1px 建筑边框与排期表分割线
- **风化石灰** `#525E5D` — 次级正文、场次说明与排期注脚（在 #F5F2EC 上满足 WCAG AA）

## 字体排版
- **编辑感展示标题与温控室名称** — Cormorant Garamond（OFL），字重 400/500/600/700。请自托管字体文件。
- **正文内容、协议指引、排期与控件** — DM Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **室温遥测、倒计时与场次时段** — IBM Plex Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：舒展克制的北欧建筑呼吸感：桌面端区块纵向间距 80px–112px（移动端 56px–72px），容器 `max-w-[1200px] mx-auto px-5 sm:px-8`，1px `#D4CCBE` 构图细线，24px–32px 卡片内边距。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：零外部图片 URL。全部视觉焦点由纯代码绘制：首屏 HTML Canvas + 多层建筑感 SVG 浴场剖面（雪松格栅、玄武岩蒸气与冰川涟漪）、四座温控室定制建筑与植物 SVG 作品，以及极简几何徽标。

## 形状与圆角
- 圆角规范：柔和有机建筑倒角：首屏视觉画框与协议工作台 `20px`（`rounded-2xl`），温控室与会员卡 `14px`（`rounded-xl`），筛选胶囊与主按钮 `9999px`（`rounded-full`）。（规范档位：`full`）

## 动效语言
- 首屏建筑画框内 60fps 柔和 HTML Canvas 蒸气粒子与同心冰川水波纹，prefers-reduced-motion 下优雅定格。
- SVG 圆形进度环平滑描边插值，随热疗 #9C5B34、冷浸 #1C6E73、静息 #4E6E62 柔和换色。
- 计时运行期间呼吸光球按 4 秒吸、4 秒停、6 秒呼节律温和律动。
- 220ms cubic-bezier(0.22, 1, 0.36, 1) 侧滑预约抽屉与手风琴平滑展开。

## 品牌语气
沉静、笃实、富有感官质感与恢复力——以建筑克制感与清晰生理学表达呈现，远离浮夸的养生营销套话。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/smart-cold-plunge-sauna-recovery-club · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
