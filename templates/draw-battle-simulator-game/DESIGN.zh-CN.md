---
name: "绘画对战模拟器游戏"
name_en: "Draw Battle Simulator Game"
colors:
  sunny_meadow: "#8BC34A"
  daybreak_sky: "#BEE3F8"
  crimson_team: "#FF5A5F"
  cobalt_team: "#3A86FF"
  toybox_cream: "#FFFDF7"
  ink_charcoal: "#1F2937"
typography:
  game_title_victory_banners: { family: "Fredoka", weights: [600, 700] }
  unit_tooltips_controls: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  unit_counts_coins_speed: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "紧凑明快的顶部指挥栏，居于视口核心的通栏带框草甸战斗画布，以及底部极具触感的 10 兵种 + 地形画笔选择坞（在 390px 移动端优雅换行排布）。"
radius: "草甸舞台与谜题卡片采用 14px 圆角配 2px 粗黑卡通描边；「开战」「慢动作」「追踪镜头」与「重播」按钮采用全胶囊圆角。"
---

# 绘画对战模拟器游戏 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **阳光草甸** `#8BC34A` — 玩具箱草地主战场底色
- **破晓晴空** `#BEE3F8` — 页面背景、顶部地平线云朵与手绘河流色
- **绯红阵营** `#FF5A5F` — 左侧军团战袍、兵力计数与阵营旗帜色
- **钴蓝阵营** `#3A86FF` — 右侧军团战袍、兵力计数与阵营旗帜色
- **玩具箱奶油白** `#FFFDF7` — 清晰 HUD 顶栏、兵种调色坞与关卡抽屉背景
- **炭黑描边** `#1F2937` — 粗犷卡通边框、排版文字与实体投影色

## 字体排版
- **游戏标题与胜利横幅** — Fredoka（OFL），字重 600/700。请自托管字体文件。
- **兵种提示与界面控件** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **兵力统计、金币与倍速读数** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：紧凑明快的顶部指挥栏，居于视口核心的通栏带框草甸战斗画布，以及底部极具触感的 10 兵种 + 地形画笔选择坞（在 390px 移动端优雅换行排布）。
- 圆角：草甸舞台与谜题卡片采用 14px 圆角配 2px 粗黑卡通描边；「开战」「慢动作」「追踪镜头」与「重播」按钮采用全胶囊圆角。

## 动效语言
- 首帧即上演生动的卡通兵团冲锋混战，伴随蹦跳行军步态、抛物线箭雨、弹跳巫师法球以及单位退场时的欢庆纸屑爆发。
- 手指或鼠标滑过草甸时呈现流畅的线条草图预览轨迹，精确标示玩具士兵即将生成的位置。
- 追踪战况镜头平滑缩放并平移聚焦至最激烈的前线交锋中心。
- 在 prefers-reduced-motion 下柔和放慢动画速度并关闭镜头抖动，同时保留完整可玩性。

## 视觉与图像风格
100% 纯代码绘制的 HTML5 Canvas 2D 阳光草甸地形（起伏山丘、蜿蜒河流、蓬松卡通松树林）、10 款风格鲜明的玩具兵原型、弹跳法球、投石巨岩与绚丽纸屑粒子。

## 品牌语气
阳光明朗、轻快弹跳、木质玩具箱般的奇趣氛围——节日彩屑爆裂与俏皮生动的兵种剪影。

---
灵感来源：Draw-to-Deploy Cartoon Battle Sandbox（作者 @nealagarwal） — https://neal.fun/
— VibeFather 原创提示词 · https://vibefather.ai/t/draw-battle-simulator-game · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
