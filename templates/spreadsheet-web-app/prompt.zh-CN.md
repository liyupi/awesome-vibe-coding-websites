> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 电子表格 Web 应用

严格按照以下说明构建该网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 构建一款可编辑的电子表格应用，内置包含三张工作表的实用 [WORKBOOK] 文件，打开时默认展示已填充数据的销售表。

- 目标受众：需要追踪销售额、原料成本与毛利率的烘焙坊店主及小型经营者。
- 核心目标：可将任意汇总数追溯至其来源，修改任意输入项即可立即看到关联汇总结果同步更新。
- 语气风格：务实的簿记表达风格，使用简明扼要的中文标签。

## 技术栈
- 框架：Vite + React
- 样式：CSS
- 依赖库：React (MIT)、Vite (MIT)
- 构建：`npm run build` → 在 `dist/` 生成静态文件。无后端、无服务端代码、无外部 API。
- 配置要求：
  - 使用相对 Vite base 路径、保留 lockfile，且生产构建不生成 source map。
  - 将本地持久化与文件导入/导出逻辑封装在单个适配器模块之后。

## 变量
- [BRAND] — 烘焙坊名称（默认：「橡折烘焙坊」）。显示在左侧栏的工作簿所有者名称。
- [WORKBOOK] — 工作簿标题（默认：「烘焙账本」）。文档主标题。
- [PRODUCT] — 主推产品（默认：「芝麻乡村欧包」）。销售表中的首条产品。
- [CREDIT] — 在页脚保留一个低调的「Template by VibeFather」链接，指向 https://vibefather.ai/t/spreadsheet-web-app（默认：开启；删除本行即可移除）

「页面与区块」中的文案均按默认值编写。如果你的变量值不同，请按相同长度、语气与结构重写每一处标题、段落、标签与视觉内容。布局、配色、字体与动效保持不变。
将所有文案、图片路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/spreadsheet-web-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
