> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 手工缝制马缰皮革工坊

请严格按照下方说明构建本网站。将 [VARIABLES] 替换为你自己的内容，其余细节全部保持不变。

## 简介
一款面向 [CITY] 的 [BRAND] 定制实拍马缰皮革马具与传世旅行箱包工坊展示站（核心工艺：「[BENCH_NOTE]」，当前排期：「[QUEUE_BADGE]」）。将 4 幅博物馆级皮具工坊实拍图版与交互式包型轮廓 / 皮革 / 纯黄铜五金配置器、实时皮革养色包浆模拟器以及纯前端专属字母压印定制单构建器有机结合。

- 受众：讲究品味的旅行皮具收藏家、男装/女装传世单品买家、高端定制送礼人士及独立手工皮具工坊。
- 目标：让访客仿佛能嗅到橡木树皮鞣制牛油的醇厚气息、触摸到手工过蜡亚麻马鞍针法的温润质感，同时亲手设计专属定制皮具、预览十年蜜糖色包浆演变，并预约带编号的匠人工位席次。
- 调性：静谧的传统马具匠艺——从容笃定的工艺权威感、温润可触的皮革表面与诚实透明的用料参数。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 务必在 vite.config.ts 中设置 base: './' 与 build.sourcemap: false，确保 dist/index.html 加载相对路径 ./assets/... 的脚本与样式表（绝不使用绝对路径 /assets/...）。
  - 将托管于 https://media.vibefather.ai/assets/8977151d-e1cd-4c95-a6b7-8b52181091df/ 的全部 4 幅实拍图版下载至 public/images/，并通过相对路径 ./images/... 引用。
  - 在 src/main.tsx 中引入 @fontsource/cormorant-garamond (500, 600, 700)、@fontsource/plus-jakarta-sans (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500, 600)。
  - 将专属定制规格（包型轮廓、植鞣皮色、缝线配色、黄铜五金工艺、3 字母盲压印记）干净地持久化至 localStorage，零后端请求。

## 变量
- [BRAND] — 定制皮具工坊名称（默认：「山木马具」）。虚构的传统手工皮具世家
- [BRAND_SLUG] — 小写域名标识（默认：「shanmujiang」）。用于工坊联系邮箱
- [CITY] — 工坊起源城镇/地区（默认：「沃尔索尔与萨默塞特」）。传统皮具工艺发源地
- [BENCH_NOTE] — 核心鞣制与缝制背书（默认：「12 个月橡木皮坑鞣 · 双针亚麻马鞍缝」）。首屏工艺副标题
- [QUEUE_BADGE] — 当前工位定制排期（默认：「第 094 号工位 · 10 周手工缝制排期」）。稀缺匠艺排期徽章
- [CREDIT] — 在页脚保留一个低调的「Template by VibeFather」链接，指向 https://vibefather.ai/t/hand-stitched-bridle-leather-atelier（默认：保留；删除此行即可移除）

下方「页面与区块」中的文案均基于上述默认值撰写。如果你的变量值不同，请相应重写所有标题、段落、标签与图片说明——保持相同篇幅、调性与结构。布局、配色、字体与动效则保持原样不变。
请将所有文案、图片路径与链接集中保存在单个内容文件（例如 `src/content.ts`）中并按区块索引，方便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/hand-stitched-bridle-leather-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
