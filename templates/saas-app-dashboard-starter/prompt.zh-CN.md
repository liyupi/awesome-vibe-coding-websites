> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# SaaS 应用仪表盘起步模板

严格按照以下说明构建此网站。请将 [VARIABLES] 替换为您自己的值；其余部分保持不变。

## 简介
为面向 [AUDIENCE]、聚焦 [FOCUS] 的虚构分析应用 [BRAND] 构建完整的已登录产品界面。首次打开即刻呈现 [WORKSPACE] 数据充实的概览工作台，并在同一个连贯的本地应用中完整支持客户账户管理、数据集成、系统设置、模拟登录认证与新工作区引导流程。

- 目标受众：[AUDIENCE]；演示工作区所有者为 [OWNER]。
- 核心目标：让每一个可见控件都真实可用——浏览示例分析图表、操作数据表格、管理工作区，并走通所有本地账户流程。首屏打开即处于可投入工作的就绪态，且所有外部服务调用均封装在单一强类型本地适配器中便于日后替换。
- 语气风格：清晰、精准且沉稳自信。采用凝练的产品级简体中文文案、在服务边界处保持诚实的演示说明并使用具象的虚构记录；杜绝空洞营销最高级。

## 技术栈
- 框架：Vite + React + TypeScript
- 样式：原生 CSS（Vanilla CSS）
- 依赖库：react 与 react-dom (MIT)、vite 与 @vitejs/plugin-react (MIT)、typescript (Apache-2.0)、lucide-react (ISC)、@fontsource/manrope 字体文件 (OFL-1.1)、@fontsource/inter 字体文件 (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 生成静态文件。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 使用 Vite + React + TypeScript、原生 CSS、`lucide-react`、`@fontsource/manrope` 与 `@fontsource/inter`。图表通过原创内联 SVG 手写实现，路由基于 `location.hash`；无需引入任何图表、认证或支付 SDK。
  - 配置 Vite `base: './'`、生产压缩、`sourcemap: false`、输出目录 `dist/`。提供 `npm run build` 与 `npm run dev`。文档标题设为 [BRAND]，并在本地生成原创几何 SVG 站点图标。
  - 将所有可见字符串、变量默认值、种子记录、图表数组、套餐定义与集成定义集中在 `src/content.ts` 中。当变量变更时，同步连贯地改写全部对应文案与虚构记录。由 [BRAND] 推导 `brandSlug`（若为中文品牌名则提供对应英文/拼音 slug），用于存储命名空间、`.test` 演示邮箱域名与下载文件名。切勿将模板标题硬编码进产品 UI。
  - 将全部模拟服务调用与持久化逻辑集中封装在 `src/localAdapter.ts`：`loadState`、`saveState`、`signIn`、`signUp`、`requestPasswordReset`、`createWorkspace`、`inviteMember`、`updateMemberRole`、`removeMember`、`connectIntegration`、`disconnectIntegration`、`createApiKey`、`revokeApiKey`、`changePlan` 与 `makeInvoiceDownload`。全部返回强类型本地结果，在需要展示处理中状态时返回 Promise。这是未来业务方唯一需要替换的集成边界，任何组件都不得发起 fetch 或网络请求。
  - 维护带版本号的状态结构，包含 `profile`、`selectedWorkspaceId`、按工作区隔离的 `accounts`/`members`/`invites`/`integrations`/`keys`/`billing`/`notifications`、`theme`、侧边栏折叠状态以及引导草稿。每次成功变更后持久化至 `localStorage`；捕获存储被拒、配额溢出与损坏 JSON 异常，自动恢复至有效种子状态，并降级为模块内存存储。当持久化不可用时显示紧凑的「仅当前会话」提示。绝不保存密码或真实凭证。
  - 首次无哈希访问时，直接打开 `#/overview`，加载主种子工作区、模拟激活会话与浅色主题。绝不用登录墙、引导弹窗、空数据、开屏动画或模态框阻挡首屏。后续访问可恢复已保存的主题与工作区。所有命名哈希路由必须支持直接打开与刷新；未知哈希统一回退至 `#/overview`。
  - 预置 36 条虚构客户账户记录：27 条「活跃（Active）」、6 条「试用中（Trial）」、3 条「已暂停（Paused）」；套餐分为「起步版（Starter）」、「成长版（Growth）」与「规模版（Scale）」。前六条记录分别为「叶语工坊（Ternleaf Works）」、「晨案实验室（Morrow Bench）」、「钴雀科技（Cobalt Finch）」、「芦谷研究（Reedvale Lab）」、「羊皮林社（Parchment Grove）」与「余烬办公（Emberwell Office）」。其余原创名称从本地词库数组确定性生成。每条记录包含 `id`、`company`、虚构联系人、`.test` 邮箱、`plan`、`status`、`owner`、`eventCount`、`expansionValue`、`healthScore` 与 `channel`。确保表格统计、可见 KPI 指标、CSV 导出与图表汇总全部由同一份源记录实时计算并保持严格一致；在工具栏角落以克制的徽章统一标注为「示例数据」。
  - 为主工作区预置四名成员（含 [OWNER]）、两条待接受邀请、两项已连接的通用数据集成、一把演示 API 密钥、四条账单记录与三条未读通知。另预置第二个工作区「寓言采石实验室（Fable Quarry Lab）」，拥有独立的 12 条客户账户与起步版套餐；变量修改时需同步改写。工作区之间的状态、密钥、成员、账单、通知与选中记录绝不可相互串扰。
  - 图表横轴采用中性编号「01」至「12」，标签为「周期（Cycles）」。概览对比模式为「近 6 个周期」与「全部 12 个周期」。任何界面、账单、下载文件或示例内容中均不得出现日历日期、月份/星期名称、日期选择器或时间戳。
  - 统一使用共享应用壳层、可复用表单字段、浮层气泡、焦点锁定抽屉/弹窗与 Toast 通知区域。按 Escape 关闭最顶层浮层并将焦点归还触发元素；点击遮罩关闭可消散浮层；破坏性操作确认弹窗须明确点击确认。使用 `aria-live="polite"` 区域播报保存状态与错误提示。
  - 在 1440×900 与 390×844 分辨率下完成全量键盘导航与交互验证：检查首次加载、主题持久化、工作区隔离、表格组合筛选、批量操作、客户详情抽屉、资料保存、成员邀请与角色修改、密钥创建/显示/复制/吊销、套餐切换与账单下载、所有认证页面、完整四步引导向导、直接打开哈希路由与空状态恢复。执行生产构建并检视最终 `dist/`，确保零控制台错误且无页面级水平溢出。

## 变量
- [BRAND] — 产品名称（默认：「羽湖分析」）。虚构分析产品名；由该值推导 slug、演示邮箱域名与下载文件名。
- [WORKSPACE] — 主工作区名称（默认：「斑纹研究院」）。首次加载时展示示例数据的虚构组织名称。
- [AUDIENCE] — 目标受众（默认：「订阅制软件公司的产品团队」）。据此改写引导提示、客户案例与概览洞察文案。
- [FOCUS] — 分析焦点（默认：「客户活跃度与增购潜力」）。据此驱动指标命名、图表说明、客户详情标签与洞察文案。
- [OWNER] — 演示所有者（默认：「林晚晴」）。虚构工作区所有者；据此推导小写点分隔邮箱前缀并搭配 `.test` 域名。
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/saas-app-dashboard-starter 的小号「Template by VibeFather」链接（默认：保留；删除本行即可移除）

「页面与区块」中的文案均基于上述默认值撰写。如果您的变量值不同，请按相同的字数篇幅、语气和结构改写每一处标题、段落、标签与图片；布局、配色、字体排版与动效保持不变。
请将所有文案、图片路径和链接集中在同一个内容文件（例如 `src/content.ts`）中并按区块分键管理，以便日后无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/saas-app-dashboard-starter?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
