> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 触感 SaaS 落地页

严格按照以下规范构建此网站。请将 [VARIABLES] 替换为你自己的内容，其余设计与结构保持不变。

## 简介
专为面向 [AUDIENCE] 打造的 [PRODUCT_CATEGORY] 产品 [BRAND] 设计的触感物理驱动 SaaS 落地页。访客可在页面内直接把玩可形变的灵动岛导航栏、首屏实时可玩工作流微件、支持拖拽的弹簧物理特性卡片堆、带阻尼刻度感的交互式定价滑块、附带醒目静音开关的可选 Web Audio 界面点击合成音效、深/浅色模式切换、常见问题手风琴以及本地候补名单订阅表单。

- 目标受众：通过响应速度、弹簧物理质感与触感细节评判工程品质、正在评估高工艺软件工具的 [AUDIENCE]。
- 核心目标：让访客在落地页上零门槛亲手感受产品的触感工艺，从而自然转化为抢先体验候补名单订阅或付费方案咨询。
- 语气风格：精准、灵动而克制、富有触感、自信精炼——杜绝空洞的企业官话。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：motion (MIT)、lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 生成静态文件。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中引入 @fontsource/plus-jakarta-sans (500, 600, 700, 800)、@fontsource/inter (400, 500, 600) 和 @fontsource/jetbrains-mono (400, 500)。
  - 配置 Tailwind darkMode: 'class'，并定义瓷白浅色模式（#F9F8F6）与黑曜深色模式（#111214）CSS 变量，默认浅色模式并持久化至 localStorage。
  - 将全部文案、用户评价、工作流预设、定价方案及常见问题统一维护在由模板变量驱动的单个 src/content.ts 模块中。
  - 使用原生 Web Audio API 振荡器与滤波脉冲噪声实现 src/sound.ts（支持 click、tick、pop、chime 四类合成音效），在首次指针交互后惰性解锁，并严格遵循持久化于 localStorage 的全局音效开/关状态。

## 变量
- [BRAND] — 品牌名称（默认值：「触律」）。简短虚构的软件产品名称
- [BRAND_SLUG] — URL 或 CLI 标识符（默认值：「tactiqo」）。用于命令行片段和示例链接的小写 slug
- [PRODUCT_CATEGORY] — 产品品类（默认值：「AI 界面动效与原型工作室」）。概括该 SaaS 核心定位的短语
- [AUDIENCE] — 目标用户群体（默认值：「产品设计师与前端工程团队」）。该工具的核心使用者
- [CITY] — 工作室城市（默认值：「上海 · 静安」）。页脚展示的虚构公司所在地
- [CREDIT] — 在页脚保留小号「Template by VibeFather」链接并指向 https://vibefather.ai/t/tactile-saas-landing-page（默认：yes；删除此行即可移除）

下方「页面与区块」中的文案均基于默认值撰写。若你的变量值不同，请相应重写所有标题、段落、标签与视觉内容，保持相近的字数、语气和结构；布局、色彩、字体与动效则保持规范不变。
请将所有文案、图片路径和链接统一集中存放在一个内容文件中（例如 `src/content.ts`），按区块键名组织，以便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/tactile-saas-landing-page?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
