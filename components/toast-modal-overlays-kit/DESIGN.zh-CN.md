---
name: "轻提示与模态浮层组件套件"
name_en: "Toast & Modal Overlays Kit"
rounded: "full"
colors:
  studio_mist: "#F6F8FB"
  night_slate: "#080C14"
  ink_slate: "#0F172A"
  mint_accent: "#10B981"
  sky_accent: "#0EA5E9"
  rose_danger: "#F43F5E"
typography:
  display: { family: "Inter", weights: [600, 700] }
  body: { family: "Inter", weights: [400, 500] }
  mono: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "24px 网格槽距、24px 卡片展台内边距，以及利落的 16px 模态框外边距。"
radius: "模态弹窗与抽屉圆角 18px，堆叠轻提示圆角 14px，操作胶囊按钮圆角 999px。"
---

# 轻提示与模态浮层组件套件 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **展厅雾白** `#F6F8FB` — 浅色模式画廊基底背景
- **夜幕岩黑** `#080C14` — 暗黑模式背景与利落模态框遮罩底色
- **深岩墨黑** `#0F172A` — 弹窗主标题与图标颜色
- **薄荷翠绿** `#10B981` — 成功轻提示与主确认按钮强调色
- **晴空天蓝** `#0EA5E9` — 聚光灯导览高亮环与信息状态标识
- **玫瑰警示红** `#F43F5E` — 长按确认危险操作强调色

## 字体排版
- **展示标题** — Inter（OFL），字重 600/700。请自托管字体文件。
- **正文内容** — Inter（OFL），字重 400/500。请自托管字体文件。
- **等宽数据** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：24px 网格槽距、24px 卡片展台内边距，以及利落的 16px 模态框外边距。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：纯粹利落的 UI 界面层、多层次高程阴影与 SVG 聚光灯镂空遮罩；零外部图片。

## 形状与圆角
- 圆角规范：模态弹窗与抽屉圆角 18px，堆叠轻提示圆角 14px，操作胶囊按钮圆角 999px。（规范档位：`full`）

## 动效语言
- 通知堆叠卡片的弹簧纵深叠层动效（`scale`、`translateY`、`opacity`）
- 可拖拽底部抽屉基于指针速度追踪的吸附回弹

## 品牌语气
利落的设计系统工艺：沉静遮罩幕布、弹簧阻尼层级浮升与顺畅的 Esc 键关闭体验。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/toast-modal-overlays-kit · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
