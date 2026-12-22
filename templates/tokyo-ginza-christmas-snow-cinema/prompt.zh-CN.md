> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 东京银座圣诞飘雪影院

严格按照以下说明构建本网站。将 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
构建一座极致典雅、宛如珠宝盒般的 **Three.js 3D 东京银座香槟金圣诞灯饰与飘雪影院工作室**（「[AVENUE_NAME]」），在建筑立面展示来自 [SENDER_NAME] 的节日巨幕标语「[BILLBOARD_GREETING]」，并附纪念明信片寄语「[POSTCARD_NOTE]」。配色精准捕捉东京丸之内/银座冬夜标志性的极简雅致（`#060912` 清冽东京冬夜底色、`#101726` 建筑黑曜石毛玻璃 HUD、`#F6D78B` 标志性香槟金灯树 LED、`#FFECC4` 暖光玻璃精品橱窗、`#F472B6` 樱冬玫瑰备用灯色、`#93C5FD` 蓝宝石水晶备用灯色与清冽冰面反光、`#F5F8FC` 轻盈积雪白），划分 24+ 个模块化 TypeScript 文件：(1) **对称香槟金灯饰林荫大道** — 16 棵枝干舒展的程序化 3D 冬日榉树分列润泽石板大道两侧，每棵树都缠绕密集实例化的璀璨**香槟金灯饰 LED**（1,800+ 实例随柔缓波浪节奏有机闪烁！），支持实时切换 `香槟金`（默认！）、`樱冬玫瑰` 与 `蓝宝石水晶`；(2) **现代玻璃精品旗舰店、斑马线与流动街景** — 利落的现代主义玻璃与石灰岩精品大楼配程序化暖光展示橱窗、动态贴图渲染 `[BILLBOARD_GREETING]` 的宏伟发光建筑巨幕、覆着薄雪并倒映金色灯影的东京白色斑马线、8 辆平稳滑行的深色豪华轿车/出租车（配清亮前灯与绯红 LED 尾灯）、手持半透明雨伞漫步的冬日行人，以及 900+ 枚晶莹漂浮的焦外光斑雪花；(3) **5 个静谧电影机位与自动 20 秒导演巡片** — `大道香槟金主镜头`（对称金色光影隧道！）、`撑伞漫步第一视角`、`斑马线低角度倒影`、`玻璃旗舰店轨道平推` 与 `银座高空摇臂`；(4) **极简建筑风控制与个性化定制（`#gift=`）** — 切换 3 套灯饰配色，微调 `降雪量`、`焦外光晕`、`街景节奏`，并可实时定制 `[BILLBOARD_GREETING]` / `[SENDER_NAME]` / `[POSTCARD_NOTE]` 生成 `#gift=` 分享链接；(5) **程序化日式冬日 City-Pop 电钢琴与风铃音频 + 20 秒 60fps `.webm` 影片与极简东京明信片 PNG 导出**！

- 目标受众：美学影像爱好者、设计师、亚洲与全球节日受众，以及追求极简摩登冬日仪式感的赠礼者。
- 核心目标：即刻呈现「十二月飘雪夜漫步东京丸之内」的沉浸魔力——对称绵延的香槟金灯树长廊、湿润地面倒影与梦幻冬日 Rhodes 和弦。
- 风格基调：日式极简冬日奢华：微光闪烁的香槟金、纯粹的建筑玻璃质感、静谧湿润的地面倒影与温暖的夜间浪漫。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 生成静态文件。无后端、无服务端代码、无外部 API。
- 配置与架构要求：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`，并将 `three` 拆分为独立的 vendor chunk。
  - 在 `src/main.tsx` 中本地打包纯拉丁字体 `@fontsource/cormorant-garamond`（500、600、700）、`@fontsource/plus-jakarta-sans`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500）。
  - 设计 24+ 个模块化 TypeScript 文件，分布于 `src/ginza/`（`illuminationTrees.ts` 16 棵带枝杈 3D 榉树缠绕 1,800+ 实例化香槟金/玫瑰/蓝宝石 LED 及波浪闪烁；`glassFlagships.ts` 极简玻璃精品旗舰建筑、程序化奢华橱窗及实时 `[BILLBOARD_GREETING]` 发光巨幕；`boulevardAndCrosswalk.ts` 高反射湿润石板大道、锐利白色全向斑马线、发光长椅与街头雕塑；`streetLife.ts` 流畅滑行的轿车/出租车与贯穿尾灯 + 撑伞漫步的行人 + 900+ 发光雪花与焦外光球；`ginzaEngine.ts` Three.js 控制器，含 `pixelRatio <= 1.5`、OrbitControls、5 个电影机位与 20 秒自动导演巡片）、`src/audio/`（`tokyoRhodesAudio.ts` 程序化 Web Audio 醇美 Rhodes 大七和弦冬日进行、水晶钟声、轻柔雪落环境音与清脆交互风铃，并接驳 `MediaStreamDestination`）、`src/store/`（`ginzaStore.ts` 含 `#gift=` 编解码）、`src/exporters/`（`exportGinzaFilm.ts` 支持 20 秒 60fps 影院级 WebM 与 2x 杂志风东京明信片 PNG）以及 `src/components/`（`GinzaHeader.tsx`、`GinzaViewport.tsx`、`IlluminationDock.tsx`、`BillboardGiftDrawer.tsx`、`ExportModal.tsx`）。
  - 打开即呈现「大道香槟金主镜头」，视线笔直延伸进对称璀璨的香槟金 LED 灯树长廊，前景涵盖湿润发光的斑马线、流线轿车与闪耀的 `[BILLBOARD_GREETING]`。
  - 当 WebGL2 不可用时提供精美的 Canvas2D 东京灯饰插画降级方案，保证零控制台报错、零日历年份与零 `<a href='./'>` 链接。
  - 在 Playwright 中针对 1440x900、1920x1080、390x844 移动端及 `prefers-reduced-motion` 全面测试全部 5 个机位、3 套灯饰配色、自定义巨幕文案、`#gift=` 分享链接及导出弹窗。

## 变量
- [AVENUE_NAME] — 东京大道标题（默认值：「银座光影通」）。虚构的东京冬日灯饰大道名称
- [BILLBOARD_GREETING] — 建筑巨幕标语（默认值：「圣诞快乐 · 由美」）。沿 3D 大道呈现的发光奢华巨幕标语
- [SENDER_NAME] — 明信片落款（默认值：「晴人」）。印在极简东京冬日明信片上的署名
- [POSTCARD_NOTE] — 冬日祝福寄语（默认值：「愿香槟灯火与静谧落雪，照亮你的整个冬日。」）。印在导出的纪念明信片上
- [CREDIT] — 在页脚保留一个小号「Template by VibeFather」链接指向 https://vibefather.ai/t/tokyo-ginza-christmas-snow-cinema（默认值：yes；删除此行可移除）

「页面与区块」中的文案基于默认值撰写。如果你的变量值不同，请按相同篇幅、基调与结构重写所有标题、段落、标签与画面内容；布局、配色、字体与动效保持不变。
将所有文案、图片路径与链接集中存放在同一个内容文件（例如 `src/content.ts`）中并按区块索引，方便日后在不改动组件代码的前提下替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/tokyo-ginza-christmas-snow-cinema?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
