> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 精品酒店概念提案演示文稿

请严格按照下方说明构建此网站。仅将 [VARIABLES] 替换为你自己的内容，其余细节全部保持不变。

## 简介
为 [HOSPITALITY_GROUP] 打造的虚构地中海海岸石灰岩秘境精品酒店 [PROPERTY_NAME]（坐落于 [DESTINATION]，规模为 [KEY_COUNT]）构建一套 12 页 16:9 暖阳地中海风格概念提案与酒店投资可行性演示文稿。色彩以原生石灰岩灰泥（#F5F0E6）、手工赤陶（#B55A3C）、深柏树影（#1F2722）、海岸板岩泳池蓝（#3A5F6B）与拉丝橄榄黄铜细线（#C9BFA9）为基调，搭配 Fraunces + DM Sans + JetBrains Mono 酒店建筑专著排版体系。将四幅无文字 Nano Banana 酒店摄影大片（./images/hotel-cover-limestone-courtyard.webp、./images/hotel-terracotta-suite-interior.webp、./images/hotel-rooftop-dining-terrace.webp、./images/hotel-tactile-finishes-board.webp）融入 12 页呼吸感十足的 16:9 幻灯片：(01) 概念专著封面（./images/hotel-cover-limestone-courtyard.webp 搭配左侧静谧石灰岩留白，框定 [PROPERTY_NAME]、[DESTINATION]、[KEY_COUNT] 与 [TARGET_CAPITAL]）；(02) 酒店投资论点与供给稀缺的海岸设计市场；(03) 场地总平面与建筑抵达动线（SVG 庭院 + 镜面水池平面图）；(04) 客房套房谱系与房型配比（./images/hotel-terracotta-suite-interior.webp —— 16 间 48m2 庭院套房、12 间 64m2 海景露台套房、6 栋 110m2 私人泡池别墅）；(05) 餐饮与屋顶露台运营规划（./images/hotel-rooftop-dining-terrace.webp —— 柴火海岸厨房、日落开胃酒吧、高毛利餐饮收益捕捉）；(06) 触感材质与室内饰面色板（./images/hotel-tactile-finishes-board.webp —— 石灰灰泥、手工赤陶砖、比利时亚麻、橄榄木、未上漆原铜）；(07) 康养、热泉浴场与慢生活体验日程；(08) 招牌交互页 —— 房型配比、入住率与 ADR RevPAR 收益模型器（可切换季节情景：保守 / 稳定基准 / 海岸旺季，并拖动日均房价 €380–€720、年均入住率 58%–86% 与单间夜餐饮消费 €85–€220 滑块，实时联动更新 SVG 12 个月季节性 RevPAR 曲线、稳定期年营收 €、经营毛利率 GOP % 以及预计现金回报率 %）；(09) 开发资本开支与 [TARGET_CAPITAL] 资金用途；(10) 分阶段修缮与筹开路线图（收购 → 修缮 → 试营业 → 稳定运营年，零公历年份）；(11) 运营管理团队、建筑师与主厨合作伙伴；(12) 投资人数据室与酒店开发部联系窗口（[INVESTOR_EMAIL]），配一键打印 PDF 按钮。完整演说操控体验：方向键/Space/Home/End 快捷键、触控滑动、底部赤陶进度轨、G 总览网格、N 演讲备注 + 实时计时器、F 全屏以及洁净的 @media print 16:9 横版 PDF 导出。

- 目标受众：酒店地产开发商、精品酒店创始人、室内建筑设计事务所与房地产股权投资伙伴。
- 核心目标：将令人心驰神往的地中海建筑摄影与交互式 ADR/RevPAR 收益测算模型融为一体，助推酒店投资人在演示现场拍板决策。
- 整体调性：暖阳轻抚、富有触感、从容笃定、财务娴熟——建筑旅行杂志美学邂逅严谨酒店承销逻辑。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中引入 @fontsource/fraunces (400, 500, 600)、@fontsource/dm-sans (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 将全部 4 幅生成的地中海酒店摄影图片下载至 public/images/，并通过 ./images/<file> 引用。
  - 将全部 12 页幻灯片文案、房型配比、RevPAR 财务测算公式与演讲者备注集中在 src/content.ts 中。
  - 配置专用 @media print 打印样式表，隐藏界面外壳并将全部 12 页 16:9 幻灯片以每页一幅横版洁净输出。

## 变量
- [PROPERTY_NAME] — 精品酒店名称（默认：「静屿别院」）。虚构的地中海精品酒店名称
- [DESTINATION] — 海岸目的地（默认：「北岬静湾 · 梅诺卡」）。虚构的海岸海岛或山崖目的地
- [KEY_COUNT] — 客房数量与规模（默认：「34 间套房与海岸别墅」）。精炼酒店规模摘要
- [TARGET_CAPITAL] — 股权或项目预算（默认：「€14.5M 股权与古建修缮预算」）。首屏项目预算核心数字
- [INVESTOR_EMAIL] — 开发部联系邮箱（默认：「partners@casacalma.example」）。虚构的酒店投资联系邮箱
- [CREDIT] — 在页脚保留一个轻巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/boutique-hotel-concept-proposal-deck（默认：是；删除本行即可移除）

下方「页面与区块」中的文案基于默认值编写。如果你的变量值不同，请按相同的长度、调性与结构改写每一处标题、段落、标签与画面说明；布局、配色、字体与动效保持原样。
请将所有文案、图片路径与链接集中存放在单一内容文件中（例如 `src/content.ts`），按区块键值索引，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/boutique-hotel-concept-proposal-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
