> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 手工原豆巧克力工坊

请严格按照下方说明构建此网站。将所有 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
面向 [CITY] 的单一产地原豆（Bean-to-Bar）可可烘焙与手工巧克力工坊 [BRAND]（“[CRAFT_NOTE]”、“[HARVEST_BADGE]”）打造的实拍级官网展示。将 4 幅质感醇厚的棚拍摄影作品，与交互式 4 产地可可风土雷达 SVG、实时烘焙与花岗岩石磨精炼百分比实验室以及前端自定义 4 片品鉴礼盒搭配器融为一体。

- 受众：精品美食鉴赏家、精品咖啡与葡萄酒藏家、高端企业礼赠买家及独立烹饪工坊。
- 目标：将单一产地可可提升至特级园葡萄酒般的感官高度——让访客细探微批次风土风味、调校烘焙与石磨精炼化学曲线，并亲手搭配专属 4 片装品鉴礼盒。
- 调性：感官美食编辑风——深邃黑曜石光泽、温暖赤陶可可壳触感、不疾不徐的植物风土好奇心与透明直采溯源。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 务必在 vite.config.ts 中设置 base: './' 与 build.sourcemap: false，确保 dist/index.html 通过相对路径 ./assets/... 加载脚本与样式表（绝不使用绝对路径 /assets/...）。
  - 将全部 4 幅托管实拍图版从 https://media.vibefather.ai/assets/946dd550-2f07-459b-ad88-386c106dbbe8/ 下载至 public/images/，并通过相对路径 ./images/... 引用。
  - 在 src/main.tsx 中引入 @fontsource/cormorant-garamond (500, 600, 700)、@fontsource/plus-jakarta-sans (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500, 600)。
  - 将用户的自定义 4 片品鉴礼盒选择与风味偏好清晰持久化至 localStorage，零后端请求。

## 变量
- [BRAND] — 原豆可可烘焙工坊名（默认：“曦境可可工坊”）。虚构的单一产地巧克力制作品牌名
- [BRAND_SLUG] — 小写域名标识（默认：“solisandcacao”）。用于工坊联系邮箱
- [CITY] — 工坊所在城市（默认：“波特兰 · 里斯本”）。手工烘焙工坊所在地
- [CRAFT_NOTE] — 核心原料与研磨佐证（默认：“仅含可可与未精制蔗糖 · 68 小时花岗岩石磨精炼”）。首屏工艺副标题
- [HARVEST_BADGE] — 当季微批次收获徽章（默认：“微批次 #14 · 小批量产地直采”）。不含日历年份的稀缺发行徽章
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/artisanal-bean-to-bar-cacao-roastery 的小型 “Template by VibeFather” 链接（默认：yes；删除此行可移除）

下方「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请相应重写所有标题、段落、标签与配图，保持相同篇幅、语气与结构。布局、配色、字体与动效保持如下规范。
请将所有文案、图片路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，便于后续替换内容而无需修改组件。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/artisanal-bean-to-bar-cacao-roastery?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
