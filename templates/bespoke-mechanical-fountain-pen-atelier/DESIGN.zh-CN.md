---
name: "定制机械钢笔工坊"
name_en: "Bespoke Mechanical Fountain Pen Atelier"
colors:
  cotton_paper: "#F7F4EE"
  linen_recess: "#ECE6DA"
  urushi_obsidian: "#151412"
  walnut_muted: "#5E564C"
  satin_brass: "#A67C37"
  iron_gall_indigo: "#1E304B"
typography:
  editorial_display_headlines_model_titles: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  body_copy_navigation_configurator_labels: { family: "Plus Jakarta Sans", weights: [400, 500, 600] }
  nib_tolerances_mm_batch_serials_prices: { family: "IBM Plex Mono", weights: [400, 500] }
spacing: "沉稳的建筑专著留白（桌面端 py-20 至 py-28），配利落 1px 暖色细线（#DDD4C5），容器 max-w-6xl。"
radius: "摄影画板与规格表采用 2px–4px 利落编辑圆角，配置器控件采用 6px 圆角。"
---

# 定制机械钢笔工坊 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **棉纸白** `#F7F4EE` — 温润 120gsm 棉纸主画布底色
- **亚麻内凹灰** `#ECE6DA` — 次级内凹托盘与色卡底面
- **生漆曜黑** `#151412` — 核心深漆墨色正文与主标题
- **胡桃暗褐** `#5E564C` — 次级规格说明与工艺随笔文字
- **缎面黄铜** `#A67C37` — 温润素铜高亮强调与激活边框色
- **铁胆靛蓝** `#1E304B` — 主交互 CTA 与标志性墨水强调色

## 字体排版
- **编辑展示大标题与钢笔型号名** — Cormorant Garamond（OFL），字重 500/600/700。请自托管字体文件。
- **正文、导航与配置器标签** — Plus Jakarta Sans（OFL），字重 400/500/600。请自托管字体文件。
- **笔尖公差（mm）、批次编号与价格** — IBM Plex Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：沉稳的建筑专著留白（桌面端 py-20 至 py-28），配利落 1px 暖色细线（#DDD4C5），容器 max-w-6xl。
- 圆角：摄影画板与规格表采用 2px–4px 利落编辑圆角，配置器控件采用 6px 圆角。

## 动效语言
- 摄影画板进入视口时的柔和编辑显影过渡
- HTML5 Canvas 笔尖模拟器上的零延迟 60fps 方向性书法笔迹实时渲染
- 切换笔杆材质时的利落配重与重心条形动画

## 视觉与图像风格
四幅由 VibeFather 使用 Nano Banana 生成的暖日光棚拍实景摄影，本地下载至 public/images/ 并以相对路径 ./images/ 引用。保持摄影构图锐利并尊重原图宽高比。

## 品牌语气
沉静、执着、精密机械感与深厚触感并存——宛如一本典藏级制表与制尖大师技术专著。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/bespoke-mechanical-fountain-pen-atelier · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
