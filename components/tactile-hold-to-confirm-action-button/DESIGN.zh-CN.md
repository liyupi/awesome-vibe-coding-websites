---
name: "触感长按确认动作按钮组件"
name_en: "Tactile Hold-to-Confirm Action Button"
rounded: "full"
colors:
  matte_studio_charcoal: "#0D0F13"
  anodized_chassis_slate: "#151820"
  recessed_track_obsidian: "#0B0D11"
  machined_pill_graphite: "#1C2029"
  titanium_hairline_border: "#2A303C"
  tungsten_snow_ink: "#F4F6FA"
  machined_steel_muted: "#8B93A6"
  signal_vermilion_purge: "#F97316"
  vault_telemetry_cyan: "#38BDF8"
  lock_in_confirm_emerald: "#10B981"
typography:
  primary_hold_button_action_label_confirmation_morph_copy: { family: "Space Grotesk", weights: [500, 600, 700] }
  preset_switcher_tabs_undo_action_controls_popover_labels: { family: "Inter", weights: [400, 500, 600] }
  target_resource_identifiers_live_hold_percentage_keycap_badge_tsx_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全视口 100dvh 居中弹性布局摄影棚舞台，在均一纯色 #0D0F13 上将单一精密触感操作确认集群严格居中并保留充裕炭黑留白。1440x900 桌面端集群宽 432px（max-w-[432px]）、内边距 20px，含 40px 三档预设栏、28px 单行遥测条与 64px 通栏长按胶囊（总高约 206px）。390x844 移动端在 calc(100vw - 24px) 内自适应缩放，触控目标 >=44px 且 0px 横向溢出。右下角舞台控件距边 16px（bottom-4 right-4）。"
radius: "精密倒角集群外壳 24px，分段预设轨道与滑块 9999px，长按确认胶囊与撤销按钮 9999px，内嵌 SPACE 键帽 6px，右下角舞台控件胶囊 9999px，Controls 浮层 16px，Code 抽屉左侧 14px。"
---

# 触感长按确认动作按钮组件 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **哑光摄影棚炭黑** `#0D0F13` — 满屏 100dvh 均一纯色摄影棚画布底色，零渐变或纹样干扰
- **阳极氧化机壳板岩灰** `#151820` — 紧凑精密操作确认集群外壳底面，配细微顶部镜面高光边
- **凹槽轨道曜石黑** `#0B0D11` — 分段式预设切换器凹槽底轨与内嵌按键提示徽章底色
- **数控胶囊石墨灰** `#1C2029` — 静止态长按确认胶囊按钮主底面与精密倒角边框
- **钛金细线描边** `#2A303C` — 集群外壳、胶囊外缘与右下角舞台控件条的 1px 结构描边
- **钨白高对比主字** `#F4F6FA` — 高对比度按钮主文案、当前激活预设文字与确认态状态文本
- **精钢次级灰** `#8B93A6` — 目标资源遥测元数据、未选中预设标签与键盘提示微文案
- **警戒朱砂橙** `#F97316` — 「清除缓存」预设的环形进度圈、定向光带前沿与高危状态灯主色
- **金库遥测青蓝** `#38BDF8` — 「金库划转」预设的环形进度圈、定向扫描填充与活跃状态点主色
- **锁止确认翠绿** `#10B981` — 确认变形锁定态外环、对勾徽标、「发布版本」主色与锁止验证辉光

## 字体排版
- **长按主按钮操作标签与确认锁定态文案** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **预设切换标签、撤销按钮与 Controls 浮层选项** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **目标资源标识、实时长按百分比、键盘键帽徽章与 TSX 代码** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全视口 100dvh 居中弹性布局摄影棚舞台，在均一纯色 #0D0F13 上将单一精密触感操作确认集群严格居中并保留充裕炭黑留白。1440x900 桌面端集群宽 432px（max-w-[432px]）、内边距 20px，含 40px 三档预设栏、28px 单行遥测条与 64px 通栏长按胶囊（总高约 206px）。390x844 移动端在 calc(100vw - 24px) 内自适应缩放，触控目标 >=44px 且 0px 横向溢出。右下角舞台控件距边 16px（bottom-4 right-4）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 代码精密渲染的数控硬件级 UI 几何、锐利自定义内联 SVG 环形进度圈与动态确认对勾、精细顶部镜面高光阴影及 Lucide 矢量图标（零照片、零第三方商标、零外部网络资源）。

## 形状与圆角
- 圆角规范：精密倒角集群外壳 24px，分段预设轨道与滑块 9999px，长按确认胶囊与撤销按钮 9999px，内嵌 SPACE 键帽 6px，右下角舞台控件胶囊 9999px，Controls 浮层 16px，Code 抽屉左侧 14px。（规范档位：`full`）

## 动效语言
- 滑动分段预设指示胶囊：在「清除缓存」「金库划转」「发布版本」间切换时，数控滑块 220ms cubic-bezier(0.22, 1, 0.36, 1) 平移并同步切换目标信息与主色。
- 双通道 60fps 长按进度推进：指针或空格键长按同步驱动 36px SVG 环形进度圈与内部定向扫描填充（配 1.5px 亮光前沿）从 0% 平滑推进至 100%。
- 微震张力曲线：65%–100% 长按区间渐进叠加克制高频微震（水平振幅最高 +/-1.6px），满格瞬间干脆锁止并伴随 0.985 -> 1.015 -> 1.0 机械顿挫。
- 阻尼弹性回退：未满 100% 松手时环形与扫描进度在约 260ms ease-out 内丝滑回缩归零。
- 确认态变形与撤销重置：100% 锁定后图标变形为动态 SVG 对勾、触发环形脉冲光闪，进入「已确认 · 快照已清除」锁定态并显现行内「撤销」按钮。
- 手势门控 Web Audio 张力与锁止音效：随长按进度递增的柔和滤波谐波嗡鸣，满格落定为清脆双段机械锁扣与协和轻音，遵循静音与 prefers-reduced-motion。

## 品牌语气
精密数控暗黑工业美学——触感扎实、克制利落、高对比度且富有机械确认快感。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/tactile-hold-to-confirm-action-button · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
