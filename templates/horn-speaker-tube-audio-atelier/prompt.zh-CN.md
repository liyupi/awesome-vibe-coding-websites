> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 号角音箱与电子管音频工坊

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
为 [BRAND] 打造的温润发烧级手工艺旗舰网站——一家位于 [STUDIO_CITY] 的虚构号角扬声器与真空管功放工坊。首屏在金黄暮色雪松听音室中展开，以一座体量恢宏的油饰胡桃木与叠层波罗的海桦木指数号角扬声器（./images/hero-birch-horn-speaker.webp）为视觉锚点，左侧沉静的烟熏胡桃木负空间承托 Fraunces 衬线展示标题、101dB 灵敏度读数，以及直达「交互式听音室声学配置器」与「试听档案抽屉」的主操作按钮。页面依次呈现：标志性的交互式听音室声学与电子管配对配置器（拖动听音室面积 18–65 m² 滑块，挑选号角架构「紧凑同轴 96dB / 参考级桦木曳物线 101dB / 双低音励磁 104dB」，选择功放拓扑「300B 8W 单端甲类 / 2A3 3.5W 直热三极管 / KT88 28W 推挽」，并切换木皮饰面「油饰胡桃木 / 烟熏橡木 / 原色波罗的海桦木」，实时刷新 SVG 28Hz–22kHz 频响曲线与水平指向性扩散图、动态声压余量 SPL dB、灵敏度效率、手工排期周数及定制对箱估价，支持保存至以 localStorage 持久化的侧滑「听音档案抽屉」）、三幅工艺与金工专著画卷（微光炽热的 300B 直热三极管灯丝、纯银点对点搭棚焊接、叠层桦木号角喉管木工）、级进式音量衰减器与东京-哥本哈根听音沙龙区块（./images/stepped-attenuator-panel.webp 与 ./images/japanese-listening-salon.webp）及 4 阶段 120 小时煲机校声规程，最后以私享听音预约底栏收束。

- 目标受众：定制高保真扬声器制造商、发烧级电子管功放工坊、黑胶听音酒吧建筑师及高端声学手工艺品牌。
- 目标：传递直热三极管的温润亲密感、手工层压声学木艺与精密搭棚电子工艺，将发烧友与空间建筑师转化为按房间声学匹配的试听预约档案。
- 调性：温润、静谧、共鸣丰满、模拟级精准——东京爵士喫茶的私密氛围与丹麦细木工美学的融合。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 生成静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中引入 @fontsource/fraunces (400, 500, 600)、@fontsource/dm-sans (400, 500, 600) 以及 @fontsource/jetbrains-mono (400, 500)。
  - 将所有品牌变量、3 款号角架构、3 种电子管功放拓扑、3 种实木贴面饰面、SVG 频响曲线采样点、3 套参考系统及 4 个工坊校声阶段统一收纳在 src/content.ts 中。
  - 将全部 6 张生成摄影图下载至 public/images/ 并通过 ./images/<file> 相对路径引用。

## 变量
- [BRAND] — 音频工坊名称（默认值：「响木喫茶声学」）。虚构日丹风格号角音频工作室名称
- [STUDIO_CITY] — 工坊所在城市（默认值：「京都 & 奥胡斯」）。虚构号角与电子管工坊城市
- [HERO_HEADLINE] — 首屏主标题（默认值：「桦木声学号角，专为单端三极管温润之声校音。」）。富有感染力的声学工艺主标题
- [SYSTEM_BASE] — 系统起始价（默认值：「€14,800」）。定制号角对箱或合并式 300B 系统的起始价格
- [STUDIO_EMAIL] — 听音室预约邮箱（默认值：「listening@klangkissa.example」）。虚构工坊联系邮箱
- [CREDIT] — 在页脚保留一个轻量的「Template by VibeFather」链接指向 https://vibefather.ai/t/horn-speaker-tube-audio-atelier（默认值：yes；删除此行即可移除）

以下「页面与区块」中的文案基于默认值撰写。若你的变量值不同，请按相同篇幅、语气与结构重写每一处标题、段落、标签和配图描述；布局、色彩、字体与动效保持不变。
请将所有文案、图片路径与链接集中存放在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/horn-speaker-tube-audio-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
