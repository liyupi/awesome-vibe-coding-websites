---
name: "发票生成器工具"
name_en: "Invoice Generator Tool"
colors:
  canvas: "#F3F0E9"
  panel: "#FBFAF7"
  paper: "#FFFFFF"
  ink: "#18201D"
  muted: "#68716B"
  rule: "#D9DDD6"
  accent: "#1F6F54"
  accent_soft: "#DDEBE3"
  danger: "#A54732"
typography:
  document_display_and_invoice_totals: { family: "Source Serif 4 Variable", weights: [600, 700] }
  application_ui_labels_inputs_and_body_copy: { family: "Inter Variable", weights: [400, 500, 600, 700] }
  quantities_rates_invoice_number_and_aligned_amounts: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "采用 4px 基准网格。桌面端页面内边距 28px，顶栏高 64px，编辑卡片内边距 20px，表单分区间距 24px，输入框高度不低于 44px，工作区双栏间距 24px。发票纸张桌面端内边距 48px、移动端 28px。移动端页面内边距 16px，卡片内边距 16px，字段间距 12px。"
radius: "编辑卡片与主按钮 10px，输入框与次级按钮 8px，仅小号已保存状态胶囊使用 999px，发票纸张 2px。避免滥用全胶囊形与悬浮圆角容器。"
---

# 发票生成器工具 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **画布灰** `#F3F0E9` — 工作区背后的暖灰色应用底色。
- **面板米白** `#FBFAF7` — 编辑器卡片、抽屉及克制的次级承载面。
- **票纸纯白** `#FFFFFF` — 实时发票纸张与全部打印页面。
- **深墨黑** `#18201D` — 主文字、发票抬头与高强调边框。
- **柔和灰** `#68716B` — 保持良好可读对比度的辅助提示、元信息与次级标签。
- **细线灰** `#D9DDD6` — 输入框边框、表格横线与分割线。
- **松墨绿** `#1F6F54` — 主操作按钮、激活标签页、聚焦环与选中动作。
- **浅松绿** `#DDEBE3` — 已保存状态底色、激活字段浅底与精致发票点缀色块。
- **警示红** `#A54732` — 严格仅用于删除与移除操作。

## 字体排版
- **文档标题与发票总计金额** — Source Serif 4 Variable（OFL），字重 600/700。请自托管字体文件。
- **应用界面、标签、输入框与正文** — Inter Variable（OFL），字重 400/500/600/700。请自托管字体文件。
- **数量、单价、发票编号与对齐金额** — IBM Plex Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：采用 4px 基准网格。桌面端页面内边距 28px，顶栏高 64px，编辑卡片内边距 20px，表单分区间距 24px，输入框高度不低于 44px，工作区双栏间距 24px。发票纸张桌面端内边距 48px、移动端 28px。移动端页面内边距 16px，卡片内边距 16px，字段间距 12px。
- 圆角：编辑卡片与主按钮 10px，输入框与次级按钮 8px，仅小号已保存状态胶囊使用 999px，发票纸张 2px。避免滥用全胶囊形与悬浮圆角容器。

## 动效语言
- 按钮悬停、边框变色、聚焦环、标签页与抽屉遮罩采用 120–160ms ease-out 过渡；绝不对计算结果数字做滚动动画或延迟更新。
- 新增明细行在 160ms 内淡入并向上轻移 6px，删除行退出时避免剧烈版面跳动。
- 轻量提示条（Toast）自底部以 180ms 淡入并上浮 8px 呈现；常用客户抽屉在桌面端自右侧滑入 16px，在移动端以全屏面板淡入。
- 在 prefers-reduced-motion 下移除所有滑动与行入场位移，使全部状态切换即时生效。

## 视觉与图像风格
不使用任何图库照片或 AI 生成图。首屏视觉锚点即精致的实时发票本身：利落的纯白纸面、原创开票方双字母徽章、精细表格线、条理清晰的明细行与工整的合计区，下方托以柔和阴影 0 18px 50px rgba(24,32,29,0.10)。上传 Logo 前，根据 [ISSUER_NAME] 自动生成置于浅松绿方框内的简洁双字母徽章。上传控件支持本地 PNG、JPEG 或 WebP（上限 2 MB）且仅显示于发票 Logo 位。操作图标采用 Lucide，并将 [BRAND] 品牌徽标绘制为原创几何单据勾选 SVG；绝不使用真实企业或支付机构标志。

## 品牌语气
沉稳干练、精准克制、亲切好懂，带纸张单据质感。采用直白标签与实用辅助提示，杜绝营销口号、虚假云端宣称或财务建议。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/invoice-generator-tool · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
