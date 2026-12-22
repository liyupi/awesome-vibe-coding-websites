---
name: "限流算法沙盒"
name_en: "Rate Limit Algorithm Sandbox"
colors:
  swiss_paper_stone: "#F6F5F1"
  panel_white: "#FFFFFF"
  technical_ink: "#12151A"
  http_200_emerald: "#0F766E"
  http_429_vermilion: "#C83E2B"
  swiss_hairline: "#E2E0D8"
typography:
  console_title_algorithm_card_headers: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  explanations_scenario_notes_control_labels: { family: "Inter", weights: [400, 500, 600] }
  endpoints_timestamps_200_ok_429_rps_sliders_exported_lua_ts_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "利落的 12 栏瑞士风日光工作台，在 1440x900 桌面端工整呈现（顶栏 + 流量注入条 + 2x2 实时算法对比网格 + 底部遥测/代码双栏）；在 390x844 移动端转为纵向卡片流。"
radius: "建筑感 4px–6px 面板，配利落的 1px 边框且不使用模糊投影。"
---

# 限流算法沙盒 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **瑞士暖石纸** `#F6F5F1` — 清爽的日光控制台背景
- **面板纯白** `#FFFFFF` — 算法卡片、遥测时间轴与代码导出抽屉
- **技术墨黑** `#12151A` — 主标题、表格指标与利落的瑞士风分割线
- **HTTP 200 翡翠绿** `#0F766E` — 放行请求、健康令牌水位与仿真运行中指示器
- **HTTP 429 朱红** `#C83E2B` — 限流/拒绝请求、边界毛刺告警与丢弃计数器
- **瑞士发丝灰** `#E2E0D8` — 1px 精密布局分割线与矩阵网格线

## 字体排版
- **控制台标题与算法卡片抬头** — Plus Jakarta Sans（OFL），字重 500/600/700。请自托管字体文件。
- **算法说明、场景注释与控件标签** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **端点路径、时间戳、`200 OK` / `429`、RPS 滑块与导出的 Lua/TS 代码** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：利落的 12 栏瑞士风日光工作台，在 1440x900 桌面端工整呈现（顶栏 + 流量注入条 + 2x2 实时算法对比网格 + 底部遥测/代码双栏）；在 390x844 移动端转为纵向卡片流。
- 圆角：建筑感 4px–6px 面板，配利落的 1px 边框且不使用模糊投影。

## 动效语言
- 流畅的 30fps 动态 SVG 令牌水位、漏桶滴落队列与滑动窗口扫描条
- 流量突发抵达时，各算法卡片上的脉冲胶囊即时闪烁翡翠绿 `200` 或朱红 `429`

## 视觉与图像风格
100% 锐利矢量 SVG 桶/窗口示意图、实时吞吐量时间轴与语法着色代码块（零外部图片）。

## 品牌语气
日光瑞士风建筑级遥测美学——温润的技术石纸底色、发丝般锐利的 1px 石墨边框、鲜明的翡翠绿 200 与朱红 429 状态指示以及高密度等宽表格指标。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/rate-limit-algorithm-sandbox · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
