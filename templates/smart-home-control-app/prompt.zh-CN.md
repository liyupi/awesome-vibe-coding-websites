> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 智能家居控制 App

请严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的值，其余内容保持不变。

## 简介
一款沉静深岩灰、移动优先的响应式互联智能家居中控 PWA（[BRAND]），服务于住宅 [HOME_NAME]。移动端（<768px）采用底部 4 标签导航栏（首页、房间、场景、能耗）与横向房间切换条；桌面端展开为左侧边栏 + 响应式 Bento 仪表盘，绝不使用虚假手机边框。

- 目标受众：智能住宅住户、智能家居爱好者，以及正在构建多房间触感设备控制界面的 IoT 产品设计师。
- 目标：提供瞬时响应、富有物理反馈感的灯光、温控、安防与场景自动化操控体验，并将所有状态变更实时持久化到 `localStorage`。
- 语调：沉静、建筑感、触感细腻、暗色磨砂硬件精密美学。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL)、@fontsource/inter (OFL)、@fontsource/jetbrains-mono (OFL)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中设置 `base: './'` 和 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中本地引入 `@fontsource/space-grotesk`（500、600、700）、`@fontsource/inter`（400、500、600、700）和 `@fontsource/jetbrains-mono`（400、500、600）。
  - 在 `src/data/smartHomeSeed.ts` 中预置 4 个房间（客厅、卧室、厨房、工作室）的灯光/空调/门锁/电动窗帘状态、4 组多设备联动场景以及逐小时功耗数据；所有设备与场景修改均持久化到 `localStorage`。
  - 实现可点击、可步进调节的圆形 SVG 恒温器表盘，支持节能（Eco）/ 制热（Heat）/ 制冷（Cool）模式与实时弧形进度反馈。
  - 绝不将界面套进虚假手机模型边框中；在手机、平板与桌面端实现真正的响应式 Bento 布局。

## 变量
- [BRAND] — 智能家居应用名称（默认：「光巢智控」）。虚构的互联家居 PWA 名称
- [HOME_NAME] — 住宅名称（默认：「赤杨岭阁楼」）。显示在顶栏与温控卡片中
- [RESIDENT_NAME] — 住户问候姓名（默认：「林致远」）。虚构住户档案姓名
- [DEFAULT_TEMP] — 初始恒温器设定温度（默认：「22°C」）。显示在圆形温控表盘中
- [AIR_QUALITY] — 室内空气质量徽章（默认：「AQI 18 · 纯净」）。环境遥测读数
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/smart-home-control-app 的小型「Template by VibeFather」链接（默认：yes；删除此行即可移除）

「页面与区块」中的文案均针对默认值编写。如果你的变量值不同，请按相同的长度、语调和结构改写每一处标题、段落、标签和配图；布局、配色、字体与动效保持如下描述不变。
将所有文案、图片路径和链接集中存放在单个内容文件中（例如 `src/content.ts`），按区块键值索引，方便后续在不改动组件的情况下替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/smart-home-control-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
