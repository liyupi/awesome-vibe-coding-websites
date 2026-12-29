---
name: "弹性标签云多选筛选栏"
name_en: "Spring Tag Cloud Filter Bar"
rounded: "full"
colors:
  pure_crisp_white: "#FFFFFF"
  soft_bento_well: "#F8FAFC"
  cloud_chip_idle: "#F3F4F6"
  crisp_hairline: "#E5E7EB"
  carbon_ink_primary: "#0F172A"
  slate_secondary: "#64748B"
  spring_indigo_accent: "#4F46E5"
  prism_sky_accent: "#0284C7"
  coral_pop_accent: "#E11D48"
  fresh_emerald_dot: "#059669"
typography:
  filter_card_title_chip_labels: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  result_chips_match_any_all_toggle_controls_ui: { family: "Inter", weights: [400, 500, 600] }
  tabular_item_count_badges_collection_tag_tsx_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全屏 100dvh 居中弹性画廊舞台，将一枚清透 Bento 多选筛选卡正中置于充裕 #FFFFFF 洁白留白中。桌面端宽 clamp(540px, 48vw, 660px)，内边距 24px，10 枚弹簧芯片间距 8px、高 36px，底段紧凑结果胶囊托盘内边距 16px；390x844 手机端宽 calc(100vw - 24px)、触控 >=40px 且 0px 水平溢出；右下角控制胶囊固定于 16px 边距（bottom-4 right-4）。"
radius: "24px 外层 Bento 筛选卡配 1px #E5E7EB 细框与柔和高雅阴影；16px 嵌入式结果预览托盘；9999px 全圆角分类芯片、计数徽标、分段开关、重置胶囊、结果胶囊与角落控制胶囊。"
---

# 弹性标签云多选筛选栏 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **纯净洁白画布** `#FFFFFF` — 默认 100dvh 均匀纯色画廊舞台画布与悬浮卡片底面
- **柔和 Bento 凹槽** `#F8FAFC` — 下方实时筛选结果托盘与 Match Any/All 分段轨道底色
- **云灰未选芯片** `#F3F4F6` — 未选中分类标签底色与柔和计数徽标底槽
- **利落细框灰** `#E5E7EB` — 1px Bento 卡片边框、分隔细线与未选标签描边
- **炭黑主墨** `#0F172A` — 卡片主标题、激活态 All 芯片底色、激活匹配模式文字与主文案（对比度 >16:1）
- **岩灰次级色** `#64748B` — 条目计数说明、未激活模式文案与默认计数数字（对比度 >4.7:1）
- **弹簧靛蓝强调** `#4F46E5` — 动效、设计系统与令牌标签的标志性激活填充色（配白字对比度 >7:1）
- **棱镜晴空蓝** `#0284C7` — 玻璃、3D 着色器与 CLI 工具标签的激活填充色
- **珊瑚跃动红** `#E11D48` — 音频、字体排版与 Bento 标签的激活填充色
- **鲜活翡翠绿点** `#059669` — 实时匹配数脉冲圆点与激活状态指示强调

## 字体排版
- **筛选卡片标题与标签芯片文案** — Plus Jakarta Sans（OFL），字重 500/600/700。请自托管字体文件。
- **结果胶囊、Match Any/All 开关与 Controls 界面** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **等宽条目计数徽标、集合标识与 TSX 代码** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全屏 100dvh 居中弹性画廊舞台，将一枚清透 Bento 多选筛选卡正中置于充裕 #FFFFFF 洁白留白中。桌面端宽 clamp(540px, 48vw, 660px)，内边距 24px，10 枚弹簧芯片间距 8px、高 36px，底段紧凑结果胶囊托盘内边距 16px；390x844 手机端宽 calc(100vw - 24px)、触控 >=40px 且 0px 水平溢出；右下角控制胶囊固定于 16px 边距（bottom-4 right-4）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码触感 CSS 芯片、实时等宽计数徽标、语义分类色点与 Lucide 矢量图标——零外部图片、音频文件或 CDN 链接。

## 形状与圆角
- 圆角规范：24px 外层 Bento 筛选卡配 1px #E5E7EB 细框与柔和高雅阴影；16px 嵌入式结果预览托盘；9999px 全圆角分类芯片、计数徽标、分段开关、重置胶囊、结果胶囊与角落控制胶囊。（规范档位：`full`）

## 动效语言
- 弹簧芯片选中回弹：点击 10 枚分类芯片任意一枚触发 320ms 物理弹簧过冲（scale 0.92 -> 1.06 -> 1.0，cubic-bezier(0.34, 1.56, 0.64, 1)），伴随柔和上扬或下沉 Web Audio 气泡轻响。
- 滑动 Match Any / Match All 胶囊：240ms 弹簧缓动水平滑块在分段轨道内顺滑切换。
- 实时结果胶囊渐现：筛选更新时匹配结果胶囊以 180ms ease-out 柔和缩放淡入，保持卡片高度沉稳顺滑。
- 减弱动态兼容：遵循 prefers-reduced-motion: reduce，标签回弹与滑块直接平滑落位，零过冲弹跳。

## 品牌语气
洁白 Bento 清透秩序、轻快物理弹簧触感、明快平衡的分类色点与克制精良的软件工艺。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/spring-tag-cloud-filter-bar · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
