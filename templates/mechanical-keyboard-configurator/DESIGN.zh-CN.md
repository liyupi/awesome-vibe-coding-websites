---
name: "机械键盘配置器"
name_en: "Mechanical Keyboard Configurator"
colors:
  graphite_studio: "#16171B"
  warm_cream: "#F3E9D2"
  signal_orange: "#FF6B35"
  machined_teal: "#2EC4B6"
typography:
  display_and_controls: { family: "Barlow", weights: [500, 600, 700] }
  part_codes_and_prices: { family: "IBM Plex Mono", weights: [400, 500] }
spacing: "64px 功能顶栏；居中 1440px 宽工作台采用 2:1 舞台与检查器分栏，28px 列间距、20px 面板内边距，底部配有配置摘要条。手机端舞台置于上方，下方为通栏检查器。"
radius: "控件 5px、面板 10px、分隔线 1px。"
---

# 机械键盘配置器 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **石墨影棚黑** `#16171B` — 影棚背景与外壳主底色
- **温润奶油白** `#F3E9D2` — 默认字母区键帽与高对比度文字
- **信号橙** `#FF6B35` — Esc 键、配深色文字的主操作按钮及当前选中标签
- **机加工青绿** `#2EC4B6` — 点缀功能键、焦点轮廓与已保存状态

## 字体排版
- **展示标题与控件标签** — Barlow（OFL），字重 500/600/700。请自托管字体文件。
- **配件编号与价格数字** — IBM Plex Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：64px 功能顶栏；居中 1440px 宽工作台采用 2:1 舞台与检查器分栏，28px 列间距、20px 面板内边距，底部配有配置摘要条。手机端舞台置于上方，下方为通栏检查器。
- 圆角：控件 5px、面板 10px、分隔线 1px。

## 动效语言
- 支持鼠标指针与触控拖拽带阻尼的轨道旋转和受限缩放，可一键吸附至正视、俯视与透视视角。
- 鼠标悬停与物理按键敲击时按键下压并回弹；在系统开启减弱动态效果（reduced motion）时保持克制动效。

## 视觉与图像风格
完全由代码生成的原创 3D 产品模型：雕刻带轻微顶面凹弧与行高阶梯的锥形键帽，通过共享 Canvas 字符图集在键帽顶面印制清晰可读的字符；精细刻画外壳倒角、脚垫、边缘线条、内嵌定位板、柔和接触阴影以及石墨台面上的高光接缝。

## 品牌语气
将精密工业产品摄影转译为程序化几何建模，界面标签简短直白。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/mechanical-keyboard-configurator · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
