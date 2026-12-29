---
name: "镜面光学玻璃交互按钮"
name_en: "Specular Glass Action Button"
rounded: "full"
colors:
  obsidian_stage: "#080B14"
  porcelain_studio: "#F2F5FA"
  electric_cobalt: "#2563EB"
  prism_cyan: "#06B6D4"
  brushed_brass: "#D4A64A"
  swiss_vermilion: "#E11D48"
  emerald_confirm: "#10B981"
  ink_slate: "#0F172A"
typography:
  display_button_label: { family: "Space Grotesk Variable", weights: [500, 600, 700] }
  studio_ui_inspector_controls: { family: "Plus Jakarta Sans Variable", weights: [400, 500, 600] }
  code_drawer_telemetry_readouts: { family: "JetBrains Mono Variable", weights: [400, 500] }
spacing: "舒展的单屏工坊构图：顶部 56px 精简栏，居中自适应主舞台（桌面端 min-height 460px，移动端 320px），为核心按钮四周留足至少 110px 呼吸空间，悬浮控件胶囊间保持 16px 间距，底部收敛为可折叠代码抽屉。"
radius: "旗舰按钮在液态玻璃、黑曜石辉光与拉丝黄铜下采用全光学胶囊圆角（9999px），切换至瑞士纸张时刻意转为利落的 10px 建筑倒角；悬浮控制坞采用 16px 外圆角搭配 9999px 内胶囊。"
---

# 镜面光学玻璃交互按钮 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **黑曜石舞台** `#080B14` — 深靛蓝基调的暗色工坊主画布背景
- **釉瓷工坊** `#F2F5FA` — 叠加微细建筑点阵网格的浅色工坊画布底色
- **电光钴蓝** `#2563EB` — 核心菲涅尔镜面边缘高光与激活控件主强调色（[ACCENT_HEX]）
- **棱镜青** `#06B6D4` — 辅助折射焦散边色与液态玻璃内缘高光
- **拉丝黄铜** `#D4A64A` — 拉丝黄铜材质的暖缎面金属基底与边缘高光
- **瑞士朱红** `#E11D48` — 瑞士纸张材质的利落机械指示圆点强调色
- **翠绿确认** `#10B981` — 成功形变态的确认光晕、SVG 对勾描边与复制成功反馈
- **墨岩灰** `#0F172A` — 浅色画布与瑞士纸张表面上的高对比度主文字色

## 字体排版
- **展示标题与按钮标签** — Space Grotesk Variable（OFL），字重 500/600/700。请自托管字体文件。
- **工坊界面与属性控件** — Plus Jakarta Sans Variable（OFL），字重 400/500/600。请自托管字体文件。
- **代码抽屉与光学遥测读数** — JetBrains Mono Variable（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：舒展的单屏工坊构图：顶部 56px 精简栏，居中自适应主舞台（桌面端 min-height 460px，移动端 320px），为核心按钮四周留足至少 110px 呼吸空间，悬浮控件胶囊间保持 16px 间距，底部收敛为可折叠代码抽屉。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码精密绘制：多层 CSS 镜面遮罩、径向/锥形菲涅尔光影渐变、内联 SVG 拉丝金属噪点滤镜、矢量轨道进度环、路径绘制对勾与 Lucide 界面图标，零外部位图。

## 形状与圆角
- 圆角规范：旗舰按钮在液态玻璃、黑曜石辉光与拉丝黄铜下采用全光学胶囊圆角（9999px），切换至瑞士纸张时刻意转为利落的 10px 建筑倒角；悬浮控制坞采用 16px 外圆角搭配 9999px 内胶囊。（规范档位：`full`）

## 动效语言
- 光标追踪菲涅尔边缘高光与轻微磁吸位移（最大 ±6px 平移）经由 requestAnimationFrame 弹簧插值平滑驱动（刚度 0.18，阻尼 0.78），呈现如物理惯性般的顺滑跟随。
- 具重量的按压段落反馈在 90ms cubic-bezier(0.2, 0, 0, 1) 内将按钮压缩至 scale(0.965) 与 translateY(2px)，松开时伴随轻盈弹簧回弹。
- 空闲、加载（SVG 轨道进度弧 + 周圈流动微光）与成功（SVG 路径绘制对勾 + 6 枚微细径向星芒刻线）三态在 340ms cubic-bezier(0.22, 1, 0.36, 1) 内平滑形变并保持宽度稳定。
- 4 个材质切换按钮与 3 种背景模式均配备弹簧滑移分段激活指示胶囊。
- 所有动画遵循 prefers-reduced-motion: reduce，减弱动态时禁用磁吸漂移、焦散扫光与弹簧回弹，保留清晰焦点环与瞬时状态切换。

## 品牌语气
精密、具触感、工业级组件工坊的克制明晰——冷静笃定、零营销废话，每一个微标签皆服务于交互本身。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/specular-glass-action-button · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
