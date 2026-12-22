> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 低轨光学卫星网状网络演示文稿

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
为 [BRAND]（「[ROUND_BADGE]」、「[ORBIT_SPEC]」、「[HERO_METRIC]」）打造一份 10 页 16:9 航空航天硬科技 B 轮融资演示文稿。将精密轨道力学示意图与交互式低轨高度及真空激光 vs 海底光纤延迟探索器 SVG、以及实时企业终端 ARR 模拟器相结合。

- 受众：深科技航空航天风险投资机构、主权基础设施基金、海事/航空电信运营商及机构 B 轮投资人。
- 目标：证明为何在近地轨道进行真空光速自由空间激光路由，在洲际延迟上优于玻璃海底光缆，并以极具说服力的卫星投资回收测算覆盖未被服务的海洋与极地走廊。
- 语调：轨道航天工程专著风格——深空级的清晰度、利落的青色激光矢量、聚酰亚胺镀金焦点指标与经得起银行级审视的星座经济学。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 务必在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，确保 dist/index.html 通过相对路径 ./assets/... 加载脚本和样式表（切勿使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中本地引入 @fontsource/space-grotesk (500, 600, 700)、@fontsource/inter (400, 500, 600, 700) 和 @fontsource/jetbrains-mono (400, 500, 600)。
  - 使用清晰、确定性的内联 SVG 构建所有轨道壳层圆环、星间激光网状拓扑、延迟对比曲线及终端 ARR 瀑布图。
  - 在 src/index.css 中包含专用的 @media print 样式表，隐藏交互式 HUD、弹窗与演讲者备注，并以精确的 16:9 横向比例及 break-after: page 打印全部 10 页幻灯片。

## 变量
- [BRAND] — 低轨光学卫星公司名称（默认：「曦联轨网」）。虚构的空间通信星座品牌
- [BRAND_SLUG] — 小写域名标识（默认：「helioslink」）。用于投资者关系联系邮箱
- [ROUND_BADGE] — 融资轮次眉标（默认：「B 轮融资 · 9,500 万美元光学星座计划」）。机密演示文稿徽章
- [ORBIT_SPEC] — 轨道壳层与激光链路规格（默认：「120 颗 550 km 轨道网状星座 · 100 Gbps 真空激光链路」）。封面工程副标题
- [HERO_METRIC] — 核心延迟与商业验证指标（默认：「较海底光纤 RTT 降低 32% · 5,400 万美元运营商意向书」）。封面业务进展证明
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/low-earth-optical-satellite-mesh-deck 的小字「Template by VibeFather」链接（默认：是；删除此行即可移除）

「页面与区块」中的文案均针对默认值编写。如果你的变量值不同，请相应重写所有标题、段落、标签与画面内容——保持相同的字数长度、语调与结构。布局、色彩、字体与动效保持原描述不变。
将所有文案、图片路径与链接集中存放在同一个内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/low-earth-optical-satellite-mesh-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
