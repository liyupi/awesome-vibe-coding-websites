> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 邮件收件箱应用界面

严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值，其余内容保持不变。

## 简介
为虚构邮件服务打造一套三栏式电子邮件客户端界面：左侧文件夹与标签、中间支持未读/星标/稍后提醒与批量操作的会话列表、右侧串行对话阅读窗格；配备富文本、附件胶囊、收件人自动补全与定时发送功能的写信器；带筛选条件的实时搜索；完备键盘快捷键；以及分栏收件箱（重要、通知、订阅）。内置一位虚构自由职业者的预置邮箱数据。全部状态通过单一适配器文件持久化至 `localStorage`，架构上可随时替换为真实邮件 API。首屏即呈现繁忙收件箱并默认展开一封会话。配色以纯白、岩灰 `#1E293B` 以及用于未读标记与主操作的暖珊瑚红 `#FF6B5A` 为核心，默认深色模式。

- 目标受众：需要高度逼真的邮件或消息界面来搭建原型的产品设计师与前端工程师，以及正在开发邮件客户端的开发者。
- 核心目标：在观感与交互上都像一款人们日常在用的成熟邮件客户端——信息致密、响应迅捷、对键盘友好，每个控件背后都有真实的状态驱动。
- 语调风格：冷静、紧凑、克制中性。界面标签简短直白，预置邮件读起来就像真实的工作往来。

## 技术栈
- 框架：Vite 6 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：motion (MIT)、lucide-react (ISC)、@fontsource-variable/onest (OFL-1.1)、@fontsource-variable/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态文件输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - `vite.config.ts`：`base: './'`，`build.sourcemap: false`，不将 `src/` 中任何文件复制到 `dist/`。
  - `tailwind.config.js`：启用 `darkMode: 'class'`；通过 `src/index.css` 中的 CSS 变量扩展双主题色板（`slate`、`panel`、`raised`、`line`、`text`、`muted`、`accent`），使切换 `<html>` 类名即可完成深浅主题切换。
  - `src/data/types.ts` 定义 `Thread`、`Message`、`Contact`、`Label` 与 `Folder`；`src/data/seed.ts` 存放预置邮箱数据；`src/data/adapter.ts` 导出 `MailAdapter` 接口与 `LocalStorageAdapter`，作为唯一读写 `localStorage` 的模块，存储键为 `[BRAND_SLUG]-state`（其中 `[BRAND_SLUG]` 为将 [BRAND] 转为小写并用连字符连接后的标识）。
  - `src/store/useMail.ts` 为基于 `useReducer` + Context 的状态管理器，承载完整邮箱状态与全部动作：选中会话、标为已读或未读、加星标、稍后提醒、归档、删除、移动至标签、发送、定时发送、保存草稿、应用搜索与筛选、切换主题。
  - 定时发送的邮件暂存于「发件箱（Outbox）」；页面加载时，凡预约发送时间已过的邮件自动移入「已发送（Sent）」。
  - 富文本正文采用 `contentEditable` 的 `div`，通过 `document.execCommand` 实现加粗、斜体、列表、链接与引用，不引入重型编辑器库。
  - 所有界面文案、文件夹名、标签、联系人与设置均集中存放在 `src/content.ts`；预置邮件数据存放在 `src/data/seed.ts`；组件内严禁硬编码文案。

## 变量
- [BRAND] — 邮件服务名称（默认：「羽笔邮局」）
- [USER_NAME] — 邮箱主人（默认：「林玛雅」）。预置邮箱所属的自由职业者。
- [USER_ROLE] — 职业身份（默认：「独立品牌设计师」）。显示在账户菜单与邮件签名中。
- [CREDIT] — 在页脚保留一个低调的「Template by VibeFather」链接，指向 https://vibefather.ai/t/email-inbox-app-interface（默认：yes；删除此行可移除）

下方「页面与区块」中的文案均针对默认值编写。如果你的变量值不同，请相应重写每一个标题、段落、标签与配图描述——保持相同的篇幅、语调与结构。布局、色彩、排版与动效保持原样不变。
将所有文案、图片路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/email-inbox-app-interface?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
