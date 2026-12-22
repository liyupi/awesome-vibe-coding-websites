> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 定制木制冲浪板制作工作室

请严格按照下方说明构建此网站。仅将 [VARIABLES] 替换为你自己的内容，其余细节全部保持不变。

## 简介
为位于 [COAST_LOCATION] 的 [BRAND] 打造一座沐浴阳光的海岸手作工坊网站，由削板匠人 [HEAD_SHAPER] 主理，甄选 [TIMBER_SOURCE] 打造零泡沫中空木制冲浪板（[BUILD_LEAD]）。整站以 4 幅自然光海岸工坊实拍大片为视觉锚点，并融合交互式「冲浪板轮廓与浮力体积（升）计算器」、中空腔体龙骨解剖互动图以及定制板型预约生成器。

- 目标受众：资深冲浪玩家、海岸建筑与工艺收藏家，以及渴望定制传世零泡沫木制冲浪板的环保浪人。
- 核心目标：在首屏瞬间传递海岸木作的温润质感与匠人本真气质，同时让冲浪者精确测算专属板长、升数体积与拼木嵌条规格。
- 整体调性：日光微晒的海岸匠艺——咸涩海风、温润红雪松木纹、深邃太平洋青碧、从容炉火纯青的手艺。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 vite.config.ts 中设置 base: './' 与 build.sourcemap: false，确保 dist/index.html 始终输出相对路径 ./assets/...
  - 将全部 4 张托管实拍图版从 https://media.vibefather.ai/assets/4728bc4a-97ba-4af2-8d79-ad11a6d422f6/ 下载至 public/images/，并通过相对路径 ./images/... 引用
  - 在 src/main.tsx 中引入 @fontsource/fraunces (400, 500, 600, 700)、@fontsource/plus-jakarta-sans (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500)
  - 在 src/content.ts 中按 [BRAND]、[COAST_LOCATION]、[HEAD_SHAPER]、[TIMBER_SOURCE] 与 [BUILD_LEAD] 组织 4 款经典板型、升数体积计算公式、3 种拼木纹理方案与中空腔体结构规格，并将用户的定制板库配置持久化至 localStorage

## 变量
- [BRAND] — 冲浪板工作室名称（默认：「盐纹木板工坊」）。虚构的木制冲浪板削板品牌
- [COAST_LOCATION] — 海岸港湾副标题（默认：「北岬削板湾 · 零泡沫手作」）。展示于页眉刊头
- [HEAD_SHAPER] — 削板主理人姓名（默认：「林川与苏汐」）。虚构的冲浪板匠人
- [TIMBER_SOURCE] — 招牌精选木材（默认：「西部红雪松与轻质泡桐」）。展示于首屏与结构剖析
- [BUILD_LEAD] — 定制排期周期（默认：「8 周纯手工削板排期」）。展示于定制预约单
- [CREDIT] — 在页脚保留一个轻巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/custom-wooden-surfboard-shaper-studio（默认：是；删除本行即可移除）

下方「页面与区块」中的文案基于默认值编写。如果你的变量值不同，请按相同的长度、调性与结构改写每一处标题、段落、标签与画面说明；布局、配色、字体与动效保持原样。
请将所有文案、图片路径与链接集中存放在单一内容文件中（例如 `src/content.ts`），按区块键值索引，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/custom-wooden-surfboard-shaper-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
