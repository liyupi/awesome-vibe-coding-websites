> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 电动水翼通勤渡轮演示文稿

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
为 [BRAND]（「[ROUND_BADGE]」、「[FOIL_SPEC]」、「[HERO_METRIC]」）打造一份 10 页 16:9 北欧清洁出行 B 轮融资演示文稿。将简洁的浸没式主动水翼船舶工程示意图，与交互式 3 走廊城市水道航线探索器 SVG 及市政船队 TCO 模拟器融为一体。

- 受众：清洁出行风险投资机构、市政交通基础设施基金、港务局与城市水上渡轮运营商。
- 目标：展示计算机稳定控制的浸没式碳纤维水翼如何将水动力阻力降低 80%——以柴油通勤渡轮一半的运营成本，实现静音、零尾浪、30 节纯电水上通勤。
- 语调：北欧工业极简主义——通透的北欧日光质感、利落的船舶蓝图优雅格调，以及经得起银行级审视的市政交通经济账。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 务必在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，确保 dist/index.html 通过相对路径 ./assets/... 加载脚本和样式表（切勿使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中本地引入 @fontsource/space-grotesk (500, 600, 700)、@fontsource/inter (400, 500, 600, 700) 和 @fontsource/jetbrains-mono (400, 500, 600)。
  - 使用清晰、确定性的内联 SVG 构建所有水翼船立面图、3 走廊海岸通勤航线图、浸没式水翼阻力曲线及市政 TCO 柱状对比图。
  - 在 src/index.css 中包含专用的 @media print 样式表，隐藏交互式 HUD、弹窗与演讲者备注，并以精确的 16:9 横向比例及 break-after: page 打印全部 10 页幻灯片。

## 变量
- [BRAND] — 电动水翼渡轮品牌名称（默认：「斯卡格水翼」）。虚构的北欧电动水上交通品牌
- [BRAND_SLUG] — 小写域名标识（默认：「skagerakfoil」）。用于市政交通联系邮箱
- [ROUND_BADGE] — 融资轮次眉标（默认：「B 轮融资 · 4,800 万美元清洁水上交通」）。机密演示文稿徽章
- [FOIL_SPEC] — 主力船型载客与巡航规格（默认：「30 座主动碳纤维水翼 · 28 节巡航 · 尾浪 <5cm」）。封面技术副标题
- [HERO_METRIC] — 核心能耗与通勤效益证明（默认：「较柴油船节能 80% · 运营成本降低 45%」）。封面商业证明
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/electric-hydrofoil-commuter-ferry-deck 的小字「Template by VibeFather」链接（默认：是；删除此行即可移除）

「页面与区块」中的文案均针对默认值编写。如果你的变量值不同，请相应重写所有标题、段落、标签与画面内容——保持相同的字数长度、语调与结构。布局、色彩、字体与动效保持原描述不变。
将所有文案、图片路径与链接集中存放在同一个内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/electric-hydrofoil-commuter-ferry-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
