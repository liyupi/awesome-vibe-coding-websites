---
name: "机械键盘轴体声音实验室"
name_en: "Mechanical Keyboard Switch Sound Lab"
colors:
  desk_mat_slate: "#E7E4DC"
  cnc_case_charcoal: "#1C1F26"
  pbt_cream_alpha: "#F6F3EC"
  botanical_sage_mod: "#2F5241"
  signal_terracotta: "#D95D39"
  acoustic_cyan: "#0EA5E9"
  graphite_legend: "#1E232B"
typography:
  studio_title_module_labels: { family: "Space Grotesk", weights: [500, 600, 700] }
  switch_descriptions_ui_pills: { family: "Inter", weights: [400, 500, 600] }
  keycap_legends_live_typing_text_wpm_force_telemetry: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "居中工作室桌面布局（max-w-[1220px]），在 1440x900 桌面首屏内完整排布顶部控制栏 + 紧凑打字试音与压力曲线遥测行 + 首屏全宽雕塑感 65% 键盘机身；在 390x844 移动端适配为紧凑试轴板与可流畅缩放/滚动的键盘布局。"
radius: "18px CNC 机加工铝合金外框、7px 带 3D 底部裙边（`border-b-4`）的凹面立体键帽，以及触感胶囊切换开关。"
---

# 机械键盘轴体声音实验室 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **桌垫板岩灰** `#E7E4DC` — 温暖工作室桌面衬托 CNC 机加工键盘
- **CNC 机身炭黑** `#1C1F26` — 倒角阳极氧化铝 65% 键盘外壳
- **PBT 奶油字母白** `#F6F3EC` — 默认字母区立体凹面键帽顶面
- **森语鼠尾草大键** `#2F5241` — 默认功能大键键帽（Tab、Shift、Enter、Backspace）
- **信号赤陶橙** `#D95D39` — 默认 Esc 与 Enter 增补键帽及实时 WPM 遥测强调色
- **声学青蓝** `#0EA5E9` — SVG 轴体压力行程曲线触发点标记
- **石墨字符黑** `#1E232B` — 清晰高对比度键帽字符与面板铭文

## 字体排版
- **实验室标题与模块标签** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **轴体说明与界面切换胶囊** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **键帽字符、实时打字文本、WPM 与压力遥测** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：居中工作室桌面布局（max-w-[1220px]），在 1440x900 桌面首屏内完整排布顶部控制栏 + 紧凑打字试音与压力曲线遥测行 + 首屏全宽雕塑感 65% 键盘机身；在 390x844 移动端适配为紧凑试轴板与可流畅缩放/滚动的键盘布局。
- 圆角：18px CNC 机加工铝合金外框、7px 带 3D 底部裙边（`border-b-4`）的凹面立体键帽，以及触感胶囊切换开关。

## 动效语言
- 40ms 瞬时物理键帽下压反馈（`translateY(3px)` + 底部裙边压缩 + 细腻微光），同步响应实体键盘 `keydown`/`keyup` 与鼠标/触控按压
- 每次按键时，SVG 轴体压力行程曲线上的垂直游标圆点平滑联动（在 prefers-reduced-motion 下瞬时跳转）

## 视觉与图像风格
雕塑感 CSS/SVG 65% 机械键盘硬件渲染（含内凹外壳倒角、右上角机加工音量/静音旋钮视觉、凹面键帽与 RGB/白光底灯开关），搭配实时 SVG 轴体触发压力行程曲线。

## 品牌语气
极致桌面美学工艺——哑光阳极氧化金属、立体球面键帽几何与利落的工程遥测面板。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/mechanical-keyboard-switch-sound-lab · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
