---
name: "创业公司股权表与 SAFE 建模器"
name_en: "Startup Cap Table & SAFE Modeler"
colors:
  institutional_alabaster: "#F8F9FB"
  pure_ledger_white: "#FFFFFF"
  obsidian_slate_ink: "#0F172A"
  cobalt_equity_accent: "#1D4ED8"
  emerald_safe_mint: "#047857"
  dilution_amber: "#B45309"
typography:
  clean_swiss_interface_headers_form_labels_table_text: { family: "Inter", weights: [400, 500, 600, 700] }
  share_counts_share_prices_ownership_exit_payouts_tabular_nums: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "利落的 1px 网格描边瑞士便当盒密度，在 1440x900 桌面端完整无裁切呈现；在 390x844 移动端自动切换为简洁可折叠标签面板。"
radius: "精密 6px 建筑感面板与 4px 徽标。"
---

# 创业公司股权表与 SAFE 建模器 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **机构雪花白** `#F8F9FB` — 主日光瑞士工作台背景
- **纯净账本白** `#FFFFFF` — 利落的卡片、股权表账本行及输入托盘
- **黑曜石板岩墨** `#0F172A` — 主标题、表格数字及锐利边框
- **钴蓝股权强调色** `#1D4ED8` — 创始人股份、主控按钮及当前情景标签页
- **祖母绿 SAFE 薄荷色** `#047857` — SAFE 投资人份额段及正向退出收益
- **稀释琥珀色** `#B45309` — 期权池调整警告徽标与稀释差值提示

## 字体排版
- **简洁瑞士界面标题、表单标签与表格文本** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。
- **股数、每股价格、持股百分比与退出收益（tabular-nums）** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：利落的 1px 网格描边瑞士便当盒密度，在 1440x900 桌面端完整无裁切呈现；在 390x844 移动端自动切换为简洁可折叠标签面板。
- 圆角：精密 6px 建筑感面板与 4px 徽标。

## 动效语言
- 调整估值上限、融资规模或期权池目标时，SVG 股权环形图/堆叠柱状图平滑响应过渡
- 即时可视化稀释差值徽标，醒目标注每笔 SAFE 或期权池调整对创始人持股比例的影响

## 视觉与图像风格
零图库照片——纯粹利落的瑞士矢量金融图表（按轮次堆叠股权演变 SVG、退出瀑布面积/柱状 SVG 及规整的表格账本）。

## 品牌语气
机构级瑞士日光清晰感——纯净白色表面、等宽数字对齐精度、零暗黑模式噱头、零营销浮夸。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/startup-cap-table-safe-modeler · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
