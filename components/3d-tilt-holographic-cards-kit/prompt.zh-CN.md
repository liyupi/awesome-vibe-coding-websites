> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 倾斜全息卡片组件套件

请严格按照以下规范构建该网站。将 [VARIABLES] 替换为你自己的内容，其余设计、交互与技术细节保持不变。

## 简介
为「[STUDIO_NAME]」打造一座博物馆级 **10 卡 3D 倾斜与全息烫箔组件工作台**，支持实时个性化展示持卡人「[HOLDER_NAME]」与典藏编号「[MEMBER_NO]」。以深邃黑曜展厅舞台（`#07090F`）为主基底，并配备可选的暖调浅色展厅切换。顶部控制栏支持实时调节**最大倾斜角度（5°–28°）**、**全息箔色散强度**、**镜面高光柔度**、**自动悬浮微幅摆动**、**持卡人姓名**，并可开关细腻的 Web Audio 金属微响点击音效。页面呈现 **10 款风格迥异、触感逼真的 3D 卡片**，均具备真实多层 `translateZ` 景深、随指针角度动态演变的棱镜彩虹全息箔、各向异性拉丝金属光泽、凹凸压印字体质感，以及点击翻转查看背面的交互：(1) 黑曜鎏金创始通行证（`[MEMBER_NO]`）；(2) 虹彩棱镜典藏票券；(3) 拉丝钛金竖版借记卡；(4) 限量版黑胶唱片封套（悬停时唱片平滑滑出！）；(5) 瑞士建筑博物馆会员徽章；(6) 全息植物学纪念邮票；(7) 半透明磨砂亚克力工作室工牌；(8) 午夜蓝宝石登机牌；(9) 铜箔凸版印刷活动邀请函；(10) 动态赛博网格开发者密钥卡。点击「检视与代码」（`Inspect & Code`）可将任意卡片独立置于居中 3D 工作室灯箱中，支持正反翻转、实时物理参数滑块调节，以及一键复制 React/CSS TSX 代码与 AI 提示词。

- 目标受众：设计工程师、正在打造会员卡/推荐卡体系的 SaaS 团队，以及创意前端开发者。
- 核心目标：交付 10 款令人惊艳、响应指针姿态的 3D 全息卡片，兼具真实物理配重感，可直接无缝接入 React/Tailwind 应用。
- 视觉基调：将触感奢品实物摄影的美学转译为实时 CSS 3D 光学着色器表现。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL)、@fontsource/inter (OFL)、@fontsource/jetbrains-mono (OFL)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API 调用。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中导入并本地自托管全部 `@fontsource` 字体包；零外部字体或 CDN 请求。
  - 规划 18+ 个模块化文件，合理划分至 `src/physics/`（`useTilt3D.ts` 弹簧平滑指针倾斜 + 高光坐标 + 移动端陀螺仪/自动轻摆兜底）、`src/audio/`（`foilTicks.ts` Web Audio 清脆点击/翻转音效）、`src/components/cards/`（10 个独立多层 3D 卡片组件，均含正反翻转面）、`src/data/`（`cardSnippets.ts` TSX 代码与提示词导出数据）以及 `src/components/`（`StudioBar.tsx`、`CardLightbox.tsx`）。
  - 确保前 6 张全息 3D 卡片在初始渲染时（即便尚未悬停光标）即通过轻微静息倾角呈现出明亮清晰的镜面高光层次与立体景深。
  - 在所有可复制的代码片段展示界面中，始终呈现干净的 npm/ESM 导入语法（例如 `import ... from 'react'`），严禁在源码任何位置出现外部 CDN URL（禁止出现 jsdelivr、unpkg、cdnjs 或 fonts.googleapis 字符串）。
  - 零控制台报错、零公历年份、零真实商业商标名，且不得出现 `<a href='./'>` 链接。确保在 1440x900 桌面端与 390x844 移动端视口下均具备利落的响应式对齐。

## 变量
- [STUDIO_NAME] — 展示工作室名称（默认值："箔光工坊"）。虚构设计工作室品牌名
- [HOLDER_NAME] — 示例持卡人姓名（默认值："林疏影"）。显示于会员卡与支付卡面的持卡人姓名
- [MEMBER_NO] — 典藏编号（默认值："#0108"）。展示在徽章上的收藏级序列编号
- [CREDIT] — 在页脚保留一枚小巧的 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/3d-tilt-holographic-cards-kit（默认：保留；删除本行即可移除）

「页面与区块」中的文案均基于上述默认值撰写。若替换为其他值，请同步改写每一处标题、段落、标签与视觉文案——保持相近长度、语气与结构。布局、配色、字体排版与动效规格保持不变。
请将全部文案、图片路径与链接集中维护在单一内容文件中（例如 `src/content.ts`），按区块键值索引，便于后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/3d-tilt-holographic-cards-kit?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
