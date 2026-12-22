> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 消费电子商店

请严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [STORE_NAME]（[TAGLINE]；客服邮箱：[SUPPORT_EMAIL]）构建一座多品类消费电子商店，主色调采用纯净摄影棚白（#FFFFFF）、石墨机箱灰（#1C1F24）、电光蓝（#2D6BFF）与促销红（#FF3B30）。所有设备均为无真实品牌痕迹的原创工业硬件，横跨五大系列（Core、Air、Studio、Optic、无回声声学 Acoustic），在统一的浅灰摄影棚光影下拍摄，画面中零 Logo、零可读文字。七大 Hash 路由与 window.location.hash 双向同步：(1) #/home — 编辑感硬件陈列首屏，主打旗舰哑光笔记本与智能手机、快捷品类磁贴、特惠聚焦区与高评分精选；(2) #/category — 多品类目录页，配备交互式超大下拉菜单（Mega Menu）及规格筛选器（品类、价格上限、系列名称、屏幕/发声单元尺寸、最低续航小时、外观配色）与「+ 对比」固定按钮；(3) #/product — 完整商品详情页，含棚拍图集、外观色卡、实时联动价格的存储/版本规格选择、加入购物车 + 可选「2 年 Care+ 保障计划」勾选框、结构化参数表与用户评价；(4) #/compare — 并排规格对比表，最多支持 3 款已选设备同屏对比，高亮各项领先参数并附快捷加入购物车按钮；(5) #/deals — 精选特惠页，带红色（#FF3B30）立省标签、剩余库存条与即时套装折扣；(6) #/checkout — 三步模拟结账流程（收货信息 → 配送速度 → 核对并提交演示订单，明确标注不涉及真实付款），提交后自动生成真实可查的订单编号；(7) #/track — 订单物流查询页，预置两个示例单号（「VG-84210」与「VG-91045」）并支持查询任意新提交的模拟订单，展示 4 阶段履约进度条。全站配备随时可唤出的侧滑购物车抽屉，支持数量步进与单品 2 年保障计划开关。全站严禁出现任何日历日期或四位数年份。

- 目标受众：日常消费者、创意工作者、硬件发烧友及电商团队。
- 核心目标：让技术硬件参数对比、规格版本选购、延保加购与模拟结账流程轻松顺畅且值得信赖。
- 视觉调性：精密工业设计感——干净利落，以克制而清晰的视觉语言呈现技术参数。

## 技术栈
- 框架：Vite 6 + React 18 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中引入 @fontsource/space-grotesk (600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (500, 600)。
  - 将全部 5 张生成的无品牌棚拍产品 WebP 图片本地打包至 public/images/ 并在 ASSETS.md 中记录归属。
  - 在 localStorage 中持久化购物车商品、保障计划勾选、对比设备 ID 及已提交的模拟订单；将所有路由与 window.location.hash 双向同步。

## 变量
- [STORE_NAME] — 商店名称（默认值：「电格硬件」）。虚构的消费电子商店名称
- [TAGLINE] — 商店标语（默认值：「精密实用之选，告别品牌溢价。」）。简短的工业设计风主标语
- [SUPPORT_EMAIL] — 客服邮箱（默认值：「support@voltgrid.example」）。符合 RFC-2606 规范的 .example 示例客服邮箱
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/consumer-electronics-store 的小字「Template by VibeFather」署名链接（默认：保留；删除此行即可移除）

「页面与区块」中的文案按上述默认值编写。如果你的变量值不同，请按相同的长度、调性与结构重写所有标题、段落、标签与图片；布局、色彩、字体与动效保持不变。
将所有文案、图片路径与链接集中存放在同一个内容文件（例如 `src/content.ts`）中并按区块索引，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/consumer-electronics-store?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
