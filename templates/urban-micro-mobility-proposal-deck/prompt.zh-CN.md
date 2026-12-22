> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 城市微出行提案演示文稿

请严格按照以下规范构建本网站。将 [VARIABLES] 替换为你自己的内容，其余全部保持不变。

## 简介
为 [BRAND] 打造的 10 页 16:9 交互式市政与投资者提案演示文稿，围绕向 [CITY_TARGET] 部署 [BIKE_MODEL] 有桩微出行网络展开（[HERO_METRIC]）。兼具北欧公交导视般的清晰明快，并内置三页深度交互演示（城区车队潮汐调度模拟器、可点击硬件结构透视图、实时 CO2 减排与公交经济性测算模型）以及完整演示操控体验。

- 目标受众：城市交通委员会官员、市政可持续发展总监及气候科技风险投资人。
- 目标：在一套交互式演示中，清晰论证无乱停乱放的有桩街区融合、零赤字潮汐调度运营以及可核验的市政碳减排效益。
- 语气风格：哥本哈根市政乐观主义——明朗、务实、基础设施级可靠度与全民可读性。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，确保 dist/index.html 始终输出相对路径 ./assets/...
  - 在 src/main.tsx 中本地引入 @fontsource/plus-jakarta-sans (500, 600, 700, 800)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500, 600)
  - 将全部幻灯片文案、8 枢纽城区车桩遥测数据集、电单车透视规格、CO2 计算公式参数及演讲者备注集中保存在 src/content.ts 中，并关联 [BRAND]、[BRAND_SLUG]、[CITY_TARGET]、[BIKE_MODEL] 与 [HERO_METRIC]
  - 在 src/index.css 中配置专用 @media print 打印样式表，隐藏交互工具栏/弹窗/演讲备注，并以精确的 16:9 横向页面尺寸配合 break-after: page 输出全部 10 页幻灯片

## 变量
- [BRAND] — 微出行运营商名称（默认值：「骑格出行」）。虚构城市微出行品牌
- [BRAND_SLUG] — 小写域名标识（默认值：「velogrid」）。用于联系邮箱
- [CITY_TARGET] — 拟部署示范城区（默认值：「滨江地铁走廊」）。虚构市政片区名称
- [BIKE_MODEL] — 旗舰电助力单车型号（默认值：「VG-4 光伏锁桩通勤车」）。演示文稿主打的硬件车型
- [HERO_METRIC] — 核心市政成效实证（默认值：「替代 38% 的 5 公里内私家车出行」）。首屏核心证明指标
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/urban-micro-mobility-proposal-deck 的小型「Template by VibeFather」署名链接（默认值：yes；删除此行即可移除）

「页面与区块」中的文案均按默认值编写。若你使用了自定义变量值，请同步改写所有标题、段落、标签与画面文案——保持相近长度、语气与结构；布局、配色、字体与动效保持原规范不变。
请将全部文案、图片路径与链接集中存放于单一内容文件（例如 `src/content.ts`），按区块键值索引，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/urban-micro-mobility-proposal-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
