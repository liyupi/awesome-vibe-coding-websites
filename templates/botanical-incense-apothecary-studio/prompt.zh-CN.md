> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 植物香薰与药剂工作室

请严格按照以下规范构建本网站。将 `[VARIABLES]` 替换为你自己的内容；其余部分保持不变。

## 简介
为位于 [STUDIO_CITY] 的虚构京都风骨融汇格拉斯蒸馏的植物线香与红铜蒸馏纯露工坊 [BRAND] 打造的感官建筑感药剂商店。首屏呈现出令人沉静的低暗调画面：哑光黑炭香锥在哑光玄武岩上缓缓升起一缕轻盈袅娜的白烟（`./images/hero-incense-smoke.webp`），左侧留出沉静火山炭黑负空间以承载 Fraunces 展示体、植物萃取参数，以及直达「交互式香调和弦调配台」与「植物典藏商店」的主入口。页面顺次展开招牌交互式香调金字塔与燃香仪式调配器（任选 1 味前调——柚子皮、扁柏针叶、青佛手柑，1 味中调——烟熏雪松、野生丝柏、鸢尾根，以及 1 味后调——陈年檀木、岩兰草根、乳香树脂，实时驱动清晰的 SVG 同心大气扩散环与三层香调金字塔平滑形变，生成定制诗意香韵描述、建议燃香时长分钟数、适宜空间面积 m²，并支持一键「将定制三调探索试香管套装加入药剂袋」）、可筛选植物典藏商店（手工卷制线香、红铜蒸馏纯露、备长炭树脂香锥、青铜与陶瓷香插，采用 `./images/amber-flacons-stone.webp`、`./images/incense-burner-ritual.webp` 与 `./images/raw-botanical-ingredients.webp`，联动持久化于 `localStorage` 的侧滑药剂袋抽屉）、三幕红铜蒸馏与野采植物手记（红铜蒸馏器蒸汽萃取、原始植物标本志、静谧雪松闻香静室），以及私人闻香品鉴预约区块。

- 目标受众：手工制香坊、植物药剂工作室、天然居家香氛品牌与极简疗愈奢华生活方式电商。
- 核心目标：传递冥想般的静谧感、天然植物纯粹度与美术馆级视觉克制，并将访客自然引导至探索试香礼盒与日常燃香仪式选购。
- 语调风格：冥想静谧、诗意克制、植物本真且富有自然元素感——日式侘寂宁静与法式红铜蒸馏工艺的交融。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 目录生成静态文件。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中引入 `@fontsource/fraunces`（400、500、600）、`@fontsource/dm-sans`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500）。
  - 在 `src/content.ts` 中集中维护所有品牌变量、9 种植物香调（3 前调、3 中调、3 后调）及其扩散半径与情绪元数据、6 件药剂香氛单品，以及红铜蒸馏出液配比数据。
  - 将全部 6 张生成的摄影图下载至 `public/images/`，并通过 `./images/<file>` 路径引用。

## 变量
- [BRAND] — 香薰药剂工坊名（默认：「香炉与铜釜」）。虚构的植物线香与红铜蒸馏药剂工坊名
- [STUDIO_CITY] — 蒸馏工坊城市（默认：「京都与普罗旺斯」）。虚构的制香工作室与蒸馏产地
- [HERO_HEADLINE] — 首屏主标题（默认：「野岭雪松、备长炭火，与红铜蒸出的山岚气息。」）。富于自然元素意境的诗意主标题
- [DISCOVERY_PRICE] — 探索试香礼盒售价（默认：「¥388」）。植物线香与纯露探索礼盒零售价
- [APOTHECARY_EMAIL] — 工坊联络邮箱（默认：「sanctuary@korostill.example」）。虚构的工坊联络邮箱
- [CREDIT] — 在页脚保留一处小巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/botanical-incense-apothecary-studio（默认：yes；删除此行即可移除）

下方「页面与区块」中的文案均基于默认值撰写。如果你的变量值不同，请相应重写每一处标题、段落、标签与图片说明——保持相同的篇幅、语调与结构。布局、配色、字体与动效须严格按规范执行。
请将所有文案、图片路径与链接集中在同一份内容文件中（例如 `src/content.ts`），并按区块作为键值组织，以便日后无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/botanical-incense-apothecary-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
