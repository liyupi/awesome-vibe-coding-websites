> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 禅墨编辑风商业提案演示文稿

请严格按照下方说明构建本网站。将 [VARIABLES] 替换为你自己的内容，其余细节全部保持不变。

## 简介
一套融合东方静谧与西方建筑理性的 12 页 16:9 文化品牌与空间战略演示文稿，专为位于 [STUDIO_CITY] 的虚构设计事务所与文化旅宿机构 [BRAND] 打造。开篇铺陈于可呼吸的原色未漂宣纸画布（#F5F1E8）之上，以纤细松烟墨线框界、纵向等宽页码索引（01 / 12）、朱砂印泥落款徽章（#C13B2A）与克制的 Cormorant Garamond 衬线展示排版（[DECK_TITLE]）定调。整套演示在 12 张疏朗通透的 16:9 幻灯片间行云流水地展开：(01) 专著封面，配轻盈动态水墨地平线 SVG 与文稿元信息；(02) 文化命题与「静默永恒」的商业价值；(03) 三大支柱品牌架构（空间亭阁、触感器物、聆听沙龙）；(04) 受众与藏家画像，配清爽 SVG 同心圆比例图；(05) 材质与匠艺溯源准则；(06) 空间设计语法（纯 SVG 绘制的不对称两栏建筑立面图）；(07) 交互式文化旗舰店与空间节律模拟器（切换业态：精品茶亭 / 城市设计美术馆 / 多层文化会馆，调节年度策展周期滑块 2–8 场，以及餐饮茶叙面积占比滑块 15%–60%，实时联动更新 SVG 建筑平面分区图、年度访客承载力与坪效收益曲线）；(08) 旗舰空间委托经济学与回本周期桥接图；(09) 品牌体验四重仪轨（初抵、触物、茶席、私藏档案）；(10) 战略拓展三阶段（第一阶段 锚点旗舰 → 第二阶段 姊妹城市 → 第三阶段 专著出版，零公历年份）；(11) 主创团队与空间工艺顾问（印章单字铭记 + 角色职责）；(12) 压轴落款印章、合作联络邮箱（[CONTACT_EMAIL]）与一键打印 PDF 操作。内置完备的演讲者人体工学交互：方向键 / 空格键 / Home / End 快捷键、移动端横滑翻页、底部纤细进度条与页码计数、G 键缩略图总览网格、N 键演讲者备注抽屉（附实时开始/暂停计时器）、F 键全屏切换，以及专属 @media print CSS 精确输出每页一张纯净 16:9 横版幻灯片。

- 受众：向赞助人或合作伙伴进行提案的文化品牌创始人、建筑设计事务所、奢华旅宿总监、美术馆策展人及设计咨询顾问。
- 目标：交付一套非凡、从容、美术馆级的东西方融合交互式演示文稿，彻底跳脱平庸的企业 PPT 模板，同时可干净利落地打印为 16:9 PDF。
- 调性：诗意、克制、从容、建筑感——日式宣纸留白的禅意静谧与现代董事会的清晰理性兼得。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中引入 @fontsource/cormorant-garamond (400, 500, 600)、@fontsource/dm-sans (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 将全部 3 张生成的建筑摄影下载至 public/images/，并通过 ./images/<file> 引用（封面主视觉建筑亭阁 ./images/zen-pavilion-cedar-light.webp、材质与匠艺图版 ./images/sumi-ink-stone-xuan-paper.webp、宾客仪轨与茶室图版 ./images/quiet-tea-salon-stone-vessel.webp）。
  - 将全部 12 页幻灯片文案、核心指标、交互式模拟器预设及演讲备注集中存于 src/content.ts，方便演讲者在几分钟内完成全套定制。
  - 内置专属 @media print 样式表（@page { size: 16in 9in landscape; margin: 0; }），隐藏工具栏与控件，按每页一张整洁输出全部 12 页幻灯片。

## 变量
- [BRAND] — 文化品牌或事务所名称（默认：「墨间筑社」）。虚构的东西方融合文化品牌或建筑事务所名称
- [DECK_TITLE] — 演示文稿主标题（默认：「静默永恒之境」）。简练诗意的编辑风主题标题
- [STUDIO_CITY] — 驻地核心城市（默认：「京都 · 苏黎世」）。展示于封面页的虚构事务所城市
- [TARGET_RAISE] — 资金或预算标题（默认：「$6.4M 旗舰空间专款」）。核心募资或项目预算数字
- [CONTACT_EMAIL] — 合伙人联络邮箱（默认：「atelier@mojian.example」）。尾页展示的虚构联络邮箱
- [CREDIT] — 在页脚保留一个低调的「Template by VibeFather」链接，指向 https://vibefather.ai/t/zen-ink-editorial-business-deck（默认：保留；删除此行即可移除）

下方「页面与区块」中的文案均基于上述默认值撰写。如果你的变量值不同，请相应重写所有标题、段落、标签与图片说明——保持相同篇幅、调性与结构。布局、配色、字体与动效则保持原样不变。
请将所有文案、图片路径与链接集中保存在单个内容文件（例如 `src/content.ts`）中并按区块索引，方便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/zen-ink-editorial-business-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
