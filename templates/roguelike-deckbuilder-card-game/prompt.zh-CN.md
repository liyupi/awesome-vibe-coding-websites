> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# Roguelike 卡牌构筑游戏

严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
打造一款完整的策略向 Roguelike 卡牌构筑网页游戏《[BRAND]》，由 [STUDIO_NAME] 出品，主角 [HERO_NAME] 是一名攀登风暴肆虐浮空群岛 [WORLD_NAME] 的灯塔守望者。首屏直接进入正在进行的回合制战斗——绝不呈现空洞的标题菜单——画面即时展示 [HERO_NAME] 的生命值、格挡、能量、遗物以及 5 张扇形展开的手牌，迎战风暴孕育的敌人，并清晰标注敌人意图徽章与精确的实时伤害预览（自动计入力量、虚弱、易伤以及涨潮/落潮加成）。内置完整体系：60 张纯代码绘制插画的原创卡牌（均含强化 + 版本）、20 件可收集遗物、3 个逐级递增的章节与分支节点地图（普通战、精英战、提灯商店、泊锚休整、风暴奇遇，以及在战斗中途翻转涨潮/落潮规则的潮汐首领）、战后三选一卡牌奖励、牌组/图鉴检视器、远征结算页、种子每日攀登、快捷键操作（1–5 打出对应手牌、E 结束回合）以及完整的 localStorage 存档持久化。

- 受众：策略卡牌玩家、Roguelike 爱好者以及寻求富有深度的响应式浏览器构筑游戏的网页游戏创作者。
- 目标：在第一帧就将访客带入畅快淋漓的战术出牌体验，以清晰直观的意图预告、利落的手牌动效，以及跨越 60 张卡牌与 20 件遗物的真正策略深度留住玩家。
- 气质：风暴灯火映照的航海奇幻氛围——历经风霜的黄铜提灯、海玻璃般的清透质感与锐利的战术精度。

## 技术栈
- 框架：Vite 6 + React 18 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC)、@fontsource/cinzel (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中引入 @fontsource/cinzel（600、700）、@fontsource/inter（400、500、600）与 @fontsource/jetbrains-mono（400、500、600）。
  - 在 src/game/catalog.ts 中编写全部 60 张原创航海卡牌（每张均含基础版与强化 + 版数值、派系：提灯 / 潮汐 / 船壳 / 风暴、稀有度、费用与代码绘制 SVG 徽章图案）及 20 件遗物。
  - 在 src/game/engine.ts 中编写确定性种子伪随机数生成器（PRNG）、三章节分支地图生成器、带精确伤害预览计算的回合制战斗引擎、首领战中途潮汐规则翻转机制、状态效果（格挡、炽焰/力量、浸透/易伤、迷雾/虚弱、灼烧、护佑）、商店/休整/奇遇处理器以及 localStorage 存档逻辑。
  - 在 src/components/NauticalArt.tsx 中绘制原创 SVG 插画，涵盖灯塔守望者、风暴敌人/首领、浮空岛背景与卡牌徽章。

## 变量
- [BRAND] — 游戏名称（默认值：「灯塔尖碑」）。虚构的 Roguelike 卡牌构筑游戏标题
- [HERO_NAME] — 主角名称（默认值：「守灯人米拉」）。可操控的灯塔守望者姓名
- [WORLD_NAME] — 群岛名称（默认值：「碎星浮空群岛」）。风暴肆虐的浮空岛链名称
- [STUDIO_NAME] — 工作室署名（默认值：「雾笛互动」）。虚构独立游戏工作室署名
- [CREDIT] — 在页脚保留一小行「Template by VibeFather」链接，指向 https://vibefather.ai/t/roguelike-deckbuilder-card-game（默认：保留；删除此行即可移除）

下方「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请按相同的篇幅、语气与结构重写每一条标题、段落、标签和图像描述；布局、色彩、字体与动效保持不变。
请将所有文案、图片路径与链接集中保存在同一个内容文件（例如 `src/content.ts`）中并按区块索引，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/roguelike-deckbuilder-card-game?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
