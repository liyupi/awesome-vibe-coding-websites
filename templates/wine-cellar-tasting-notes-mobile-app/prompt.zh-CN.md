> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 私家酒窖库存与品酒笔记移动应用

请严格按照以下规范构建此网站。用你自己的业务内容替换 [VARIABLES] 中的变量默认值；其余视觉、布局与交互规范保持不变。

## 简介
为 [COLLECTOR_NAME] 恒温保持在 [VAULT_CLIMATE] 的 [CELLAR_ROOM]（[SOMMELIER_NOTE]）打造个人藏酒伴侣品牌 [BRAND]，构建一款移动端优先的私家酒窖酒架库存管理、五轴风味雷达品鉴笔记、餐酒搭配匹配与适饮期追踪移动应用。在 <=640px 视口下以无外框的沉浸式原生移动端铺满全屏；在桌面端（>640px）则呈现极简建筑风移动端互动展台与同步侍酒师总览侧栏。核心交互体验包括：交互式 4x6 酒架格位可视化器（A1–D6，带按酒款分色的瓶帽标识）、支持滑块实时塑形与香气标签的 SVG 五轴品鉴风味雷达（酒体、单宁、酸度、果味、橡木桶）、附带原创矢量酒杯剪影与季节适饮期标注（「适饮巅峰：即刻享用」/「建议陈年 2–4 季」——全程零公历年份）的餐酒搭配芯片，以及由 localStorage 持久化的上滑式新酒入窖与品鉴记录抽屉，全程零外部网络请求。

- 目标受众：在家管理私人酒架的藏酒爱好者、习惯记录结构化品鉴笔记的侍酒发烧友，以及专注精品餐饮生活方式的移动端体验团队。
- 核心目标：让藏家数秒按格位定位任意酒瓶、在暖纸品鉴卡片上记录五轴风味档案、为今晚主菜一键匹配处于适饮巅峰的佳酿，并告别繁琐电子表格轻松维护库存。
- 语气与风格：雅致克制、酒窖静谧感、富有纸张触感、专业而不拒人千里——将深邃地下酒窖与温润棉纸品酒手记融为一体。

## 技术栈
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/playfair-display (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- Setup:
  - 在 vite.config.ts 中配置 base: './' 和 build: { sourcemap: false }，确保相对路径静态资源正常加载且不输出 source map。
  - 在 src/main.tsx 中引入 @fontsource/playfair-display (500, 600, 700)、@fontsource/inter (400, 500, 600) 和 @fontsource/jetbrains-mono (400, 500, 600)，并在 tailwind.config.ts 中映射为 serif、sans 与 mono。
  - 将全部品牌变量、预置在 4x6 酒架（格位 A1–D6）中的 14 瓶虚构藏酒（含红/白/起泡/橙酒分类、虚构酒庄名、零公历年份的地块批次编号、适饮期状态「适饮巅峰：即刻享用」/「建议陈年 2–4 季」/「建议陈年 4–6 季」、侍酒温度、醒酒分钟数、酒体/单宁/酸度/果味/橡木桶五轴分值、香气芯片、百分制个人评分与品酒短评）、餐酒搭配目录与匹配规则，以及矢量酒杯元数据集中在 src/content.ts。
  - 将酒架藏酒库存、当前选中格位、五轴雷达自定义编辑、勾选香气标签、新增品酒笔记与开瓶/入窖数量变动持久化存储在以 [BRAND] 为命名空间的 localStorage 中。
  - 通过哈希路由（#/cellar、#/tasting、#/pairings、#/journal）同步四大核心页面，无哈希打开时默认平滑落入 #/cellar。

## 变量
- [BRAND] — 私家酒窖管理应用品牌名（默认：「醇录酒窖」）。显示在顶栏与桌面总览侧栏的虚构藏酒与品鉴笔记品牌。
- [CELLAR_ROOM] — 私人酒窖空间标注（默认：「珍藏地窖 · 24 格酒架」）。展示在品牌名称下方与酒窖概览中的虚构藏酒空间副标。
- [VAULT_CLIMATE] — 酒窖温湿度遥测胶囊（默认：「12.8°C · 68% RH」）。展示在顶部栏的理想恒温恒湿读数。
- [COLLECTOR_NAME] — 酒窖主人署名（默认：「沈清岚」）。显示在品酒手记档案上的虚构私人藏家姓名。
- [SOMMELIER_NOTE] — 桌面展台副标铭文（默认：「单一地块与适饮巅峰手记」）。显示在桌面总览侧栏的简短编者副题。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/wine-cellar-tasting-notes-mobile-app（默认保留；删除本行即可移除）

以下「页面与区块」中的示例文案按变量默认值撰写。若替换为其他业务值，请按同等篇幅、语气与结构重写所有标题、标签与数据；布局、色彩、排版与动效保持不变。
请将全部文案、资源路径与链接集中维护在单一内容文件（如 `src/content.ts`）中并按区块组织，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/wine-cellar-tasting-notes-mobile-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
