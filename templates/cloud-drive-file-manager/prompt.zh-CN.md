> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 云盘文件管理器

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND]（[WORKSPACE_NAME]）打造一个清爽、功能齐全的云存储与文件管理工作区，预置丰富逼真的文件和文件夹，内容属于一家虚构的创意工作室（加载时绝不为空）。干净的精密实用型配色：冷调工作区雾色（#F7F8FA）、清爽纯白表面（#FFFFFF）、碳墨色（#12151C）、操作钴蓝色（#2563EB）、文件夹琥珀色（#D97706），以及细线边框（#E2E6ED）。布局：(1) 左侧可折叠导航与嵌套文件夹树侧边栏（桌面端 256px，390px 移动端为滑动抽屉）：几何文件夹云徽标 + [BRAND]、'+ Upload File' 主按钮（打开真实文件选择器 + 接受拖放到文件画布）、'+ New Folder' 操作、视图（All Files、Recent、Starred、Shared with Team、Trash 含条目计数）、可展开的嵌套文件夹树（Brand Systems -> Typography / Campaigns、Client Decks、Product Specs、Contracts），以及实时存储配额条（`64.2 GB / 100 GB · Design, Docs, Media` 分段条）；(2) 吸顶顶部命令栏：可点击的文件夹面包屑（`Workspace / Brand Systems / Campaigns`）、即时文件名搜索输入框、文件类型筛选标签（All / Docs / Design / Sheets / Decks）、排序下拉菜单（Name / Modified / Size），以及网格与列表视图切换器；(3) 主文件浏览画布：显示文件夹和丰富文件卡片，带有清晰的代码绘制微型预览（矢量线框卡片、字体样张、markdown 文档、图表幻灯片）、悬停操作触发器（Star、Share、Rename、Move、Delete）、多文件拖放上传覆盖区，以及 Trash Restore / Empty Trash 控件；(4) 右侧即时文件预览与检查器抽屉（360px）：点击任意文件立即显示放大的清晰实时预览（渲染的 Markdown/文本内容、SVG 视觉布局卡片，或上传的本地图片预览）、元数据（Size、Folder path、Modified 相对时间，不含日历年、Owner）、内联 Rename 输入框、Move Folder 选择器，以及 'Share Link' 对话框按钮（Private / Anyone with Link · Viewer / Editor 角色选择器 + Copy Link 确认）；(5) 所有上传的文件、新建文件夹、重命名、移动、星标、共享设置和回收站条目都干净地持久化在 localStorage 中。

- 受众：SaaS 产品团队、创意机构、企业门户，以及打造现代云存储和数字资产管理界面的独立开发者。
- 目标：交付一个无可挑剔地精致、快速、真正可用的云文件管理器，其中嵌套文件夹、拖放上传、即时预览、共享权限和回收站恢复均可离线端到端工作。
- 语气：干净、清爽、快速、可靠——精密云工作站的清晰感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/plus-jakarta-sans（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 将预置的创意机构文件夹树、16 个丰富的示例文件（含预览内容/SVG 规格）以及团队协作者集中到 src/content.ts 中；将所有文件变更、本地拖拽上传、星标和回收站持久化到 localStorage。

## 变量
- [BRAND] — 云盘产品名称（默认："VaultDesk"）。虚构的云存储工作空间名称
- [WORKSPACE_NAME] — 默认团队工作空间（默认："Atelier Koma Studio"）。虚构的创意机构工作空间名称
- [USER_NAME] — 默认登录用户（默认："Clara Berg"）。虚构的创意总监姓名
- [STORAGE_LIMIT_GB] — 工作空间存储配额（默认："100 GB"）。侧边栏中显示的存储方案上限
- [CREDIT] — 在页脚保留一个小的 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/cloud-drive-file-manager（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/cloud-drive-file-manager?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
