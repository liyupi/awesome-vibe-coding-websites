> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 电子会员集章卡与积分钱包小程序

严格按照以下规范构建该网站。将所有 [VARIABLES] 替换为你自己的内容，其余结构、视觉与交互规范保持不变。

## 简介
一款面向虚构精品咖啡与手作零售联盟 [BRAND] 的高触感移动优先会员集章卡与权益钱包小程序。整体采用纹理奶油棉纸卡片美学，点缀森林祖母绿与温润黄铜印章：在移动端（<= 640px）全屏边缘贴合呈现，在桌面端（>= 641px）则置于利落中性的建筑感移动展示舞台内，并配有实时场景控制面板。

- 目标受众：独立咖啡烘焙馆、手作面包房、多门店社区零售联盟，以及正在构建零售会员集章小程序的移动产品团队。
- 核心目标：通过拟真橡胶印章落墨物理动效、清晰会员等级进度环、便捷撕票式权益核销与高对比度柜台扫码通行证，将日常到店消费转化为充满愉悦感的实体卡片仪式。
- 语气与气质：温润、邻里感、富有触感、匠心质朴且脚踏实地——仿佛在橡木咖啡吧台边递过一张刚盖好墨印的厚磅凸版印章卡。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 在 Vite 中配置 base: './' 与 build.sourcemap: false，确保所有静态资源通过相对路径可靠加载。
  - 在 src/main.tsx 中直接引入自托管字体包 @fontsource/fraunces (500, 600, 700)、@fontsource/dm-sans (400, 500, 600, 700) 与 @fontsource/ibm-plex-mono (400, 500, 600)，零外部 CDN 样式表请求。
  - 将所有可编辑联盟文案、门店名称、印章图案配置、权益目录、等级规则、初始消费账本与桌面场景预设集中存放在 src/content.ts。
  - 以清洗后的 [BRAND] 键名将印章进度、积分余额、已兑换礼券、满卡次数与到店账本持久化至 localStorage，并支持一键重置示例。
  - 编写 Web Audio API 声音模块（src/lib/sound.ts），仅在用户首次指针交互后初始化，纯代码合成柔和的阻尼橡胶印章闷响、温润黄铜泛音、清脆纸券撕裂声与柜台扫码轻提示音，并受顶栏显眼音效开关控制。
  - 将底部 4 个导航标签与 Hash 路由（#/、#/rewards、#/pass、#/ledger）双向同步，确保直接打开路由与点击切换始终一致。

## 变量
- [BRAND] — 联盟或咖啡品牌名称（默认：「邻里印记」）。虚构精品咖啡联盟或手作零售会员计划名称
- [TAGLINE] — 简短副标题（默认：「棉纸触感集章卡与社区手作会员钱包」）。展示在桌面端场景面板中的简明副标题
- [MEMBER_NAME] — 会员展示姓名（默认：「陈叙白」）。印制在集章卡与会员条码通行证上的虚构会员姓名
- [MEMBER_ID] — 会员通行证编号（默认：「KDR-4829-07」）。用于确定性生成 SVG 会员条形码与卡面编码的字母数字编号
- [HOME_SHOP] — 常去社区门店（默认：「雪松烘焙工坊 · 枫林巷」）。展示在集章卡顶部的虚构咖啡馆或面包房门店名
- [CREDIT] — 在页脚保留小字号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/digital-loyalty-stamp-wallet-mini-app（默认保留；删除本行即可移除）

以下「页面与区块」中的示例文案均按默认值编写。若你更换了变量值，请同步改写每一处标题、段落、标签与配图说明，保持相近字数、语气与结构；布局、配色、字体与动效规范保持不变。
请将全部文案、图片路径与链接集中维护在同一内容文件（如 `src/content.ts`）中并按区块索引，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/digital-loyalty-stamp-wallet-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
