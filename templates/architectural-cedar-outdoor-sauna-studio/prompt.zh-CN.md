> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 建筑风格雪松户外桑拿工作室

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余一切保持不变。

## 简介
为 [CITY] 的 [BRAND] 打造一个定制化的实景照片建筑户外雪松桑拿与冷水浸泡工作室网站（'[TIMBER_NOTE]'、'[QUEUE_BADGE]'）。将 4 张静谧的雾林建筑摄影与一个交互式小屋占地／加热器配置器 SVG、一个 Web Audio 冷热对比疗程计时器，以及一个 localStorage 木作分配抽屉搭配在一起。

- 受众：注重设计的房主、景观建筑师、精品度假村开发商，以及北欧-日式热疗养生爱好者。
- 目标：唤起温暖桧木蒸汽与冰冷苔石般的静谧感，同时为潜在买家提供一个轻松流畅的建筑小屋配置器，包含透明的预制尺寸、电气／木炉规格以及安装后价格。
- 基调：北欧-日式建筑式的静谧——温暖的浅色雪松、炭化木材的对比、清晰的正交榫接平面图，以及不慌不忙的热疗仪式感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/cormorant-garamond（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对的 ./assets/... 脚本和样式表（绝不要使用绝对的 /assets/...）。
  - 从 https://media.vibefather.ai/assets/fd966017-b9af-4964-86dd-5c82e50a1988/ 下载全部 4 张托管的真实建筑桑拿摄影图版到 public/images/，并通过相对的 ./images/... 路径引用。
  - 在 src/main.tsx 中导入 @fontsource/cormorant-garamond（500、600、700）、@fontsource/plus-jakarta-sans（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 使用 Web Audio API 原生合成平静的铜制颂钵谐波过渡提示音，并将保存的小屋配置干净地持久化到 localStorage 中。

## 变量
- [BRAND] — 建筑雪松桑拿工作室名称（默认："Kumo & Cedar"）。虚构的建筑户外桑拿房
- [BRAND_SLUG] — 小写域名标识（默认："kumoandcedar"）。用于工作室咨询邮件
- [CITY] — 工坊来源地区（默认："Vancouver & Kyoto"）。木作工作室所在地区
- [TIMBER_NOTE] — 核心木材与榫卯规格（默认："Knot-Free Hinoki & Shou Sugi Ban · Mortise Joinery"）。主视觉建筑标语
- [QUEUE_BADGE] — 当前木作生产队列（默认："Millwork Slot #042 · 8-Week Prefab Build"）。不含年份的稀缺建造状态
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/architectural-cedar-outdoor-sauna-studio（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/architectural-cedar-outdoor-sauna-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
