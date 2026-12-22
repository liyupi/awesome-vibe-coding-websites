> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 定制钛合金砾石公路车车架制造商

请严格按照下方说明构建此网站。将所有 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
面向 [CITY] 的定制钛合金砾石公路车车架制造商 [BRAND]（“[TUBE_SPEC]”、“[QUEUE_BADGE]”）打造的实拍照片级专属展示网站。将 4 幅航空级金属工艺工作室与高山实地摄影作品，与交互式正交车架几何 CAD SVG、定制表面处理/套件重量配置器及 localStorage 焊架排期预约抽屉融为一体。

- 受众：耐力砾石骑手、超长距离 Bikepacking 探险者、工业设计藏家与手工定制车架工坊。
- 目标：将手工焊接钛合金粗犷不锈的永恒质感，与真实精密的车架几何 CAD 实验室融合，让骑手在预约焊架工位前精准调校个人贴合度、胎宽间隙、表面阳极氧化工艺与整车重量。
- 调性：航空工业手作工艺——拉丝哑光钛金属的冷峻清澈、刀锋般精准的技术几何参数表，以及高山耐力骑行的浪漫情怀。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 务必在 vite.config.ts 中设置 base: './' 与 build.sourcemap: false，确保 dist/index.html 通过相对路径 ./assets/... 加载脚本与样式表（绝不使用绝对路径 /assets/...）。
  - 将全部 4 幅托管实拍图版从 https://media.vibefather.ai/assets/0b493a57-7aca-4f44-a51f-1334a8590a51/ 下载至 public/images/，并通过相对路径 ./images/... 引用。
  - 在 src/main.tsx 中引入 @fontsource/space-grotesk (500, 600, 700)、@fontsource/inter (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500, 600)。
  - 将骑手的自定义车架几何参数、阳极氧化表面涂装选择与装配预约数据清晰持久化至 localStorage，零后端调用。

## 变量
- [BRAND] — 钛合金车架制造商名称（默认：“瓦尔基里钛架工坊”）。虚构的定制钛合金自行车品牌
- [BRAND_SLUG] — 小写域名标识（默认：“valkyrieti”）。用于工坊联系邮箱
- [CITY] — 车架工坊城市（默认：“成都 · 丽江”）。制造工坊所在地区
- [TUBE_SPEC] — 核心钛合金牌号与焊接佐证（默认：“无缝 3Al-2.5V 钛管 · 双道氩气保护 TIG 焊”）。首屏工程副标题
- [QUEUE_BADGE] — 当前焊架排期工位（默认：“焊架排期 #088 · 12 周充氩精焊队列”）。不含日历年份的稀缺工位徽章
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/custom-titanium-gravel-bike-framebuilder 的小型 “Template by VibeFather” 链接（默认：yes；删除此行可移除）

下方「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请相应重写所有标题、段落、标签与配图，保持相同篇幅、语气与结构。布局、配色、字体与动效保持如下规范。
请将所有文案、图片路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，便于后续替换内容而无需修改组件。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/custom-titanium-gravel-bike-framebuilder?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
