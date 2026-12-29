> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 瑞士风按量计费滑杆计算器

请严格按照下方规范构建此站点。将 [VARIABLES] 替换为你自己的内容，其余设计、交互与工程细节保持完全一致。

## 简介
面向 [BRAND] 的纯净画廊舞台（Pure Studio Stage）独立 UI 组件，居中置于纯色瑞士雪花石膏画布（#F5F4F0）之上，全屏零常驻页头、零导航栏、零营销文案、零侧边栏与零页脚。舞台中央呈现一枚 0–2px 锐利切角的瑞士网格按量计费计算器卡片，以外露的 1px 极细结构分隔线（#161614 与 #D8D5CC）精准分区：醒目的等宽数字无衬线价格读数、利落的月付/年付（-20%）切换开关、覆盖 10K 至 5M [UNIT_LABEL] 的 8 档磁吸步进刻度滑杆（配信号朱红 #E03C28 进度条与游标精密刻度线）、实时三列单价成本拆解条，以及基于用户手势触发的 Web Audio 机械棘轮咔嗒音效。画布材质切换、币种预设、静音开关与可一键复制的 shadcn/Tailwind + React TypeScript 代码抽屉统一收纳于右下角一枚默认折叠的悬浮胶囊内，外层容器必须携带 `data-vf-stage-chrome` 属性。

- 目标受众：使用 React 与 Tailwind CSS 打造高转化按量计费定价组件的 SaaS 产品团队、开发者工具创始人与前端设计工程师。
- 核心目标：在纯色雪花石膏舞台上以真实可复用的 UI 尺寸聚焦展示一枚博物馆级瑞士国际主义风格按量计费滑杆计算器，默认打开即处于活跃的 250K 用量档位，让访客在首次交互瞬间即可感受到清脆的磁吸档位棘轮、实时单价测算与计费周期切换。
- 整体调性：克制严谨、瑞士网格建筑感、超高可读性、触感真实且机械精准——致敬经典瑞士平面排版与精密游标卡尺仪器。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：react (MIT)、react-dom (MIT)、lucide-react (ISC)、tailwindcss (MIT)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 与 `build: { sourcemap: false }`，确保静态构建可在任意相对路径下稳定运行且不生成源码映射。
  - 在 `src/main.tsx` 中引入自托管字体 `@fontsource/space-grotesk`（500, 600, 700）、`@fontsource/inter`（400, 500, 600, 700）与 `@fontsource/jetbrains-mono`（400, 500, 600）；严禁在 `index.html` 中添加外部 CDN 字体链接。
  - 采用清晰模块化目录，将可复用计算器组件与演示外框彻底解耦：`src/content.ts`、`src/lib/pricingModel.ts`、`src/lib/detentAudio.ts`、`src/lib/exportTsx.ts`、`src/hooks/useReducedMotion.ts`、`src/components/SwissPricingCalculator.tsx`、`src/components/MagneticStepSlider.tsx`、`src/components/StageCornerChrome.tsx`、`src/components/ControlsPopover.tsx`、`src/components/CodeDrawer.tsx`、`src/App.tsx`、`src/main.tsx`、`src/index.css`。
  - 关键要求：将右下角悬浮控制胶囊外层容器（含静音开关、Controls 弹层触发器与 Code 抽屉触发器）固定定位于 `fixed bottom-4 right-4`（距边 16px），并务必在该外层 `fixed` 包装元素上标注精确 HTML 属性 `data-vf-stage-chrome`，以便卡片缩略图与预览视频自动隐藏角落控制栏，同时在线演示保持 100% 可交互。
  - 外层 100dvh 舞台画布严格保持纯均匀实色 `#F5F4F0`（默认瑞士雪花石膏饰面），画布四周边缘严禁出现渐变、光斑、外框或触达视口边界的网格线。
  - 在 `src/lib/pricingModel.ts` 中实现 8 档校准的按量计费阶梯：[10K（¥209/月，超额 ¥8.50/千次，入门版）、50K（¥499/月，超额 ¥6.80/千次，入门版）、100K（¥859/月，超额 ¥5.60/千次，成长版）、250K（¥1,699/月，超额 ¥4.20/千次，成长版——默认初始档位索引 3）、500K（¥2,899/月，超额 ¥3.50/千次，规模版）、1M（¥4,999/月，超额 ¥2.90/千次，规模版）、2.5M（¥9,990/月，超额 ¥2.40/千次，企业版）、5M（¥17,900/月，超额 ¥1.95/千次，企业版）]。年付自动应用精确 20% 折扣（按月折算四舍五入至整数），实时计算年度立省金额与每千次有效单价。
  - 在 `src/components/MagneticStepSlider.tsx` 中实现真实指针捕获拖拽（`onPointerDown`/`Move`/`Up`）及完整无障碍 `role='slider'` 键盘支持（`ArrowLeft`/`ArrowRight`/`Home`/`End`）。渲染 4px 锐利轨道与信号朱红（`#E03C28`）已选进度填充、精加工 18px × 26px 碳黑游标滑块（`#161614` 主体配居中 2px `#E03C28` 指示细线）以及下方 8 条校准垂直刻度线与可点击档位标签（390px 手机端智能精简，绝不重叠）。
  - 在 `src/lib/detentAudio.ts` 中使用纯 Web Audio API 合成克制且需用户手势激活的机械棘轮音效（零外部音频文件）：每次滑杆吸附档位发出 9ms 高通机械棘轮滴答声（2.4 kHz 谐振微脉冲 + 520 Hz 阻尼短击，音高随 0–7 档微微递升），切换月付/年付发出 14ms 沉稳双段开关点击声，点击锁定方案触发清脆双滴答确认音；严格受 `data-vf-stage-chrome` 内静音开关控制。
  - 确保 `src/components/SwissPricingCalculator.tsx` 与 `MagneticStepSlider.tsx` 绝不导入 `StageCornerChrome`、`ControlsPopover` 或 `CodeDrawer`，使代码抽屉一键复制导出干净独立、零外部 URL 的 shadcn/Tailwind + React TypeScript 组件代码。

## 变量
- [BRAND] — 虚构 API 平台名称（默认：「赫尔维脉动」）。展示于页面标题与导出 TSX 文件头的简短虚构开发者基础设施品牌名。
- [PLAN_CODE] — 瑞士编号印记（默认：「01 / 按量 API」）。位于定价卡片左上角网格单元的等宽索引编号。
- [UNIT_LABEL] — 按量计费指标单位（默认：「API 事件 / 月」）。显示在滑杆当前所选额度旁的计费单位标签。
- [SLA_NOTE] — 底部 SLA 承诺文案（默认：「99.99% 可用性 · 20ms 内边缘接入」）。展示在底部细线页脚栏的简洁一行技术承诺。
- [PRIMARY_CTA] — 主操作按钮文案（默认：「开启按量方案」）。瑞士风格主行动按钮上的简洁文字。
- [CREDIT] — 在页脚保留细小的「Template by VibeFather」署名链接至 https://vibefather.ai/t/swiss-usage-pricing-slider-calculator（默认：是；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、调性与结构改写全部标题、段落、标签与画面文案，同时完整保留布局、配色、字体与动效规范。
将全部文案、资源路径与链接集中维护在单一内容文件中（例如 `src/content.ts`），按区块键名组织，方便后续无需改动组件即可快速替换。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/swiss-usage-pricing-slider-calculator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
