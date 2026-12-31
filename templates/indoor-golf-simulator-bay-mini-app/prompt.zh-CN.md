> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 室内高尔夫模拟器打位预订小程序

请严格按照以下规范构建本网站。将 [VARIABLES] 替换为你自己的内容值，其余所有结构、样式与交互保持一致。

## 简介
为位于 [CITY_DISTRICT]（[CLUB_ADDRESS]）的私享室内高尔夫模拟器俱乐部 [BRAND] 打造一款暗黑奢雅、建筑极简风格的移动优先打位预订与挥杆遥测小程序，欢迎会员 [MEMBER_NAME] 并默认搭载虚拟冠军球场 [DEFAULT_COURSE]。会员可直接在交互式程序化 SVG 会所平面图上点选打位（标准雷达打位、左右手双打位、VIP 私享包厢打位），预约实时整点时段，配置虚拟锦标赛球场与球杆租赁/酒廊饮品加购，在交互式 SVG 落点雷达图上剖析个人飞行距离与落点散布遥测数据，并生成持久化存储于 localStorage 的二维码打位通行证。

- 目标受众：私享室内高尔夫俱乐部会员、专注各支球杆飞行距离衔接（Gapping）的进阶业余球手、预订 VIP 包厢的左右手混合球友小队，以及预约晚间模拟挥杆的城市商务人士。
- 核心目标：无需任何后端服务，让会员在手机、平板或桌面端数秒内直观检视实时打位几何布局、完成分时打位与球场酒廊预订、复盘个人落点散布数据并领取免接触二维码入场通行证。
- 语气与气质：暗黑建筑奢感与克制精准——将私密俱乐部款待质感与利落的发射监测仪工程数据融为一体，拒绝喧闹运动酒吧风，零任何真实高尔夫商业品牌名称。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT)、react-dom (MIT)、lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 在 vite.config.ts 中配置 base: './' 与 build.sourcemap: false，确保静态资源在任意子路径下正确加载且不输出 source map。
  - 在 src/main.tsx 中本地引入 @fontsource/cormorant-garamond（字重 500、600、700）、@fontsource/plus-jakarta-sans（400、500、600、700）与 @fontsource/jetbrains-mono（400、500、600）；严禁加载外部 CDN 字体。
  - 在 tailwind.config.js 中扩展会所语义色彩令牌（obsidian、charcoal、slatecard、emerald、brass、ivory、limestone、hazard、hairline）与利落精准的过渡动效。
  - 将全部可编辑俱乐部品牌文案（[BRAND]、[CITY_DISTRICT]、[MEMBER_NAME]、[CLUB_ADDRESS]、[DEFAULT_COURSE]）、6 个带平面几何坐标的模拟器打位、整点排期表、6 座附带 SVG 等高线定义的虚构冠军球场、球杆租赁与酒廊餐饮目录、8 支球杆的挥杆遥测数据集，以及 1 份预置生效中的二维码打位通行证集中保存在 src/content.ts。
  - 在 App.tsx 中使用基于 hash 的客户端路由（#/、#/courses、#/telemetry、#/pass），未知路由回退至 #/，确保静态托管下的深链与刷新永不 404。
  - 将所选打位、日期/时段、时长、虚拟球场与模拟参数、加购清单、新增模拟练习挥杆记录、单位偏好（yds/m）、已确认二维码通行证及音频静音状态持久化至 localStorage 的单版本化键（golf_sim_club_state_v1），并提供容错恢复与重置演示数据功能。
  - 在 src/lib/sound.ts 中实现克制的 Web Audio API 声音合成器，提供轻柔精准的机械微触点击声，以及模拟练习击球时利落闷脆的高尔夫击球声；严禁在首次用户手势前初始化音频，并在顶栏常驻清晰可见的静音切换按钮。
  - 在 src/lib/qr.ts 中实现确定性 SVG 二维码矩阵生成器（25x25 标准定位符、校正符与订单哈希数据模块），使每张二维码打位通行证都能零外部依赖渲染锐利清晰的矢量二维码。
  - 保持 100% 程序化矢量视觉（建筑 SVG 平面图、SVG 球场等高线球洞图、SVG 飞行距离与落点散布雷达图、SVG 弹道轨迹弧线与 SVG 俱乐部徽章），使 dist/ 极致轻量且零图库摄影依赖。

## 变量
- [BRAND] — 室内高尔夫俱乐部名称（默认：「青岭果岭研习社」）。展示于顶栏、侧边导航栏与打位通行证的虚构高端室内高尔夫模拟器俱乐部名称。
- [CITY_DISTRICT] — 俱乐部所在街区与城市（默认：「上海静安寺核心区」）。展示于俱乐部徽标下方与打位预约凭证中的所在区域。
- [MEMBER_NAME] — 会员展示姓名（默认：「陆明轩」）。展示于挥杆遥测档案与预置二维码打位通行证的虚构会员姓名。
- [CLUB_ADDRESS] — 俱乐部街道地址（默认：「延安中路 612 号 · 下沉会所负一层」）。展示于预订确认卡与入场通行证的虚构地址与楼层。
- [DEFAULT_COURSE] — 默认精选虚拟球场（默认：「北风沙丘林克斯球场」）。预约模拟器打位时默认预载的虚构虚拟锦标赛球场。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/indoor-golf-simulator-bay-mini-app（默认：开启；删除本行即可移除）

以下「页面与区块」中的示例文案按默认值撰写。当你更换变量值时，请同步改写每一处标题、段落、标签与配图描述，保持相同的字数体量、语气与结构；布局、配色、字体与动效保持不变。
请将全部文案、图片路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），按区块分键管理，方便后续不改组件即可快速换皮。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/indoor-golf-simulator-bay-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
