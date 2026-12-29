---
name: "广电级字幕条动效套件"
name_en: "Broadcast Lower Thirds Motion Kit"
rounded: "md"
colors:
  broadcast_dark: "#0A0E15"
  panel_slate: "#131A26"
  crisp_white: "#F8FAFC"
  broadcast_emerald: "#10B981"
  cobalt_key: "#3B82F6"
typography:
  display: { family: "Plus Jakarta Sans", weights: [600, 700] }
  body: { family: "Inter", weights: [400, 500, 600] }
  mono: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "清爽的三栏式广电工作站布局，配以充裕的监视器视口与利落的 12px 控件间距。"
radius: "监视器边框圆角 12px，控件与人名条底板圆角 8px。"
---

# 广电级字幕条动效套件 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **导播深黑** `#0A0E15` — 监视器外框与控制面板
- **面板岩灰** `#131A26` — 属性检查器卡片与预设磁贴
- **清脆纯白** `#F8FAFC` — 字幕条主文案
- **广电翠绿** `#10B981` — 默认强调色带与直播徽标
- **钴蓝键色** `#3B82F6` — 次级强调色预设

## 字体排版
- **展示标题** — Plus Jakarta Sans（OFL），字重 600/700。请自托管字体文件。
- **正文内容** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **等宽数据** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：清爽的三栏式广电工作站布局，配以充裕的监视器视口与利落的 12px 控件间距。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：程序化演播室背景场景 + 真实透明 Alpha 棋盘格 + 锐利矢量字幕条底板。

## 形状与圆角
- 圆角规范：监视器边框圆角 12px，控件与人名条底板圆角 8px。（规范档位：`md`）

## 动效语言
- 完全由归一化时间 `t` 驱动的非对称入场（指数级 ease-out）、平稳停留与利落退场动效编排

## 品牌语气
广播级字幕图形控台：精准的标题安全区对齐、顺滑的入场/停留/退场缓动曲线、零视觉杂讯。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/broadcast-lower-thirds-motion-kit · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
