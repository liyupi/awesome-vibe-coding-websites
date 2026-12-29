> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 晨捕海鲜与手作肉铺冷链直配小程序

请严格按照以下规范构建本网站。将其中的 [VARIABLES] 替换为你自己的值，其余布局、样式与交互保持不变。

## 简介
打造 [BRAND]——源自 [PORT_MARKET]、由 [HEAD_FISHMONGER] 亲选主理的移动优先手作晨捕海鲜与精品肉铺配送小程序，以 [SIGNATURE_CUT] 领衔每日小批上新，全程由 [COLD_TEMP] 保温冷链木箱直配到家。在 <=640px 移动端视口下以 100% 满屏原生小程序呈现、无任何多余外框；在桌面端（>640px）则以极简暖纸有机建筑感移动视口壳层搭配同步冷链货箱账本侧栏呈现。核心流程涵盖配定制编辑风木刻 SVG 插画与实时余量计数的小批鲜货卡、自定义克重与鱼贩/肉铺刀工处理配置台、保温冷链相对配送时段选择器，以及按货箱内食材动态匹配且支持份数缩放的主厨食谱卡——全部状态持久化至 localStorage，零外部请求且全程零日历日期。

- 目标受众：订购当日船捕海鲜与干式熟成精品肉类的家庭厨师、上线直连冷链小程序的独立鱼贩与草饲肉铺，以及偏好暖纸有机编辑风电商美学的 UI 开发者。
- 核心目标：让食客查看带实时批次数余量的清晨渔获与牧场熟成好肉，按需定制克重与刀工切配，选定保温冷链送达时段，并在一分钟内解锁专属主厨烹饪食谱卡。
- 语气风格：温润原浆暖纸质感、有机手作鲜市烟火气、克制美食杂志印刷编排、质感棉绳分割线与可信赖的冷链精度。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build: { sourcemap: false }`，确保相对静态资源路径正确解析且不生成 source maps。
  - 在 `src/main.tsx` 中引入 `@fontsource/fraunces`（500、600、700）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（500、600、700），并在 `tailwind.config.ts` 中分别映射为 display、sans 与 mono。
  - 在 `src/content.ts` 中集中维护全部品牌变量（[BRAND]、[PORT_MARKET]、[HEAD_FISHMONGER]、[COLD_TEMP]、[SIGNATURE_CUT]）、6 款带渔船/牧场溯源、实时库存、克重档位与刀工切配选项的小批海鲜与手作肉品、4 档相对冷链配送时段及 3 份支持份数缩放的配套主厨食谱。
  - 将货箱已选品项、自定义克重档位、刀工处理勾选项、肉铺备注、所选冷链配送时段、门前交接方式、食谱份数、已勾选厨房常备调料及已确认发货印章按 [BRAND] 为键持久化至 localStorage。
  - 通过哈希路由（`#/catch`、`#/prep`、`#/delivery`、`#/recipe`）同步 4 个核心视图，无哈希打开时默认平滑进入 `#/catch`。

## 变量
- [BRAND] — 海鲜与手作肉铺直配品牌名（默认：「潮汐鲜匣」）。虚构手作晨捕海鲜与精品肉铺冷链直配品牌。
- [PORT_MARKET] — 码头档口或肉铺案台位置（默认：「潮水码头 · 7 号档口」）。显示在吸顶顶栏与冷链发货印章上的简短虚构海岸市集档位。
- [HEAD_FISHMONGER] — 首席鱼贩与手作屠夫姓名（默认：「主理鲜师 林诺拉」）。展示于清晨渔获横幅与配套主厨食谱卡的虚构选品主理人。
- [COLD_TEMP] — 冷链保温箱实时温标（默认：「1.5°C 鲜温冷链」）。显示于顶栏与配送页的保温冷链状态徽章。
- [SIGNATURE_CUT] — 今日领衔渔获与鲜肉亮点（默认：「野生帝王鲑 · ¥188」）。在编辑风首屏横幅与总览侧栏高亮呈现的主打鲜品。
- [CREDIT] — 在页脚保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/fresh-seafood-butcher-box-mini-app（默认：保留；删除此行可移除）

以下「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、语气和结构改写每一处标题、段落、标签与图示；布局、配色、字体与动效严格保持不变。
请将全部文案、素材路径与链接集中存放在单个内容文件（如 `src/content.ts`）并按区块键名组织，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/fresh-seafood-butcher-box-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
