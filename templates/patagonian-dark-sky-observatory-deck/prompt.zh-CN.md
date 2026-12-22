> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 巴塔哥尼亚暗夜天文台路演演示

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容全部保留。

## 简介
为 [BRAND] 打造的 10 页 16:9 实景摄影交互式网页路演演示文稿（“[LATITUDE]”、“[RAISE_TARGET]”、“[SITE_NOTE]”）。融汇 4 幅真实质感的巴塔哥尼亚天文台与生态野奢木屋摄影大片，集键盘/方向键翻页、实时交互式 Canvas 南半球视宁度与光污染模拟器、建筑悬挑阁楼平面 SVG 以及动态季节 ADR / IRR 酒店收益建模器于一体。

- 受众：文旅地产投资机构、奢华生态旅行合作伙伴、天文台赞助人及建筑开发评审委员会。
- 目标：呈献一份美术馆级的 16:9 投资与品牌路演演示文稿，有力论证 Bortle 1 级暗夜星空旅居为何能实现超高平均每日房价（ADR）与全年科研驻留声望。
- 调性：南半球星辉下的建筑静谧——曜石黑夜色对比、温润壁炉原木克制感与精密天文星图美学。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 配置要求：
  - 在 vite.config.ts 中始终设置 base: './' 与 build.sourcemap: false，确保 dist/index.html 通过相对路径 ./assets/... 加载脚本与样式表（绝不使用绝对路径 /assets/...）。
  - 从 https://media.vibefather.ai/assets/fe383c71-40c4-4e80-9dee-bea935e1536b/ 下载全部 4 张托管实景摄影图版至 public/images/，并通过相对路径 ./images/... 引用。
  - 在 src/main.tsx 中导入 @fontsource/cormorant-garamond (500, 600, 700)、@fontsource/inter (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500, 600)。
  - 在 1440x900 桌面端构建严格锁定 16:9 比例且零纵向裁切的演示视口，支持左右方向键、Space、Home/End、幻灯片总览网格（'G'）、演讲者备注开关（'N'），并在 390x844 移动端呈现清爽可纵向滑动的幻灯片堆叠布局。

## 变量
- [BRAND] — 暗夜天文台野奢酒店名（默认值：「南纬 48° 星穹」）。虚构的巴塔哥尼亚观星秘境
- [BRAND_SLUG] — 小写域名标识（默认值：「australis48」）。用于路演联系邮箱
- [LATITUDE] — 天文坐标与暗夜等级（默认值：「南纬 48° 14′ · 1,340m 安第斯高原 · Bortle 1 级」）。封面坐标遥测行
- [RAISE_TARGET] — 融资目标标签（默认值：「文旅开发 SPV · 1,800 万美元」）。投资路演顶栏徽章
- [SITE_NOTE] — 核心气候与客房指标（默认值：「全年 304 个晴夜 · 14 座悬挑观星阁」）。关键资产数据
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/patagonian-dark-sky-observatory-deck 的小号「Template by VibeFather」署名链接（默认：是；删除此行即可移除）

「页面与区块」中的文案均按上述默认值编写。如果你替换了变量值，请同步改写每一处标题、段落、标签与画面文案，并保持相近的字数、语气与结构；布局、配色、字体与动效规范保持不变。
请将全部文案、图片路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块分键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/patagonian-dark-sky-observatory-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
