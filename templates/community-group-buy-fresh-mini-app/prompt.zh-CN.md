> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 社区生鲜拼团与自提小程序

严格按照以下规范构建该网站。将所有 [VARIABLES] 替换为你自己的内容，其余结构、视觉与交互规范保持不变。

## 简介
一款面向虚构邻里农场生鲜合作社 [BRAND] 的充满活力的移动优先社区拼团与生鲜自提小程序。整体采用温暖人文、色调富有表现力的视觉风格，以鲜活果园绿与阳光柑橘橙点缀纯净白卡：在移动端（<= 640px）全出血边缘贴合呈现，在桌面端（>= 641px）则置于利落中性的建筑感移动展示舞台内，并配有实时场景控制面板。

- 目标受众：本地农场合作社、社区生鲜自提点、精品食材店，以及正在打造社区团购移动应用的创业者与产品团队。
- 核心目标：通过清晰的自提站点切换、实时限时闪购倒计时、透明的成团批发价进度条、满额免配送费购物篮进度条与快捷核销取货码，让邻里生鲜拼团轻松高效。
- 语气与气质：温暖、邻里亲切、鲜活、富有朝气且值得信赖——将阳光农夫市集的生机感与现代移动电商的利落秩序融为一体。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/bricolage-grotesque (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 在 Vite 中配置 base: './' 与 build.sourcemap: false，确保静态 CDN 部署下资源均以相对路径洁净加载。
  - 在 src/main.tsx 中直接引入自托管字体包 @fontsource/bricolage-grotesque (500, 600, 700)、@fontsource/plus-jakarta-sans (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500, 600)，零外部 CDN 请求。
  - 将所有可编辑合作社文案、自提站点列表、农产商品目录、拼团进度状态、免配送门槛、取货码信息与桌面场景预设集中存放在 src/content.ts。
  - 以清洗后的 [BRAND] slug 为键，将当前自提点、购物篮数量、已参与拼团、已解锁批发阶梯与核销取货状态持久化至 localStorage，并提供一键重置示例功能。
  - 实现轻量级 Web Audio API 声音模块（src/lib/sound.ts），仅在用户首次指针交互后初始化，纯代码合成轻快入篮气泡音、愉悦双音成团解锁提示音与温和的取货扫码确认音，受顶栏显眼静音开关控制。
  - 将底部 4 个导航标签与 Hash 路由（#/、#/groups、#/basket、#/pickup）双向同步，确保直接访问路由与点击切换始终保持一致。

## 变量
- [BRAND] — 生鲜合作社品牌名（默认：「鲜邻市集」）。虚构邻里农场直供拼团合作社名称
- [TAGLINE] — 简短副标题（默认：「社区农场鲜箱、邻里拼团批发价与家门口自提」）。展示在桌面端场景面板中的单行简介
- [STATION_NAME] — 默认自提站点（默认：「柳庭花园生鲜柜 · 300 米」）。虚构社区自提点名称与步行距离
- [CAPTAIN_NAME] — 站点团长姓名（默认：「林舒仪」）。展示在自提站点与取货卡上的虚构社区团长姓名
- [PICKUP_CODE] — 自提取货核销码（默认：「HL-6049」）。用于确定性生成 SVG 取货二维码的字母数字核销码
- [CREDIT] — 在页脚保留小字号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/community-group-buy-fresh-mini-app（默认保留；删除本行即可移除）

以下「页面与区块」中的示例文案均按默认值编写。若你更换了变量值，请同步改写每一处标题、段落、标签与配图说明，保持相近字数、语气与结构；布局、配色、字体与动效规范保持不变。
请将全部文案、图片路径与链接集中维护在同一内容文件（如 `src/content.ts`）中并按区块索引，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/community-group-buy-fresh-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
