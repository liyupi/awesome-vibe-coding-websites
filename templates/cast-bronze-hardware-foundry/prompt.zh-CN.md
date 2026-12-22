> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 砂型铸造青铜五金工坊

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
为 [BRAND] 打造的雕塑感铸造工坊旗舰网站——一家位于 [FOUNDRY_CITY] 的虚构建筑砂型铸造硅青铜五金品牌。首屏在侧逆自然光建筑画幅中展开，以固定在哑光浅色洞石与橡木枢轴门上的竖槽深油擦铸青铜整体门拉手（./images/hero-cast-bronze-pull.webp）为视觉锚点，左侧留白柔和的石灰石空间承托 Fraunces 衬线展示标题、C65500 硅青铜合金参数，以及直达「25 年活性包浆工坊」与「建筑师样本盒抽屉」的主操作按钮。页面依次呈现：标志性的交互式 25 年活性包浆演化时间轴与五金选型器（拖动 0–25 年活性氧化滑块，选择五金款式「1200mm 枢轴门拉手 / 配重插芯执手 / 竖槽橱柜拉杆」，挑选活性包浆「抛光硅青铜 / 油擦深褐 / 海岸铜绿 / 原生白铜」，并切换门体基材「哑光洞石 / 炭化橡木 / 浅色灰泥」，同时实时观赏交互式 SVG 建筑门立面与 25 年包浆色相迁移预览，联动更新青铜表面色调、实心铸重 kg、离门净距 mm、铸造排期周数与工程单价，并支持保存至以 localStorage 持久化的侧滑「工程规格活页夹抽屉」）、三幅铸造工艺与落地建筑专著画卷（1,080°C 熔融青铜坩埚浇铸、五块活性包浆色谱样板、美术馆洞石与青铜扶手）、湿砂造型与手工錾修工作台区块（./images/sand-cast-levers-bench.webp 与 ./images/bronze-cabinet-hardware.webp）及 4 阶段铸造流程，最后以建筑师样本盒与工程规格申请区收束。

- 目标受众：建筑五金铸造工坊、定制金属加工商、住宅与美术馆建筑师以及高端室内选材顾问。
- 目标：传递实心砂型铸造的材质分量、活性包浆的真实生命力与建筑工程表的严密精度，将选材建筑师高效转化为已配置五金规格夹与包浆样本盒申请。
- 调性：雕塑感、矿物沉稳、触感真实、建筑级精确——欧洲青铜铸造工坊与美术馆专著的融合。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 生成静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中引入 @fontsource/fraunces (400, 500, 600)、@fontsource/dm-sans (400, 500, 600) 以及 @fontsource/jetbrains-mono (400, 500)。
  - 将所有品牌变量、3 款附精确毫米尺寸的五金造型、4 种带 0/5/15/25 年十六进制氧化关键帧的活性青铜包浆、3 种门体基材、3 项落地建筑委托项目以及 4 个铸造工序阶段统一收纳在 src/content.ts 中。
  - 将全部 6 张生成摄影图下载至 public/images/ 并通过 ./images/<file> 相对路径引用。

## 变量
- [BRAND] — 青铜铸造工坊名称（默认值：「雾铸青铜工坊」）。虚构建筑砂型铸造青铜工坊名称
- [FOUNDRY_CITY] — 铸造工坊所在地（默认值：「安特卫普 & 维罗纳」）。虚构欧洲青铜铸造工坊城市
- [HERO_HEADLINE] — 首屏主标题（默认值：「实心砂铸青铜，铭刻每一次手掌轻拂。」）。富有触感的建筑感主标题
- [PULL_BASE] — 执手套装起始价（默认值：「€640」）。配重插芯执手或门拉手的工程起始单价
- [FOUNDRY_EMAIL] — 工程规格联系邮箱（默认值：「spec@fonderiebrume.example」）。虚构铸造工坊询盘邮箱
- [CREDIT] — 在页脚保留一个轻量的「Template by VibeFather」链接指向 https://vibefather.ai/t/cast-bronze-hardware-foundry（默认值：yes；删除此行即可移除）

以下「页面与区块」中的文案基于默认值撰写。若你的变量值不同，请按相同篇幅、语气与结构重写每一处标题、段落、标签和配图描述；布局、色彩、字体与动效保持不变。
请将所有文案、图片路径与链接集中存放在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/cast-bronze-hardware-foundry?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
