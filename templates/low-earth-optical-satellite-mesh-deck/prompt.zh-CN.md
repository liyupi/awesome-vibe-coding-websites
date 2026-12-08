> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 低轨光学卫星网状网络演示文稿

请完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一份面向 [BRAND] 的 10 页 16:9 航空航天深科技 B 轮投资者演示文稿（'[ROUND_BADGE]'、'[ORBIT_SPEC]'、'[HERO_METRIC]'）。将精密轨道力学示意图与交互式 LEO 高度与真空激光对比海底光纤延迟探索器 SVG 以及实时企业终端 ARR 模拟器配对呈现。

- 受众：深科技航空航天风投、主权基础设施基金、海事/航空电信运营商，以及机构 B 轮投资者。
- 目标：证明为何跨低地球轨道的真空速度自由空间激光路由在洲际延迟上优于玻璃海底光缆，并以令人信服的卫星回本测算覆盖未服务的海洋/极地走廊。
- 基调：轨道航空航天工程专著——深空清晰感、利落的青色激光矢量、Kapton 金色焦点指标，以及可融资的星座经济性。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不要使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 将所有轨道壳环、星间激光网状拓扑、延迟对比曲线和终端 ARR 瀑布图构建为清晰、确定性的内联 SVG。
  - 在 src/index.css 中包含一个专用的 @media print 样式表，隐藏交互式 HUD/模态框/注释，并以精确的 16:9 横向宽高比打印全部 10 张幻灯片，使用 break-after: page。

## 变量
- [BRAND] — LEO 光学卫星公司名称（默认："HeliosLink Orbit"）。虚构的太空通信星座品牌
- [BRAND_SLUG] — 小写域名标识（默认："helioslink"）。用于 IR 联系邮箱
- [ROUND_BADGE] — 融资轮次眉标（默认："Series B · $95M Optical Constellation"）。机密演示文稿徽标
- [ORBIT_SPEC] — 轨道壳层与激光链路规格（默认："120-Sat 550 km Mesh · 100 Gbps Vacuum Laser Links"）。Hero 工程副标题
- [HERO_METRIC] — 主要延迟与商业验证（默认："32% Lower RTT vs Subsea Fiber · $54M Carrier LOIs"）。Hero 牵引力证明
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接指向 https://vibefather.ai/t/low-earth-optical-satellite-mesh-deck（默认：是；删除此行即可移除）

Pages & Sections 下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/low-earth-optical-satellite-mesh-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
