---
name: "弹簧物理底部抽屉面板"
name_en: "Spring Bottom Sheet Drawer"
rounded: "none"
colors:
  studio_pure_white: "#FFFFFF"
  architectural_slate_ink: "#0F172A"
  cobalt_signal: "#2563EB"
  terracotta_pulse: "#EA580C"
  teal_confirm: "#0D9488"
  gallery_vessel_mist: "#F8FAFC"
  hairline_border_stone: "#E2E8F0"
  muted_telemetry_slate: "#64748B"
  warm_alabaster_paper: "#F8F6F1"
  carbon_obsidian_ink: "#090B10"
typography:
  sheet_heading_backdrop_workspace_title_popover_headers_code_drawer_title: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  action_row_labels_descriptions_floating_pill_triggers_physics_control_labels: { family: "Inter", weights: [400, 500, 600] }
  live_detent_percentage_telemetry_58_40_65_90_physics_slider_values_tsx_code_viewer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全屏 100dvh 纯粹极简工作室舞台：无顶部导航栏、无常驻侧边或底部控制坞、无页脚。居中雕塑感交互预览卡片以英雄级尺寸落于视口正中（1440x900 桌面端 w-[min(480px,calc(100vw-24px))] h-[min(680px,calc(100dvh-64px))]；390x844 移动端 w-[calc(100vw-24px)] h-[min(740px,calc(100dvh-48px))]），四周环绕充裕的纯白 #FFFFFF 呼吸留白，右下角 bottom-4 right-4 sm:bottom-5 sm:right-5 仅静置一枚 <= 40px 半透明 Controls + Code 胶囊。"
radius: "居中雕塑预览卡片 32px（rounded-[32px]），实时缩放景深背景层内圆角动态形变 0px -> 20px，弹簧底部抽屉顶部圆角 28px（rounded-t-[28px]），触感拉手 9999px 胶囊，操作行 16px（rounded-2xl），吸附档位选择器与右下角悬浮胶囊 9999px 全圆胶囊，玻璃态参数浮层 20px，侧滑代码抽屉 24px。"
---

# 弹簧物理底部抽屉面板 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **工作室纯白** `#FFFFFF` — 默认全屏 100dvh 极简工作室画布底色及清爽悬浮抽屉主体表面
- **建筑深石板墨** `#0F172A` — 符合 WCAG AAA 高对比度的抽屉主标题、操作行文案及按压态拉手填充色
- **信号钴蓝** `#2563EB` — 标志性主强调色（[ACCENT_HEX]），用于激活吸附档位胶囊、核心操作图标徽标、滑块把手与复制 TSX 主按钮
- **陶土脉冲橙** `#EA580C` — 暖调辅助强调色，用于导出矢量资源包操作徽标、顶部橡皮筋过拉张力提示与暖雪花石膏预设高光
- **确认青绿** `#0D9488` — 操作行完成勾选标记、音效开启状态指示灯、代码复制成功徽章与冷雾磨砂预设强调色
- **画廊容器浅雾** `#F8FAFC` — 居中雕塑预览容器内部柔和的建筑景深工作区底色，使景深缩放与纯白 #FFFFFF 外舞台形成清晰分层
- **细石描边灰** `#E2E8F0` — 预览容器外框、抽屉顶部高光边、操作行分隔线及右下角悬浮胶囊的 1px 精密描边
- **静谧遥测石板灰** `#64748B` — 操作行副标题说明、实时档位百分比读数与低干扰滑块标签
- **暖雪花石膏纸白** `#F8F6F1` — 暖雪花石膏材质预设的外舞台画布底色，搭配纯净白色浮层抽屉
- **炭黑曜石墨** `#090B10` — 炭黑墨色材质预设的深色工作室背景，搭配抬升态 #141821 深色抽屉表面

## 字体排版
- **抽屉主标题、景深工作区标题、参数浮层标题与代码抽屉标题** — Plus Jakarta Sans（OFL），字重 500/600/700。请自托管字体文件。
- **操作行标题、说明文案、悬浮胶囊触发按钮与物理滑块标签** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **实时档位百分比遥测（58%、40%、65%、90%）、物理滑块数值与 TSX 代码预览器** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全屏 100dvh 纯粹极简工作室舞台：无顶部导航栏、无常驻侧边或底部控制坞、无页脚。居中雕塑感交互预览卡片以英雄级尺寸落于视口正中（1440x900 桌面端 w-[min(480px,calc(100vw-24px))] h-[min(680px,calc(100dvh-64px))]；390x844 移动端 w-[calc(100vw-24px)] h-[min(740px,calc(100dvh-48px))]），四周环绕充裕的纯白 #FFFFFF 呼吸留白，右下角 bottom-4 right-4 sm:bottom-5 sm:right-5 仅静置一枚 <= 40px 半透明 Controls + Code 胶囊。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 代码绘制的雕塑级光学界面：纯净 #FFFFFF 全屏工作室舞台、带多层柔和环境阴影的无边框建筑感预览卡片（严禁假手机外壳、刘海或操作系统状态栏）、景深背景中的 [BRAND] 几何矢量微缩卡片、Lucide 矢量图标与纯 TS 语法高亮代码抽屉，零外部图片或位图素材。

## 形状与圆角
- 圆角规范：居中雕塑预览卡片 32px（rounded-[32px]），实时缩放景深背景层内圆角动态形变 0px -> 20px，弹簧底部抽屉顶部圆角 28px（rounded-t-[28px]），触感拉手 9999px 胶囊，操作行 16px（rounded-2xl），吸附档位选择器与右下角悬浮胶囊 9999px 全圆胶囊，玻璃态参数浮层 20px，侧滑代码抽屉 24px。（规范档位：`none`）

## 动效语言
- 首屏初次绘制时弹簧底部抽屉默认在 58% 平衡停靠档位展开（绝不在加载时关闭），同时后方景深背景层直观缩放至 0.94、顶部圆角浮现并覆有校准半透明遮罩。
- 在触感拉手与抽屉顶部区域进行 60fps Pointer Capture 连续拖拽时，抽屉纵向位移与指针 1:1 紧贴跟随，拉手按压瞬间微妙加宽加深并实时刷新高度百分比读数。
- 向上拖拽超过 90% 顶棚档位时介入对数型橡皮筋过拉阻尼（over * resistance / (1 + over / 140)），亮起细微的陶土脉冲橙弹性边缘提示并在松手后干脆回弹至 90%。
- 拖拽松手后依据指针速度进行动量预测（position + velocity * 0.12），以可调刚度（默认 380）与阻尼（默认 32）精准吸附至 40% 轻窥、65% 常规工作态或 90% 全幅展开态；拖至 26% 以下或向下快拂超过 520px/s 则平滑关闭。
- 景深背景层缩放（scale 1.0 -> 0.91、translateY 0px -> 12px、borderRadius 0px -> 20px、遮罩不透明度 0 -> 0.34）与抽屉实时拖拽进度 1:1 连续插值联动。
- 关闭抽屉后景深背景层平滑回弹至 scale 1.0，正中随即弹出精致的「重新打开抽屉」胶囊按钮，支持无限次展开/拖拽/吸附/关闭循环。
- 手势解锁的 Web Audio API 音效引擎（默认静音，在参数浮层内开启）纯代码合成轻柔的档位机械滴答、展开/关闭气垫轻响与操作行微音，零外部音频文件。
- 完整遵循 prefers-reduced-motion，将弹簧位移与过冲替换为 120ms 利落不透明度与直接定位过渡。

## 品牌语气
博物馆级瑞士工作室极简美学：锐利建筑留白、精密硬件触感、丝滑阻尼弹簧物理与零界面杂讯。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/spring-bottom-sheet-drawer · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
