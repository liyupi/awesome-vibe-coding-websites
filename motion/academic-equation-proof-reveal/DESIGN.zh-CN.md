---
name: "学术定理方程证明揭示动效"
name_en: "Academic Equation Proof Reveal"
rounded: "none"
colors:
  archival_textbook_ivory: "#FCFBF8"
  scholarly_carbon_ink: "#141414"
  theorem_cobalt: "#1E40AF"
  compass_graphite: "#52525B"
  proof_highlight_wash: "#DBEAFE"
  archival_rule_hairline: "#E4E0D5"
  brass_compass_ochre: "#B45309"
typography:
  classic_theorem_frame_theorem_1_4_harmonic_orbit_italic_proof_prose_sidenotes: { family: "EB Garamond", weights: [400, 500, 600, 700] }
  running_folio_micro_caps_controls_popover_floating_capsule_labels: { family: "Inter", weights: [400, 500, 600] }
  parametric_equations_harmonic_vector_readouts_q_e_d_index_code_drawer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全出血 100vw x 100dvh 典藏教科书象牙白（#FCFBF8）舞台，零页面滚动与常驻工具栏。1440x900 桌面端居中约 84% 焦点双栏排布 540px 编号定理证明框与 520px 旋转傅里叶本轮图及页边旁注；390x844 竖屏移动端洁净上下堆叠占约 92% 宽（胶囊上方预留 >= 72px 安全净空）。右下角唯一折叠胶囊距边缘 16px（高度 <= 40px）。"
radius: "编号定理框与 Q.E.D. 证毕方框 2px 利落直角；右下角悬浮胶囊 999px 全胶囊圆角；控制/导出弹层 14px；输入框、预设与色块 8px。"
---

# 学术定理方程证明揭示动效 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **典藏教科书象牙** `#FCFBF8` — 全出血 100dvh 博物馆级书籍纸面舞台，带极细腻棉纸纤维
- **学术炭黑印墨** `#141414` — 经典 EB Garamond 定理主标、数学公式、坐标轴与锐利学术排印
- **定理钴蓝** `#1E40AF` — 几何玫瑰线绘制路径、定理左侧竖线、激活步骤高亮与锐利 Q.E.D. □ 证毕徽章
- **圆规石墨灰** `#52525B` — 虚线本轮投影辅助线、相位角弧标注与斜体页边旁注
- **证明高亮浅蓝** `#DBEAFE` — 柔和半透明钴蓝推导步骤底色与微弱本轮轨道圆盘着色
- **典藏细线灰** `#E4E0D5` — 细腻教科书页边线、坐标刻度线与定理边框
- **黄铜圆规赭** `#B45309` — 实时绘制轨迹的活动矢量臂笔尖焦点与相位节点标示

## 字体排版
- **经典定理框（THEOREM 1.4 · HARMONIC ORBIT）、斜体推导正文与页边旁注** — EB Garamond（OFL），字重 400/500/600/700。请自托管字体文件。
- **运行页眉小号大写、控制弹层与悬浮胶囊标签** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **参数方程、谐波矢量读数、Q.E.D. 索引与代码抽屉** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全出血 100vw x 100dvh 典藏教科书象牙白（#FCFBF8）舞台，零页面滚动与常驻工具栏。1440x900 桌面端居中约 84% 焦点双栏排布 540px 编号定理证明框与 520px 旋转傅里叶本轮图及页边旁注；390x844 竖屏移动端洁净上下堆叠占约 92% 宽（胶囊上方预留 >= 72px 安全净空）。右下角唯一折叠胶囊距边缘 16px（高度 <= 40px）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化高 DPI HTML5 Canvas 2D 典藏数学专著舞台：教科书象牙纸（#FCFBF8）、精密坐标与页边细线、带钴蓝竖线的编号定理卡、反向旋转傅里叶本轮矢量、钴蓝玫瑰线、斜体旁注与 Q.E.D. □ 锁屏。零外部扫描图或校徽。

## 形状与圆角
- 圆角规范：编号定理框与 Q.E.D. 证毕方框 2px 利落直角；右下角悬浮胶囊 999px 全胶囊圆角；控制/导出弹层 14px；输入框、预设与色块 8px。（规范档位：`none`）

## 动效语言
- 严格由流逝秒数 t 驱动的确定性 60fps 7.6 秒无缝循环（456 帧，支持 0.5x–2.0x 变速），经由 renderAcademicFrame(ctx, w, h, t, config) 计算并暴露 window.__vfSeek(t)，保证相量矢量、玫瑰线与 Q.E.D. 100% 数学精确可复现。
- 关键第 0 帧即刻端庄可读（0.00s–1.20s）：t = 0.00s 时编号定理框、方程、旁注、坐标轴、旋转本轮圆环与 58% 定理钴蓝玫瑰线即已清晰呈现。
- 实时傅里叶本轮描迹与推导步骤推进（0.00s–2.60s）：0.00s–2.50s 反向旋转本轮矢量臂精准完成剩余 42% 闭合轨道，同时钴蓝步骤高亮依次推进掠过各推导条款。
- 锐利钴蓝 Q.E.D. □ 证毕锁定与学术静驻（2.50s–5.90s）：t = 2.50s 玫瑰线严密闭合并锁定钴蓝 Q.E.D. □ 横线与方框微震，随后稳持明晰展示。
- 优雅无痕循环归位（5.90s–7.60s）：末段轨迹尾翼柔顺回退至 58% 第 0 帧进度且相量精确归位；遵循 prefers-reduced-motion: reduce 时静停于 t = 2.80s。

## 品牌语气
恒久典藏的数学专著美学——温润教科书象牙纸、端肃炭墨衬线排版、克制定理钴蓝几何精度与零视觉杂音。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/academic-equation-proof-reveal · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
