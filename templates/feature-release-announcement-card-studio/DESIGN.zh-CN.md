---
name: "功能发布公告卡片工作室"
name_en: "Feature Release Announcement Card Studio"
colors:
  studio_shell: "#0D0F13"
  panel_surface: "#151821"
  border_subtle: "#262B38"
  text_bright: "#F8FAFC"
  electric_indigo: "#6366F1"
  acid_emerald: "#10B981"
typography:
  card_display_headlines_studio_title: { family: "Space Grotesk", weights: [600, 700] }
  editor_controls_card_feature_bullets: { family: "Plus Jakarta Sans", weights: [400, 500, 600] }
  version_pills_cli_terminal_mockup_telemetry_numbers: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "在 1440x900 桌面端采用零冗余的全视口工作室界面（左侧 380px 可滚动编辑导轨 + 右侧带细腻点阵背景的宽敞居中画板舞台）；在 390x844 移动端整洁堆叠为「上方画板 / 下方控件」。"
radius: "工作室卡片与按钮采用 10px 圆角，导出的公告配图支持自定义圆角框线。"
---

# 功能发布公告卡片工作室 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **工作室暗壳** `#0D0F13` — 深色工作室外框，凸显中央实时画板
- **面板深灰** `#151821` — 左侧编辑面板与顶部工具栏背景
- **细线暗边** `#262B38` — 工作室界面细线分隔边框
- **亮白文字** `#F8FAFC` — 编辑器主排版文字
- **电光靛蓝** `#6366F1` — 工作室主导出按钮与默认卡片强调色
- **荧光翡翠** `#10B981` — 性能提速差值指标与终端成功状态

## 字体排版
- **卡片展示主标题与工作室名称** — Space Grotesk（OFL），字重 600/700。请自托管字体文件。
- **编辑器控件与卡片亮点列表** — Plus Jakarta Sans（OFL），字重 400/500/600。请自托管字体文件。
- **版本胶囊、CLI 终端样机与遥测数字** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：在 1440x900 桌面端采用零冗余的全视口工作室界面（左侧 380px 可滚动编辑导轨 + 右侧带细腻点阵背景的宽敞居中画板舞台）；在 390x844 移动端整洁堆叠为「上方画板 / 下方控件」。
- 圆角：工作室卡片与按钮采用 10px 圆角，导出的公告配图支持自定义圆角框线。

## 动效语言
- 切换画幅比例（16:9 <-> 4:5）、背景主题或产品展示框时流畅顺滑过渡
- 复制卡片配置或触发 2x PNG 下载时呈现细腻触感确认状态

## 视觉与图像风格
100% 矢量与 HTML5 Canvas 2D 画板渲染（精致的程序化网格渐变、蓝图网格线、纯代码绘制的浏览器 UI 窗口、终端 CLI 部署输出与性能基准对比柱条）。零外部位图，确保 `canvas.toDataURL('image/png')` 绝不会触发跨域污染。

## 品牌语气
利落、创客导向、充满活力且极致实用——每一项控件改动都直接实时映射到画板，视觉反馈立竿见影。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/feature-release-announcement-card-studio · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
