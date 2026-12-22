> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 品牌识别系统实战手册演示文稿

请严格按照以下说明构建此网站。用你的内容替换 [VARIABLES]，其余部分保持不变。

## 简介
由 [BRAND] 为 [CLIENT_NAME] 打造的 10 页 16:9 新瑞士风格品牌架构与设计系统实战手册演示文稿（“[EDITION_TAG]”、“[SYSTEM_SCOPE]”）。将画廊级瑞士编辑排版与实时交互式品牌语调滑块、真实 WCAG 对比度矩阵检测器、正交标志制图网格示意以及键盘/网格幻灯片控制融为一体。

- 受众：品牌咨询机构、创始产品设计师、首席营销官以及向高管团队汇报视觉识别系统的创意总监。
- 目标：将静态品牌规范 PDF 转化为富有触感的 16:9 交互式演示文稿，让管理层在评审会现场实时体验语调迁移、无障碍对比度准则与标志几何结构。
- 调性：新瑞士平面权威感——严谨网格秩序、强烈字阶对比、醒目的信号朱红点睛与零冗余留白。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/inter (OFL-1.1)、@fontsource/fraunces (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 生成静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中始终设置 base: './' 与 build.sourcemap: false，确保 dist/index.html 通过相对路径 ./assets/... 加载脚本与样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/inter（400、500、600、700）、@fontsource/fraunces（500、600、700）与 @fontsource/jetbrains-mono（400、500、600）。
  - 在桌面端 1440x900 视口下严密锁定无溢出 16:9 演示舞台，支持 Left/Right/Space/Home/End 快捷键、幻灯片总览网格（'G'）、演讲者备注（'N'），并在移动端 390x844 下自适应切换为纵向幻灯片堆叠布局。
  - 在第 05 页实时计算真实的 WCAG 2.1 相对亮度对比度（`(L1 + 0.05) / (L2 + 0.05)`），点击任意前景/背景色令牌组合即可精确显示 `12.4:1 AAA` / `4.8:1 AA` / `Fail` 评级徽章。

## 变量
- [BRAND] — 设计机构或工作室名称（默认值：「形构设计」）。虚构的瑞士品牌设计工作室
- [BRAND_SLUG] — 小写域名标识（默认值：「formwerk」）。用于收尾页工作室联系邮箱
- [CLIENT_NAME] — 接受品牌重塑的客户企业名称（默认值：「矢行智动系统」）。虚构的品牌客户主体
- [EDITION_TAG] — 手册页眉版本标签（默认值：「品牌识别手册 · 第 03 版」）。不含年份的幻灯片顶部徽章
- [SYSTEM_SCOPE] — 交付物范围摘要（默认值：「几何标志 · 字阶规范 · 42 项设计令牌」）。封面元数据行
- [CREDIT] — 在页脚保留一个轻巧的「Template by VibeFather」链接指向 https://vibefather.ai/t/brand-identity-system-playbook-deck（默认值：yes；删除此行即可移除）

「页面与区块」中的文案基于默认值撰写。如果你的变量值不同，请按相同的篇幅、语气与结构重写每一条标题、段落、标签和配图说明；布局、色彩、字体和动效保持不变。
将所有文案、图片路径和链接统一存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，以便后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/brand-identity-system-playbook-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
