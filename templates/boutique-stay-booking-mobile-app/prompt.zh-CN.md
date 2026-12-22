> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 精品民宿预订移动应用

严格按照以下说明构建此网站。仅替换其中的 [VARIABLES] 为你自己的内容，其余细节全部保留。

## 简介
为 [BRAND] 打造的真正响应式、移动优先的精品酒店、设计师木屋与温泉别墅预订 Web 应用（PWA），精选遍布 [REGION] 的建筑美学居所。严格禁止任何假手机边框或设备外壳——浏览器视口本身就是应用界面。在移动端（< 768px）呈现清透明亮的搜索顶栏、可横向滚动的建筑分类胶囊（全部、木屋、海岸、设计阁楼、温泉）、配备 6 张独特建筑实景摄影的精选房源信息流，以及固定底部的 4 标签原生导航栏（探索、行程、心愿单、我的），所有触控热区 >= 44px。在平板与桌面端（>= 768px）优雅切换为左侧精炼导航栏 + 分屏工作区，将精选房源卡片与手绘风格的交互式 SVG 海岸地形图（带实时房价图钉，悬停或点击任一图钉均可双向联动高亮并定位对应房源）并排呈现。点击任意房源可打开内容丰沛的房源详情抽屉/面板，涵盖大幅建筑摄影、建筑亮点、设施网格、原创定制 SVG 编辑风格房东肖像（绝不使用首字母圆圈）、带实时每晚房费 + 清洁费 + 海岸保育税核算的交互式双日期入离日历、入住人数选择器以及「立即预订」按钮；预订成功后自动持久化写入 localStorage，并生成可扫码核验的数字入住登机牌式通行证，包含智能门锁密码、入住时间窗与清晰的 SVG 二维码。

- 目标受众：精品旅宿创业团队、设计别墅集合品牌、旅行产品创始人以及打造精选预订应用或移动优先 PWA 的独立开发者。
- 核心目标：在 390px 移动端与 1440px 桌面端均交付辨识度极高的建筑旅宿体验，提供端到端的真实搜索筛选、地图图钉双向联动、实时费用核算、心愿单持久化与数字入住通行证。
- 语调风格：沐浴日光、宁静雅致、杂志编辑般的旅宿品味与温暖克制的建筑权威感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中引入 @fontsource/fraunces (400, 600)、@fontsource/plus-jakarta-sans (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500)。
  - 将全部文案、变量默认值、6 处建筑美学居所（每处严格 1:1 映射独立摄影图与 SVG 地图坐标）、日历计价规则、预置的待出行行程通行证以及房东档案集中维护在 src/content.ts 中。
  - 将 localStorage 持久化逻辑（预订记录、心愿单 ID、旅人偏好设置）封装隔离在 src/lib/storage.ts 中。
  - 将全部 6 张生成的建筑摄影作品下载至 public/images/ 并通过 ./images/<file> 引用。

## 变量
- [BRAND] — 旅宿预订品牌名（默认：「炉畔栖居」）。虚构精品旅宿应用名称
- [REGION] — 精选旅行目的地（默认：「太平洋与爱琴海沿岸」）。精选目的地海岸带
- [TAGLINE] — 应用发现页副标题（默认：「建筑木屋、海岸阁楼与静谧退隐之所。」）。凝练的编辑风格副标语
- [CURRENCY] — 展示货币符号（默认：「¥」）。每晚房价展示货币符号
- [MEMBER_NAME] — 默认示例旅人姓名（默认：「林清岚」）。虚构已登录示例住客姓名
- [CREDIT] — 在页脚保留一处小号“Template by VibeFather”链接指向 https://vibefather.ai/t/boutique-stay-booking-mobile-app（默认：是；删除此行即可移除）

“页面与区块”中的文案按默认值撰写。若你的变量值不同，请按相同字数、语气和结构重写每一处标题、段落、标签与配图描述。布局、色彩、排版与动效保持原规范不变。
将全部文案、图片路径与链接统一存放在单一内容文件中（例如 `src/content.ts`），按区块键名组织，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/boutique-stay-booking-mobile-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
