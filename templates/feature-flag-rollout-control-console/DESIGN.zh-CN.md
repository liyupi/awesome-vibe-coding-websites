---
name: "功能开关发布控制台"
name_en: "Feature Flag Rollout Control Console"
colors:
  console_canvas: "#F4F6FA"
  pure_panel: "#FFFFFF"
  obsidian_rail: "#0F172A"
  production_crimson: "#DC2626"
  rollout_indigo: "#4F46E5"
  live_emerald: "#059669"
  staging_amber: "#D97706"
  hairline_slate: "#DDE3EE"
typography:
  section_titles_workspace_headings: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  table_copy_targeting_controls_descriptions: { family: "Inter", weights: [400, 500, 600] }
  flag_keys_percentages_sdk_snippets_json_traces: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "在 1440x900 桌面端采用舒展的三区开发者 SaaS 布局：228px 黑曜石深色左侧栏 + 可滚动的功能开关清单 / 灰度发布检查器分栏；在 390x844 移动端切换为整洁的可折叠顶栏 + 上下堆叠检查器。"
radius: "利落的 DevOps 几何形态：8px 面板卡片、4px 等宽字体开关 Key 标签，以及富有触感的胶囊形开关。"
---

# 功能开关发布控制台 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **控制台画布** `#F4F6FA` — 清爽明亮的主工作区画布
- **纯白面板** `#FFFFFF` — 开关行、定向规则卡片与检查器抽屉
- **黑曜石侧栏** `#0F172A` — 固定深色开发者侧边导航栏与 SDK JSON 控制台表面
- **生产警示红** `#DC2626` — 生产环境安全提示带、熔断开关警报与确认弹窗
- **灰度靛蓝** `#4F46E5` — 主操作按钮、激活的定向规则徽章与百分比发布滑块
- **在线翡翠绿** `#059669` — 已开启的开关状态、健康的评估流量迷你折线图与命中规则
- **预发琥珀黄** `#D97706` — 预发环境指示器与实验分流高亮
- **细线板岩灰** `#DDE3EE` — 1px 精密数据表格分隔线

## 字体排版
- **区块标题与工作区主标题** — Plus Jakarta Sans（OFL），字重 500/600/700。请自托管字体文件。
- **表格文案、定向控件与说明文本** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **开关 Key、百分比数值、SDK 代码片段与 JSON 追踪日志** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：在 1440x900 桌面端采用舒展的三区开发者 SaaS 布局：228px 黑曜石深色左侧栏 + 可滚动的功能开关清单 / 灰度发布检查器分栏；在 390x844 移动端切换为整洁的可折叠顶栏 + 上下堆叠检查器。
- 圆角：利落的 DevOps 几何形态：8px 面板卡片、4px 等宽字体开关 Key 标签，以及富有触感的胶囊形开关。

## 动效语言
- 即时弹脆的切换开关过渡，以及丝滑的实时灰度分流进度条更新
- 每次切换生产环境开关时弹出干脆利落的安全确认浮层，防止误操作导致线上故障

## 视觉与图像风格
纯粹高密度开发者界面，为每个开关配备内联 SVG 评估流量迷你折线图、按环境分色的顶部警示横幅，以及带语法着色的 JSON 评估器输出。

## 品牌语气
关键任务级开发者精准感——利落的表格清晰度、明确无误的安全提示、零视觉干扰。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/feature-flag-rollout-control-console · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
