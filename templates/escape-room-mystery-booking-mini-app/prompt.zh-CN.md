> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 沉浸式密室悬疑预约小程序

严格按照以下规范构建本网站。将文中的 [VARIABLES] 替换为你的目标内容；其余结构、配色、排版与交互细节保持不变。

## 简介
为位于 [CITY] [DISTRICT]、由剧情总导演 [DIRECTOR] 主理的实景悬疑密室剧场 [BRAND]，打造一款暗黑电影感奢华风格的移动优先预约与组队拼车 Web 应用。访客可通过可交互的程序化四维遥测雷达（逻辑推理、惊悚张力、沉浸氛围、体能动线）深度检视 5 大原创实景主题密室，预约相对场次或实时加入开放车队空位，自定义并下载带程序化 SVG 二维码的数字悬疑邀请函，浏览与录入通关速通榜记录，并通过 localStorage 管理全部预约——在手机、平板与桌面端原生自适应呈现，绝不使用任何伪造手机边框。

- 目标受众：在 [CITY] 预订沉浸式密室剧场场次的解谜爱好者、约会双人组、寻找拼车队友的单人玩家以及小型同行小队。
- 核心目标：以暗夜剧场级奢华质感营造强烈代入感，同时让密室维度对比、实时拼车选座与数字二维码通行证分享在任意屏幕上皆顺手流畅。
- 语气风格：暗夜、悬疑、鎏金档案袋式奢华——宛如私人维多利亚融合装饰艺术风格的推理结社手册，配以利落的等宽遥测数据与富有剧场质感的交互反馈。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cinzel (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 初始化配置：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }，确保全部静态产物通过相对路径稳定解析。
  - 在 src/main.tsx 中引入自托管 Fontsource CSS：@fontsource/cinzel（500、600、700）、@fontsource/plus-jakarta-sans（400、500、600、700）与 @fontsource/jetbrains-mono（400、500、600）。严禁外部 CDN 字体。
  - 将全部密室背景剧情、四维雷达评分、场次排期、拼车车队大厅、侦探专长角色、速通榜记录与初始预置预约集中保存在类型清晰的单文件 src/content.ts 中，并按模板变量参数化。
  - 创建独立的 src/storage.ts 持久化模块封装 localStorage（带安全 JSON 容错）及充实的初始演示数据（1 张待启用的数字悬疑通行证、5 支开放招募车队、10 条速通榜通关记录），确保每个路由首次进入均内容丰满。
  - 创建纯代码 src/sound.ts 模块，基于 Web Audio API 实时合成轻柔的机械锁芯拨动声与温润黄铜锁扣确认音（仅在首次用户交互后惰性初始化，并在顶栏/侧栏提供显式静音开关，零外部音频文件）。
  - 采用与 window.location.hash 同步的哈希路由（#/、#/squads、#/pass、#/records），空哈希或未知路由默认回退至 #/。
  - 全部视觉核心纯代码实现：程序化 SVG 建筑与机械密室海报插画、支持对比叠层的可交互四维 SVG 雷达图、确定性 21x21 SVG 二维码矩阵生成器，以及基于本地 HTML Canvas 的高分 PNG 通行证导出，零外部图片请求。

## 变量
- [BRAND] — 密室剧场名称（默认：「密匣剧场」）。展示于顶部刊头、侧边导航栏与金属质感通行证的虚构悬疑密室剧场名称。
- [CITY] — 剧场所在城市（默认：「上海」）。密室剧场运营所在城市。
- [DISTRICT] — 剧场所在片区（默认：「西岸地窖剧场」）。用于大堂签到指引与邀请通行证的虚构街区或地下金库地标。
- [DIRECTOR] — 剧情总导演（默认：「沈砚知」）。署名于密室档案与剧场手记的虚构总策划/主创导演。
- [CURRENCY] — 货币显示代码（默认：「CNY」）。用于单人票价与包场合计的三位货币代码（USD、EUR、GBP、CNY）。
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」链接至 https://vibefather.ai/t/escape-room-mystery-booking-mini-app（默认：开启；删除本行即可移除）

「页面与区块」中的示例文案均基于默认值撰写。若你修改了变量值，请同步改写所有标题、正文、标签与文案使其契合新设定——保持相近长度、语气与结构；布局、色彩、字体与动效严格维持不变。
将全部文案、图片路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块分键组织，便于后续无需修改组件代码即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/escape-room-mystery-booking-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
