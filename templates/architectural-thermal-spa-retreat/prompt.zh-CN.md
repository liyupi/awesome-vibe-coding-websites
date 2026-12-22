> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 建筑温泉疗养度假村

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
为 [BRAND] 打造的静谧建筑奢华旗舰网站——一座位于 [LOCATION] 的虚构北欧-日式建筑温泉浴场与桧木桑拿圣殿。首屏在极具氛围感的全幅摄影中展开：炭化原木墙体围合着蒸汽氤氲的深色玄武岩温泉池，搭配沉静衬线排版、实时泉温监测条（`41°C 矿物温泉 · 88°C 桧木桑拿 · 7°C 冰浴冷泉`），以及直达「冷热循环仪式规划器」与「浸浴入场预约抽屉」的入口。页面依次呈现：三进汤室建筑巡礼（玄武岩热泉厅、格栅桧木桑拿室、露天冷泉庭院与茶室）、标志性的交互式「温泉循环仪式规划器」（可选仪式节奏——舒缓复元 60m、北欧冷热交替 90m、深暮沉浸 120m，查看精确温度切换、生理反应引导，并运行沉静的交互式阶段倒计时器）、建筑材质档案（烧杉炭化木、哑光火山玄武岩、温泉矿物含量监测）、季度浸浴通票与私密套房卡片——点击呼出侧滑式预约抽屉（可选时段窗口、1–4 位宾客、通票方案、草本茶配搭，持久化存于 localStorage 并即时生成预约凭证编号），最后以静默礼仪常见问题收尾。

- 目标受众：建筑级温泉浴场、奢华康养度假村、精品北欧桑拿馆、日式温泉旅馆及酒店空间建筑师。
- 目标：唤起温润触感、桧木清香蒸汽与大师级建筑静谧气场，将访客自然转化为高意向的温泉浸浴预约。
- 调性：低语般克制、建筑感、自然本源、深度复元——绝无俗套水疗陈词滥调或喧嚣折扣横幅。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 生成静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中引入 @fontsource/cormorant-garamond (400, 500, 600)、@fontsource/dm-sans (400, 500, 600) 以及 @fontsource/jetbrains-mono (400, 500)。
  - 将所有圣殿变量、3 套含阶段时长与温度的冷热循环仪式、4 项建筑材质规格、浸浴通票档位、草本加选项及礼仪 FAQ 统一保存在 src/content.ts 中。
  - 将全部 6 张生成摄影图下载至 public/images/ 并通过 ./images/<file> 相对路径引用。

## 变量
- [BRAND] — 温泉圣殿名称（默认值：「玄岩桧木汤」）。虚构建筑温泉浴场名称
- [LOCATION] — 圣殿所在地（默认值：「胡德河谷 · 太平洋西北岸」）。虚构自然景观地名
- [HERO_HEADLINE] — 首屏主标题（默认值：「由蒸汽、深玄武岩与静水塑形的建筑。」）。静谧凝练的建筑感主标题
- [DAY_PASS_PRICE] — 浸浴通票起始价（默认值：「$95」）。起始浸浴通票价格字符串
- [CONCIERGE_EMAIL] — 礼宾预约邮箱（默认值：「sanctuary@kurocedar.example」）。虚构预约联系邮箱
- [CREDIT] — 在页脚保留一个轻量的「Template by VibeFather」链接指向 https://vibefather.ai/t/architectural-thermal-spa-retreat（默认值：yes；删除此行即可移除）

以下「页面与区块」中的文案基于默认值撰写。若你的变量值不同，请按相同篇幅、语气与结构重写每一处标题、段落、标签和配图描述；布局、色彩、字体与动效保持不变。
请将所有文案、图片路径与链接集中存放在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/architectural-thermal-spa-retreat?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
