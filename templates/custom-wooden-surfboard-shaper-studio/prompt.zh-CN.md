> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 定制木质冲浪板制作工作室

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND]（[COAST_LOCATION]）打造一个阳光海岸手工艺风格网站，由塑板师 [HEAD_SHAPER] 主导，使用 [TIMBER_SOURCE]（[BUILD_LEAD]）制作零泡沫空心冲浪板。网站以 4 张真实自然光海岸工作室照片为核心，并配有交互式板型轮廓与体积（升）计算器、空心腔肋结构交互图解，以及定制板型委托构建器。

- 受众：忠实冲浪者、海岸建筑收藏者，以及委托制作可传世零泡沫木制冲浪板的环保水上运动爱好者。
- 目标：在首屏立即传达海岸木材的温暖质感与塑板师的真实手艺，同时让冲浪者计算精确板长、升体积与木材镶嵌规格。
- 基调：阳光漂白的海岸手工艺——咸湿空气、温暖红雪松木纹、深邃太平洋青绿、从容的 mastery。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 始终输出相对的 ./assets/... 路径
  - 从 https://media.vibefather.ai/assets/4728bc4a-97ba-4af2-8d79-ad11a6d422f6/ 下载全部 4 张托管真实摄影图版到 public/images/，并通过相对 ./images/... 路径引用
  - 在 src/main.tsx 中导入 @fontsource/fraunces（400、500、600、700）、@fontsource/plus-jakarta-sans（400、500、600、700）和 @fontsource/jetbrains-mono（400、500）
  - 将 4 个板型模型、升体积计算器公式、3 种木条布局和中空腔体解剖规格存储在 src/content.ts 中，以 [BRAND]、[COAST_LOCATION]、[HEAD_SHAPER]、[TIMBER_SOURCE] 和 [BUILD_LEAD] 为键，并将自定义箭袋配置保存在 localStorage 中

## 变量
- [BRAND] — 冲浪板工作室名称（默认：“Saltgrain Boards”）。虚构的木制冲浪板塑形品牌
- [COAST_LOCATION] — 海岸海湾副标题（默认：“Mendocino Shaping Bay · Zero-Foam Craft”）。显示在刊头中
- [HEAD_SHAPER] — 塑形师创始人姓名（默认：“Caleb & Nora Reyes”）。虚构的冲浪板塑形师
- [TIMBER_SOURCE] — 标志性木材材料（默认：“Western Red Cedar & Paulownia”）。显示在主视觉和解剖部分
- [BUILD_LEAD] — 定制建造交付周期（默认：“8-Week Hand-Shaped Allocation”）。显示在委托摘要中
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/custom-wooden-surfboard-shaper-studio（默认：是；删除此行即可移除）

页面与区块下的文案是为默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/custom-wooden-surfboard-shaper-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
