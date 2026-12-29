> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 精品影院选座与影厅小食小程序

严格按照以下说明构建本网站。将 [VARIABLES] 替换为你自己的内容；其余全部保持不变。

## 简介
面向 [DISTRICT] 的 [BRAND] 打造的移动优先精品影院排片选座、弧形影厅座位图、座内手作小食点单与互动撕票数字票根小程序。在 640px 及以下视口呈现贴边原生移动端外壳，在桌面端则置于利落的无品牌建筑感移动端展示框架中，并同步展示实时订单遥测。

- 受众：独立影院运营者、影展策展人、打磨高质感移动购票流程的产品设计师，以及文化放映空间。
- 目标：让观众浏览今晚精选片单，在弧形银幕声场下挑选最佳视野座位，一键加购座内直送手作小食并享套餐立减，并在本地持久化保存可互动撕开的电子入场票根。
- 语气：暗夜编辑风影院气质结合克制的战术仪表盘感——私密、从容、精准且富有触觉反馈。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build.sourcemap: false，确保在任意子路径静态托管下正常运行且不产出 source map。
  - 在 src/main.tsx 中本地引入 @fontsource/cormorant-garamond (500, 600, 700)、@fontsource/plus-jakarta-sans (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500, 600)。
  - 将影院品牌信息、片单排期、影厅座位图布局、小食菜单、套餐优惠与默认票根数据集中管理在 src/content.ts 中，修改变量即可整体替换内容。
  - 在 src/utils/audio.ts 中实现轻量 Web Audio 合成音效工具（首次用户手势后懒加载解锁 AudioContext，选座播放清脆微机械咔嗒声、加购套餐播放柔和提示音、撕票播放轻微纸张撕裂噪声音效，并配持久化静音/开启开关）。
  - 将已选座位、小食购物车、当前场次、音效偏好与已出票电子票根以品牌命名空间键持久化至 localStorage。

## 变量
- [BRAND] — 影院名称（默认：「光屿影院」）。虚构的精品影院或放映馆名称。
- [DISTRICT] — 街区或场馆片区（默认：「港湾艺术区」）。显示在顶栏与票根上的虚构城市街区。
- [SCREEN_FORMAT] — 招牌放映制式（默认：「弧声场 35mm」）。虚构的声学或放映制式名称（严禁使用任何真实商业商标）。
- [MEMBER_TIER] — 会员通行等级（默认：「夜航影迷卡」）。显示在电子票根上的虚构会员等级徽章。
- [HERO_FILM] — 主推放映片名（默认：「玻璃子午线」）。首次加载默认选中的虚构电影片名。
- [CREDIT] — 在页脚保留一行小号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/boutique-cinema-snack-seat-mini-app（默认：保留；删除本行即可移除）

以下「页面与区块」中的示例文案按默认值编写。若你的变量值不同，请按相同长度、语气与结构重写所有标题、段落、标签与画面文案。布局、配色、字体与动效保持不变。
请将全部文案、素材路径与链接集中放在单一内容文件（如 `src/content.ts`）中并按区块索引，方便后续在不改组件代码的前提下替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/boutique-cinema-snack-seat-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
