> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 滑动操作通知收件箱

请严格按照下方规范构建此站点。将 [VARIABLES] 替换为你自己的内容，其余设计、交互与工程细节保持完全一致。

## 简介
面向 [BRAND] 的纯净画廊舞台（Pure Studio Stage）独立 UI 组件，居中置于均匀纯色清透瓷白画布（#F7F8FA）之上，全屏零常驻页头、零导航栏、零营销文案、零侧边栏与零页脚。舞台中央呈现一枚触感轻盈的悬浮磨砂瓷白通知中心浮层卡片：内置带平滑滑块指示的「全部 / 未读 / 提及」分段标签页、实时未读计数胶囊徽章与「全部标为已读」波浪清扫按钮。6 条逼真的工作区通知行均支持真实指针拖拽/左右滑动——向左滑露出暖琥珀「归档」操作槽，向右滑露出翠绿「标为已读/未读」操作槽——同时配备清晰的桌面端悬停快捷操作按钮、归档后的丝滑折叠收起动画、卡片底部行内撤销横幅（「已归档 · 撤销」），以及轻柔的手势解锁 Web Audio 触感微滴答音效。静音开关、Controls 参数弹层（模拟新通知到达、显示滑动提示、重置收件箱）与可一键复制的 shadcn/Tailwind + React TypeScript 代码抽屉统一收纳于右下角一枚默认折叠的悬浮胶囊内，其外层 `fixed` 容器必须携带 `data-vf-stage-chrome` 属性。

- 目标受众：使用 React 与 Tailwind CSS 打造手势原生通知中心浮层与触感分拣列表的产品设计师、SaaS 建设者与前端工程师。
- 核心目标：在纯粹的 `#F7F8FA` 瓷白舞台中央交付一枚磨砂玻璃质感悬浮通知中心，使真实左滑归档与右滑已读手势、桌面悬停快捷按钮、丝滑收起动画、行内「已归档 · 撤销」横幅、「全部标为已读」波浪清扫及柔和触感音效具备原生应用般的清脆利落体验。
- 整体调性：清透瓷白极简主义、磨砂触感玻璃、轻羽弹簧物理与高信噪比工作区清晰度。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：react (MIT)、react-dom (MIT)、lucide-react (ISC)、tailwindcss (MIT)、@tailwindcss/vite (MIT)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中引入自托管字体 `@fontsource/plus-jakarta-sans`（500, 600, 700）、`@fontsource/inter`（400, 500, 600）与 `@fontsource/jetbrains-mono`（400, 500）；零外部 CDN 链接。
  - 组织清晰模块化目录：`src/content.ts`、`src/types/inbox.ts`、`src/lib/tactileAudio.ts`、`src/lib/exportTsx.ts`、`src/hooks/useReducedMotion.ts`、`src/components/SwipeNotificationRow.tsx`、`src/components/UndoBanner.tsx`、`src/components/SwipeNotificationInbox.tsx`、`src/components/StageCornerChrome.tsx`、`src/components/ControlsPopover.tsx`、`src/components/CodeDrawer.tsx`、`src/App.tsx`、`src/main.tsx`、`src/index.css`。
  - 关键要求：将右下角悬浮控制胶囊外层容器（含静音开关、Controls 弹层触发器与 Code 抽屉触发器）固定定位于 `fixed bottom-4 right-4`（距边 16px），并务必在该外层 `fixed` 包装元素上标注精确 HTML 属性 `data-vf-stage-chrome`，以便缩略图与悬停预览视频自动隐藏角落控制栏，同时在线演示保持 100% 可交互。
  - 外层 100dvh 舞台画布严格保持纯均匀实色 `#F7F8FA`，严禁出现覆盖视口边缘的大面积径向渐变、触边柔光弥散斑块或暗角边框！
  - 在 `src/content.ts` 中为 [BRAND] 填充 6 条逼真的虚构工作区通知（采用虚构协作者姓名、淡彩几何姓名缩写徽章与分类微标——零外部头像图且全程严禁公历年份/日期，仅用相对时间 `2m`、`14m`、`38m`、`1h`、`3h`、`5h`）：初始加载 4 条未读（含 2 条带 `@you` 胶囊的提及通知）与 2 条已读，使实时未读计数徽章初始显示 `4`，且在「全部」「未读」「提及」间切换即刻呈现真实有意义的筛选结果。
  - 在悬浮磨砂玻璃卡片顶部构建顶栏：上行左侧呈现「[INBOX_TITLE]」与实时钴蓝未读数胶囊（初始 `4`，随操作动态变化并在归零时优雅隐藏），右侧排布触感「全部标为已读」按钮（当 `unreadCount === 0` 时自然置灰）；紧接下方为分段标签轨（「全部」「未读」「提及」），配平滑弹簧滑移的磨砂白激活滑块与精巧分项计数。
  - 在 `src/components/SwipeNotificationRow.tsx` 中实现真实指针捕获水平拖拽物理（`onPointerDown`/`Move`/`Up`/`Cancel` 带方向死区判定以免干扰纵向滚动，并在超过 130px 后施加橡皮筋阻尼）：向左拖拽超过 78px 时触发暖琥珀归档槽（`#FEF3C7` 底色、`#D97706` 图标与文字随拉动比例平滑放大并触发轻柔阈值阻尼滴答）；向右拖拽超过 78px 时触发翠绿标为已读/未读槽（`#D1FAE5` 底色、`#059669` 图标与文字）。越过阈值松手即平滑提交动作；未越过阈值松手则弹性回弹至 0px。
  - 同时为桌面端配备行右侧悬停/焦点浮现的快捷操作按钮（标为已读/未读对勾键与归档键，热区 ≥36px 并附清晰提示），确保鼠标与键盘用户无需拖拽亦可瞬间处理。
  - 归档通知行时呈现丝滑收起动画：卡片先水平向左滑出（200ms），同步将外层高度/网格行高平滑收缩至 0px（240ms `cubic-bezier(0.22, 1, 0.36, 1)`），令下方相邻通知优雅上浮且零突跳。
  - 每当归档条目或触发「全部标为已读」时，在卡片底缘内嵌浮现 `src/components/UndoBanner.tsx` 撤销横幅（「已归档 · 撤销」或「已全部标为已读 · 撤销」），附 5.5s 细腻线性倒计时细线；点击「撤销」平滑还原已归档行或原先未读状态。
  - 实现「全部标为已读」波浪清扫：点击后自上而下按 55ms 错峰触发柔和翠绿高亮波纹，依次淡出每条未读蓝点，并伴随渐升的轻柔触感 Web Audio 滴答音。
  - 在 `src/lib/tactileAudio.ts` 中纯用 Web Audio API 合成（零外部音频文件，严格由用户首次交互手势解锁）：合成轻柔触感微滴答（越过滑动提交阈值时 640Hz 温润木质阻尼、归档时柔和 420Hz 落位音、标为已读时清亮 880Hz 翠绿轻鸣、切换分段标签时 740Hz 轻巧点击、全部已读时细腻马林巴式级联扫音）。
  - 确保 `SwipeNotificationInbox.tsx` 与 `StageCornerChrome` 彻底解耦，使代码抽屉一键复制导出干净独立的 shadcn/Tailwind + React TypeScript 组件代码。

## 变量
- [BRAND] — 虚构协作 SaaS 品牌（默认：「星澜协作」）。用于页面标题、通知内容与导出 TSX 文件头的虚构团队产品工作台名。
- [INBOX_TITLE] — 浮层顶部主标题（默认：「通知中心」）。展示在悬浮通知中心卡片左上角的凝练标题。
- [WORKSPACE_TAG] — 当前工作区标识（默认：「design-systems」）。展示在收件箱底栏或顶栏元信息中的细小等宽工作区标签。
- [SWIPE_HINT] — 底部手势提示语（默认：「左滑归档 · 右滑标记已读」）。无撤销横幅时安静呈现于卡片底部的精简触感手势指引。
- [EMPTY_LABEL] — 标签空态提示（默认：「当前视图已全部处理完毕」）。当筛选标签或收件箱无剩余条目时展示的平和空态文案。
- [CREDIT] — 在页脚保留细小的「Template by VibeFather」署名链接至 https://vibefather.ai/t/swipe-to-act-notification-inbox（默认：是；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、调性与结构改写全部标题、段落、标签与画面文案，同时完整保留布局、配色、字体与动效规范。
将全部文案、资源路径与链接集中维护在单一内容文件中（例如 `src/content.ts`），按区块键名组织，方便后续无需改动组件即可快速替换。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/swipe-to-act-notification-inbox?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
