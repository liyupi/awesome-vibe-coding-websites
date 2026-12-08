> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 手工古典吉他制琴师

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND]（[WORKSHOP_LOC]）打造一个丰富的实景照片定制古典吉他制琴工艺展示页，由制琴大师 [MASTER_LUTHIER] 制作 [SIGNATURE_BUILD]（[QUEUE_WAIT]）。将 4 张极具戏剧性的制琴工坊照片与交互式音木与扇梁配置器、可演奏的 Web Audio 6 弦尼龙和声合成器，以及工作台委托单相结合。

- 受众：音乐会古典吉他演奏者、音乐学院表演者、收藏家，以及定制原声工艺爱好者。
- 目标：通过真实的工坊摄影传达数百年原声制琴的敬意，同时让音乐家能在浏览器中直接指定音木、查看内部梁架几何结构，并试听拨弦的温暖音色。
- 基调：传家宝式的西班牙制琴专著——温暖的虫胶光泽、雕刻乌木的克制、亲密的原声临场感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/cormorant-garamond（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不要使用绝对路径 /assets/...）。
  - 从 https://media.vibefather.ai/assets/55549e91-2cbf-4a91-963d-dd87b8fb4f2a/ 下载全部 4 张托管真实摄影图版到 public/images/，并通过相对路径 ./images/... 引用。
  - 在 src/main.tsx 中导入 @fontsource/cormorant-garamond（500、600、700）、@fontsource/plus-jakarta-sans（400、500、600、700）和 @fontsource/jetbrains-mono（400、500）。
  - 完全使用 Web Audio API 合成逼真的温暖尼龙弦吉他拨弦声（空弦 E2-A2-D3-G3-B3-E4 + 琶音预览按钮）（滤波 Karplus-Strong 或多谐波阻尼包络），其滤波器截止频率和衰减会根据用户选择的音板木材（Spruce 明亮清晰 vs Western Red Cedar 温暖圆润）和音梁结构做出细微响应。

## 变量
- [BRAND] — 制琴工坊名称（默认：“Taller Valen”）。虚构的定制吉他工坊名称
- [WORKSHOP_LOC] — 工坊所在地与年产量（默认：“Solitary Timber Bench · 10 Guitars / Yr”）。显示在报头
- [MASTER_LUTHIER] — 制琴大师姓名（默认：“Tomas Valen”）。虚构的制琴大师
- [SIGNATURE_BUILD] — 旗舰音木规格（默认：“Hand-Shellac Val di Fiemme Spruce · 7-Fan”）。主视觉工艺规格
- [QUEUE_WAIT] — 定制排队交付周期（默认：“18-Month Bench Waitlist”）。显示在配额表上
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/handcrafted-classical-guitar-luthier（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/handcrafted-classical-guitar-luthier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
