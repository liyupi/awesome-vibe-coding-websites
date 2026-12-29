---
name: "交互式 API 密钥保险库行"
name_en: "Interactive API Key Vault Row"
rounded: "full"
colors:
  deep_terminal_charcoal: "#080B10"
  obsidian_vault_surface: "#0E131B"
  recessed_cipher_well: "#090D14"
  machined_graphite_border: "#1E2836"
  crisp_terminal_ink: "#F1F5F9"
  muted_telemetry_slate: "#8B98AD"
  emerald_confirm_glow: "#10B981"
  amber_rotation_guard: "#F59E0B"
typography:
  credential_title_scope_labels_confirmation_copy_controls_ui: { family: "Inter", weights: [400, 500, 600] }
  masked_revealed_api_token_key_revision_counter_telemetry_stats_tsx_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全屏 100dvh 居中弹性画廊舞台，居中呈现一枚开发者 API 凭据卡片于充裕的 #080B10 炭黑留白之中。桌面端宽 clamp(500px, 44vw, 620px)，内边距 22px–24px，垂直区块间距 16px，操作键热区 >=40px；390x844 手机端宽 calc(100vw - 24px)、0px 水平溢出；右下角控制胶囊固定于 16px 边距（bottom-4 right-4）。"
radius: "黑曜石卡片外壳 20px 圆角配 1px 精工边线与顶部微弱内高光；等宽密文槽与内联轮换确认托盘 12px 圆角；状态 LED 胶囊、翡翠绿复制确认胶囊、权限范围芯片与右下角控制胶囊均为 9999px 全圆角。"
---

# 交互式 API 密钥保险库行 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **深邃终端炭黑** `#080B10` — 默认 100dvh 均匀纯色画廊舞台画布
- **黑曜石保险库** `#0E131B` — 居中开发者凭据卡片外壳与角落控制胶囊
- **凹嵌密文槽** `#090D14` — 内嵌等宽 API 密钥读数槽与权限计数角标
- **精工石墨边线** `#1E2836` — 1px 卡片外框、内嵌槽描边与分隔细线
- **清冽终端白墨** `#F1F5F9` — 凭据标题、解密明文字符与主控制文案（对比度 >15:1）
- **沉静遥测灰蓝** `#8B98AD` — 眉标、密钥前缀弱调、相对用量遥测与未激活芯片（对比度 >5.8:1）
- **翡翠确认微光** `#10B981` — 在线状态 LED、动态复制确认胶囊、激活权限指示灯与轮换反馈
- **琥珀轮换警戒** `#F59E0B` — 两步轮换确认条边框、提醒图标与确认操作高亮

## 字体排版
- **凭据标题、权限标签、确认文案与 Controls 界面** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **掩码/明文 API 密钥、版本号计数、遥测读数与 TSX 代码** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全屏 100dvh 居中弹性画廊舞台，居中呈现一枚开发者 API 凭据卡片于充裕的 #080B10 炭黑留白之中。桌面端宽 clamp(500px, 44vw, 620px)，内边距 22px–24px，垂直区块间距 16px，操作键热区 >=40px；390x844 手机端宽 calc(100vw - 24px)、0px 水平溢出；右下角控制胶囊固定于 16px 边距（bottom-4 right-4）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码终端保险库界面，搭配利落 Lucide 矢量图标、精密 CSS 细描边与微弱内凹高光——零外部图片或 CDN 资源。

## 形状与圆角
- 圆角规范：黑曜石卡片外壳 20px 圆角配 1px 精工边线与顶部微弱内高光；等宽密文槽与内联轮换确认托盘 12px 圆角；状态 LED 胶囊、翡翠绿复制确认胶囊、权限范围芯片与右下角控制胶囊均为 9999px 全圆角。（规范档位：`full`）

## 动效语言
- 字符乱码显隐与轮换：360ms–420ms 自左向右等宽字符级联解密，平稳锁定至明文或新生成密钥且零水平抖动。
- 复制确认变身：200ms 弹簧过渡将复制按钮变形为 #10B981 翡翠绿确认胶囊并伴随 Check 图标入场与柔和微光环。
- 权限芯片切换：140ms 触感按压回弹（scale 0.97）同步点亮翡翠绿 LED 光晕并更新权限计数。
- 两步轮换确认展开：220ms cubic-bezier(0.22, 1, 0.36, 1) 琥珀色内联确认条过渡，在卡片原轮廓内平滑替换轮换触发按钮。
- 减弱动态兼容：遵循 prefers-reduced-motion: reduce，字符乱码与弹簧变形清爽即时完成且无持续脉冲。

## 品牌语气
精密终端工艺、克制暗色安全极简主义、触感等宽清晰度与零视觉杂讯。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/interactive-api-key-vault-row · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
