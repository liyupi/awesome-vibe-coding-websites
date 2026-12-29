> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 新年酒店天台跨年晚宴预订网站

请严格按照下方规范构建本网站。用你的实际信息替换其中的 [VARIABLES]，其余所有结构、配色、排版与交互细节保持不变。

## 简介
面向 [HOTEL_NAME] 旗下 [BRAND] 的暗奢五星级酒店天台跨年晚宴（New Year Eve）席位预订旗舰网站。站点包含由程序实时绘制的 Canvas2D 夜景海港天际线与香槟金烟花首屏、永不过期的午夜盛典倒计时、博物馆级交互式建筑 SVG 天台露台平面图（内含 14 个可点击的前排天际线餐桌、香槟包厢与火塘沙发席位，实时展示余位状态与动态烟花视线扇区）、交互式五道式品鉴菜单与侍酒师珍藏配酒升级配置器、带顶部静音开关的 Web Audio 水晶轻碰音效反馈、localStorage 本地预订持久化、离线可下载的 2x PNG VIP 二维码餐桌通行证，以及单文件 `src/content.ts` 极速换皮架构，全站零硬编码公历年份与具体日期。

- 目标受众：预订高端跨年天台晚宴餐桌与私密露台包厢的五星级酒店宾客、伴侣、企业接待主办方及欢聚宾客团体。
- 核心目标：让高价值酒店宾客直观查看每张天台餐桌的烟花观赏视角，自由定制品鉴菜单与珍藏配酒升级并实时核对透明明细报价，一键签发并离线下载 2x PNG VIP 二维码餐桌通行证，全面提升转化率。
- 整体调性：建筑感五星级夜间奢华款待美学——从容、细腻、烛光摇曳且线条凌厉，如同一封压印拉丝黄铜请柬与私人礼宾台的结合。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态文件输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 初始化与工程配置：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保所有资源使用相对路径加载，且不向 `dist/` 输出 Source Map。
  - 在 `src/main.tsx` 中引入 `@fontsource/cormorant-garamond`（字重 400、500、600、700）、`@fontsource/plus-jakarta-sans`（字重 400、500、600、700）与 `@fontsource/jetbrains-mono`（字重 400、500、600），并在 `tailwind.config.js` 中分别映射到 `font-serif`、`font-sans` 与 `font-mono`。
  - 将全部场地标识、入席时段、SVG 天台餐桌定义（坐标、分区、可容纳人数、烟花视线方位角、余位状态、定价）、膳食风味品鉴菜单、侍酒师配酒增项、晚宴节目单及礼宾问答集中维护于单一强类型模块 `src/content.ts`，实现五分钟快速换品牌。
  - 在 `src/lib/sound.ts` 中实现零依赖的程序化 Web Audio 合成器：仅在首次用户交互后惰性初始化，合成柔和的水晶杯轻碰声、细腻的黄铜刻度轻响与温润的预订确认和弦，并由顶部导航栏可见的静音开关统一控制。
  - 在 `src/lib/passExport.ts` 中实现零依赖的确定性几何二维码矩阵生成器与 1600x900 2x PNG Canvas2D VIP 餐桌通行证导出器；绘制前严格等待 `document.fonts.ready`，确保自托管字体在离线画布中清晰渲染且零跨域污染。

## 变量
- [BRAND] — 天台酒廊名称（默认：「奥瑞利亚云端酒廊」）。虚构五星级高空天台酒廊或观景露台名称。
- [HOTEL_NAME] — 所属奢华酒店名称（默认：「奥瑞利亚臻选大酒店」）。主办跨年天台晚宴的虚构五星级酒店名称。
- [CITY_VIEW] — 楼层高度与天际线朝向（默认：「南港观景露台 · 48 层」）。展示在首屏与餐桌通行证上的简短建筑方位标识。
- [GALA_TITLE] — 首屏社论主标题（默认：「海港华灯之上的午夜盛典」）。简洁典雅、永不过期的跨年夜主题标题，不含公历年份。
- [PRIMARY_CTA] — 主预订按钮文案（默认：「甄选您的露台席位」）。礼宾导向的预订行动号召文案。
- [CURRENCY] — 货币符号前缀（默认：「¥」）。显示在每位宾客及每桌定价之前（如 $、€、£、CHF、¥）。
- [CREDIT] — 在页脚保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/new-year-hotel-rooftop-booking-site（默认：保留；删除此行可移除）

「页面与区块」中的示例文案均基于默认值撰写。若你替换了上述变量，请按同等篇幅、调性与结构改写全部标题、段落、标签与文案；布局、配色、字体与动效规范保持不变。
将所有页面文案、资源路径与链接统一集中到一个内容文件（例如 `src/content.ts`）并按区块键名组织，方便后续不改组件即可快速替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/new-year-hotel-rooftop-countdown-booking?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
