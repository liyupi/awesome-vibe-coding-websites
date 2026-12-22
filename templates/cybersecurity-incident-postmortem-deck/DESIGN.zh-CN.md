---
name: "网络安全事件复盘演示文稿"
name_en: "Cybersecurity Incident Postmortem Deck"
colors:
  sec_obsidian: "#090B10"
  panel_slate: "#111620"
  grid_border: "#1F2937"
  text_bright: "#F8FAFC"
  sev_crimson: "#EF4444"
  warn_amber: "#F59E0B"
  safe_emerald: "#10B981"
typography:
  slide_titles_cover_display_severity_headers: { family: "Space Grotesk", weights: [600, 700] }
  executive_prose_blameless_analysis_speaker_notes: { family: "Inter", weights: [400, 500, 600] }
  slide_indices_01_10_t_xxm_stamps_http_codes_slas: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "利落的居中 16:9 演示舞台，在 1440x900 桌面端完整适配且零垂直裁切；在 390x844 移动端流畅转为垂直幻灯片堆叠；支持 @media print 横向单页一图的 PDF 导出。"
radius: "拓扑模块与日志表格采用 4px 精密终端圆角，悬浮演讲者 HUD 采用 8px 圆角。"
---

# 网络安全事件复盘演示文稿 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **安全黑曜石** `#090B10` — 深邃取证级深色幻灯片画布
- **面板深岩灰** `#111620` — 抬升遥测卡片、拓扑视窗与悬浮 HUD 控制栏
- **网格细线灰** `#1F2937` — 1px 精密终端网格边框线
- **高亮雪白** `#F8FAFC` — 主展示标题与精确时间戳文字
- **严重告警绯红** `#EF4444` — 降级节点高亮与错误率尖峰曲线
- **预警琥珀橙** `#F59E0B` — 检测阈值、遏制节点标记与顶部进度细线
- **安全翡翠绿** `#10B981` — 已验证健康服务、零泄露徽章与已完成修复项

## 字体排版
- **幻灯片标题、封面主展示字与严重级别标题** — Space Grotesk（OFL），字重 600/700。请自托管字体文件。
- **高管摘要正文、无指责根因分析与演讲者备注** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **页码索引（01 / 10）、T+XXm 时间戳、HTTP 状态码与 SLA 指标** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：利落的居中 16:9 演示舞台，在 1440x900 桌面端完整适配且零垂直裁切；在 390x844 移动端流畅转为垂直幻灯片堆叠；支持 @media print 横向单页一图的 PDF 导出。
- 圆角：拓扑模块与日志表格采用 4px 精密终端圆角，悬浮演讲者 HUD 采用 8px 圆角。

## 动效语言
- 利落的 260ms 幻灯片切换过渡，完整遵循 prefers-reduced-motion
- 在第 04 页沿事件阶段 T+00m -> T+47m 推进回放时，SVG 节点状态色与连线高亮平滑过渡

## 视觉与图像风格
100% 利落的纯代码绘制安全工程图表：交互式 SVG 微服务爆炸半径拓扑图、实时错误率 / MTTD-MTTR SVG 恢复曲线、清晰的加密令牌校验流程以及结构化整改矩阵。零外部照片。

## 品牌语气
无指责、利落、取证级严谨、公开透明且沉着冷静——精确时间戳（`T+00m`）、绝不含糊其辞、视觉层级严明克制。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/cybersecurity-incident-postmortem-deck · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
