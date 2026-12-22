---
name: "模拟胶片测光表应用"
name_en: "Analog Film Exposure Meter App"
colors:
  anodized_body_charcoal: "#111214"
  machined_dial_slate: "#1B1D21"
  engraved_brass_gold: "#D4A853"
  rangefinder_vermilion: "#E04A32"
  silver_halide_white: "#F2F0EA"
  bevel_rule_graphite: "#2A2D33"
typography:
  app_nameplate_engraved_dial_section_titles: { family: "Space Grotesk", weights: [500, 600, 700] }
  scene_descriptions_roll_notes_helper_copy: { family: "Inter", weights: [400, 500, 600] }
  aperture_f_2_8_shutter_1_250_ev_13_0_iso_400_reciprocity_countdown: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "专注单列移动应用人体工学（`max-w-[430px]`），配备 ≥44px 拇指友好大尺寸滚花步进拨盘与底部 3 标签导航栏（`测光表`、`倒易律`、`胶卷日志`）。"
radius: "精密 10px 仪表模块、圆形 SVG 模拟指针表盘与利落 4px 胶片齿孔帧号徽标。"
---

# 模拟胶片测光表应用 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **阳极氧化机身黑** `#111214` — 主哑光黑相机顶盖 PWA 画布
- **机加工拨盘灰** `#1B1D21` — 内凹测光拨盘槽、预设卡片与胶卷记录格
- **雕刻黄铜金** `#D4A853` — 雕刻 EV 刻度线、当前光圈标刻与焦点高光
- **旁轴朱红** `#E04A32` — 中央曝光指针基准线、EV 锁定指示与记录过片快门按钮
- **卤化银白** `#F2F0EA` — 高对比度雕刻快门速度与光圈数值
- **斜角标尺灰** `#2A2D33` — 精密 1px 机加工仪表边框

## 字体排版
- **应用铭牌与雕刻拨盘分区标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **场景描述、胶卷笔记与辅助说明** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **光圈（`f/2.8`）、快门（`1/250`）、`EV 13.0`、`ISO 400`、倒易律倒计时** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：专注单列移动应用人体工学（`max-w-[430px]`），配备 ≥44px 拇指友好大尺寸滚花步进拨盘与底部 3 标签导航栏（`测光表`、`倒易律`、`胶卷日志`）。
- 圆角：精密 10px 仪表模块、圆形 SVG 模拟指针表盘与利落 4px 胶片齿孔帧号徽标。

## 动效语言
- 切换光线场景或步进调节光圈/快门拨盘时，模拟 EV 电流计指针呈现弹簧阻尼偏转
- 将单帧曝光记录写入 36 张胶卷时触发细腻的机械快门释放确认脉冲

## 视觉与图像风格
100% 精密 SVG 旁轴刻度环、模拟 EV 检流计弧形表盘与胶片齿孔装饰图形（零外部图片）。

## 品牌语气
精密黄铜与阳极氧化黑德/日系机械相机工艺——清晰雕刻数字、朱红基准刻度标线、机加工滚花拨盘卡顿定位与细腻触感微反馈。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/analog-film-exposure-meter-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
