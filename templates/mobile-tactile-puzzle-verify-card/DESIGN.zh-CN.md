---
name: "移动端触感拼图校验卡片"
name_en: "Mobile Tactile Puzzle Verify Card"
rounded: "full"
colors:
  frosted_studio_backdrop: "#F5F7FA"
  porcelain_verify_card: "#FFFFFF"
  recessed_rail_well: "#EDF2F7"
  calm_slate_ink: "#111C2D"
  muted_workspace_slate: "#64748B"
  alignment_cobalt_accent: "#2563EB"
  verified_emerald_accent: "#059669"
  rebound_coral_accent: "#E11D48"
typography:
  card_title_track_prompt_badges_and_drawer_controls: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  elapsed_seconds_pixel_offset_telemetry_and_tsx_code_inspector: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "视觉绝对居中的零干扰展台构图，无页头无页脚。独立卡片宽度为 w-[min(396px,calc(100vw-32px))]，内部留白 18px，紧凑顶栏、16:9 程序化画布与 56px 高触感滑轨之间保持 14px 垂直节奏（48px 圆形手柄内嵌 4px 轨道留边）。"
radius: "独立校验卡片 28px，内部程序化风景画框 18px，全圆角滑轨、圆形拖拽手柄与状态徽章 9999px，右下角浮动 Controls/Code 弹层 18px。"
---

# 移动端触感拼图校验卡片 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **磨砂展台画布** `#F5F7FA` — 纯净统一、零多余元素的全视口展台底色
- **陶瓷白校验卡** `#FFFFFF` — 独立悬浮校验卡片主体，配 1px 石板细边与柔和层次展台投影
- **凹陷滑轨槽** `#EDF2F7` — 内嵌式水平滑块通道与轻量状态胶囊底色
- **静谧深石板墨** `#111C2D` — 卡片主标题、滑块图标高对比墨色与代码抽屉标题
- **柔和工作区灰** `#64748B` — 次级状态提示、闲置滑轨文案与控件标签
- **对齐钴蓝高亮** `#2563EB` — 拖拽激活轨道轨迹、移动中磨砂拼图块边缘柔光与聚焦描边
- **校验翡翠绿** `#059669` — 落位成功确认徽章、成功态轨道填充与对勾描边
- **回弹珊瑚红** `#E11D48` — 未对齐瞬间的短暂红边反馈与回弹前「差一点，再试一次」轻提示

## 字体排版
- **卡片标题、滑轨提示、徽章与抽屉控件** — Plus Jakarta Sans（OFL），字重 500/600/700。请自托管字体文件。
- **完成耗时秒数、像素偏移遥测与 TSX 代码检视器** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：视觉绝对居中的零干扰展台构图，无页头无页脚。独立卡片宽度为 w-[min(396px,calc(100vw-32px))]，内部留白 18px，紧凑顶栏、16:9 程序化画布与 56px 高触感滑轨之间保持 14px 垂直节奏（48px 圆形手柄内嵌 4px 轨道留边）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的程序化 SVG 矢量插画与 Lucide 图标，零外部图片请求。内置 4 幅通透明快的多层次矢量风景（雪岭晨光、灯塔海湾、暖室植物园、北欧沙丘），通过共享 SVG 坐标系与确定性 clip-path 几何路径（经典拼图、六边卡槽、拱形榫头）确保底图与悬浮拼图块纹丝合缝。

## 形状与圆角
- 圆角规范：独立校验卡片 28px，内部程序化风景画框 18px，全圆角滑轨、圆形拖拽手柄与状态徽章 9999px，右下角浮动 Controls/Code 弹层 18px。（规范档位：`full`）

## 动效语言
- 指针捕获滑块手柄与裁切后的悬浮几何拼图块保持 1:1 水平精准同步，启用 touch-action: none 零延迟跟随。
- 闲置滑轨提示文字每 2.4s 柔和扫过一道水平磨砂微光；拖拽跨越进度里程碑时触发清脆微弱的 Web Audio 机械刻度音。
- 在对齐容差（默认 8px）内松手后，拼图块在 180ms 内磁吸落位并与凹槽严丝合缝，520ms 内一道斜向镜面高光扫过矢量画布，亮起带耗时读数（如「0.9s」）的翡翠绿校验徽章，并播放轻柔双音和声。
- 超出容差松手时，滑轨在 240ms 内触发利落水平微震，随后通过 requestAnimationFrame 阻尼弹簧物理将手柄与拼图块顺滑弹回 x=0。
- 点击换题按钮时圆形图标旋转 180deg，画布柔和切换至下一幅原创程序化 SVG 风景画并刷新凹槽坐标。所有动画严格遵循 prefers-reduced-motion: reduce。

## 品牌语气
宁静、利落、磨砂建筑感清晰度与精密机械触感，零营销冗余。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/mobile-tactile-puzzle-verify-card · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
