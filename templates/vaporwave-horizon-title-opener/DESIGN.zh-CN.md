---
name: "蒸汽波地平线片头标题动效"
name_en: "Vaporwave Horizon Title Opener"
rounded: "none"
colors:
  dusk_indigo_void: "#110826"
  deep_twilight_plum: "#240D48"
  radiant_tangerine_sun: "#FF9E2C"
  electric_sunset_magenta: "#FF2AA4"
  laser_horizon_cyan: "#22E4FF"
  iridescent_chrome_ice: "#F4FAFF"
  ultraviolet_grid_mist: "#6B21A8"
  neon_mint_confirm: "#34D399"
typography:
  hero_iridescent_beveled_chrome_display_title_midnight_signal: { family: "Orbitron", weights: [700, 800, 900] }
  electric_tracked_subtitle_presets_capsule_labels: { family: "Space Grotesk", weights: [500, 600, 700] }
  broadcast_signal_callsign_timecode_code_drawer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全出血 100vw x 100dvh 暮靛紫（#110826）舞台，零页面滚动与常驻工具栏。1440x900 桌面端地平线落于 57% 高度，340px 条纹落日与透视激光网格铺展，42%–54% 居中悬浮 78px–92px 镀铬主标；390x844 竖屏移动端地平线位于 62% 高度配双行叠排镀铬主标（>= 42px，胶囊上方预留 >= 72px 安全净空）。右下角唯一折叠胶囊距边缘 16px（高度 <= 40px）。"
radius: "激光地平线几何与低多边形线框山峦 0px 锐角；落日圆盘与右下角悬浮胶囊 999px 全圆角；控制/导出弹层 14px；输入框与配色色块 8px。"
---

# 蒸汽波地平线片头标题动效 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暮靛紫虚空** `#110826` — 全出血 100dvh 暮色天穹顶点底色，平滑过渡至紫罗兰地平雾霭
- **暮色深梅紫** `#240D48` — 中天大气渐变、低多边形线框山峦填充与镀铬字深色地平反射带
- **炽热蜜橘落日** `#FF9E2C` — 落日圆盘上半部炽热辉光与镀铬字下斜角暖金反光
- **电光日落品红** `#FF2AA4` — 落日下半部条纹渐层、透视激光网格主线与地平线辉光
- **激光地平线青** `#22E4FF` — 次级线框山脊描边、宽字距副标辉光、镀铬字上方天空反光与激活控件高亮
- **虹彩镀铬冰白** `#F4FAFF` — 镜面镀铬主标高光脊线、四角镜面星芒与锐利内描边斜角
- **紫外网格薄雾** `#6B21A8` — 柔和地平线氛围雾霭，将无限透视网格自然融入远景天际
- **霓虹薄荷确认绿** `#34D399` — 精致广播锁定指示点与代码抽屉复制成功勾选确认色

## 字体排版
- **核心虹彩斜角镀铬展示主标（MIDNIGHT SIGNAL）** — Orbitron（OFL），字重 700/800/900。请自托管字体文件。
- **电光青宽字距副标、预设与胶囊标签** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **广播信号呼号、时间码与代码抽屉** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全出血 100vw x 100dvh 暮靛紫（#110826）舞台，零页面滚动与常驻工具栏。1440x900 桌面端地平线落于 57% 高度，340px 条纹落日与透视激光网格铺展，42%–54% 居中悬浮 78px–92px 镀铬主标；390x844 竖屏移动端地平线位于 62% 高度配双行叠排镀铬主标（>= 42px，胶囊上方预留 >= 72px 安全净空）。右下角唯一折叠胶囊距边缘 16px（高度 <= 40px）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化高 DPI HTML5 Canvas 2D 暮靛紫（#110826）蒸汽波地平线片头：星空、青边线框山脊、条纹橘红品红落日、滚动透视霓虹网格、斜角镀铬主标与旋转四角星芒。零外部照片、车辆或商标。

## 形状与圆角
- 圆角规范：激光地平线几何与低多边形线框山峦 0px 锐角；落日圆盘与右下角悬浮胶囊 999px 全圆角；控制/导出弹层 14px；输入框与配色色块 8px。（规范档位：`none`）

## 动效语言
- 严格由流逝秒数 t 驱动的确定性 60fps 7.2 秒无缝循环（432 帧，支持 0.5x–2.0x 变速），经由 renderVaporwaveFrame(ctx, w, h, t, config) 计算并暴露 window.__vfSeek(t)，保证网格、落日与星芒 100% 可复现。
- 关键第 0 帧即刻全火力点亮（0.00s–1.00s）：t = 0.00s 时透视霓虹网格即已顺滑奔涌，条纹落日闪耀，MIDNIGHT SIGNAL 镀铬主标与星芒锐利呈现。
- 无限透视霓虹网格滚动：真实透视 Z 投影（y = horizonY + cameraH / z）绘制 18 条放射激光线与 16 条横向景深条，7.2s 循环精确前进 12 格并带中央落日倒影泛光。
- 条纹落日与线框地平线呼吸：下半部水平镂空条朝底部渐宽并以整数周期顺滑下移，地平线品红光晕轻柔起伏。
- 虹彩镀铬扫光与镜面星芒：对角高光每循环扫过主标两次（t = 1.6s / 5.2s）并点亮 5 枚旋转四角星芒，辅以 3.5% 细腻扫描线；遵循 prefers-reduced-motion: reduce 时静停于 t = 1.60s。

## 品牌语气
经典模拟复古未来主义影院质感——深邃暮靛紫夜空、电光品红与激光青透视几何、炽热蜜橘落日余晖以及镜面级闪耀虹彩镀铬字体。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/vaporwave-horizon-title-opener · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
