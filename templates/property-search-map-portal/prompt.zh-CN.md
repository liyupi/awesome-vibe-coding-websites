> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 房产搜索地图门户

请严格按照以下说明构建本网站。将 [VARIABLES] 替换为你自己的内容；其余部分保持不变。

## 简介
一个房源搜索门户网站：采用分屏列表与地图视图（地图由代码绘制，带价格图钉与聚合点）；筛选条件实时同步到 URL；房源详情页包含图库、房屋参数、历史价格折线图、学校与通勤卡片以及月供估算器；支持收藏房源与保存搜索条件，并提供预约看房表单。内置 40 套虚构房源，配图为同一组实景拍摄的室内外照片，不含门牌号或标牌。配色以纯白、深青绿 #0F4C5C、珊瑚橙图钉 #FF6F59 与暖沙色 #F4E9D8 为主。

- 受众：希望不依赖第三方地图服务就能打造顺畅找房体验的独立房产经纪机构与房产科技初创团队，以及正在构建房源搜索产品的开发者。
- 目标：让访客在数秒内筛选四十套房源，打开详情页，估算每月还款额并提交看房预约。
- 语调：冷静、务实，如同专业经纪人写来的一封邮件：呈现价格、面积与通勤分钟数，绝不使用夸张的地产营销感叹语。

## 技术栈
- 框架：Vite 6 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：motion (MIT)、lucide-react (ISC)、@fontsource-variable/source-serif-4 (OFL-1.1)、@fontsource-variable/public-sans (OFL-1.1)、@fontsource/dm-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - vite.config.ts：设置 base 为 './'，build.sourcemap 为 false，且不将 src/ 下任何文件复制到 dist/。
  - tailwind.config.js：扩展色彩 teal #0F4C5C、tealSoft #E3EEF0、coral #FF6F59、sand #F4E9D8、white #FFFFFF、ink #14252B、muted #5A6B70、line #E3E8E6、park #DCE8D4、water #BFDCE2；字体族 display 为 'Source Serif 4 Variable'，sans 为 'Public Sans Variable'，mono 为 'DM Mono'。
  - src/components/Map.tsx 以单个内联 SVG（viewBox 为 1000 700）渲染地图：暖沙色街区、白色道路、一条水域带、三块公园轮廓以及来自 src/data/map.ts 的社区名称；图钉为按房源 x、y 定位的 SVG 分组。平移与缩放通过单个分组的 transform 实现，并做边界钳制，防止地图被拖出视口。
  - 轻量 hash 路由读取 location.hash；搜索路由将筛选参数保存在 hash 查询串中（#/search?price=300-800&beds=3&type=house&sort=newest&neigh=larchmont）。src/lib/params.ts 通过 history.replaceState 在筛选条件与查询串之间双向转换，支持收藏书签与分享链接。
  - src/data/seed.ts 存放 40 套房源、社区、学校与通勤线路数据；src/store/usePortal.ts 以 reducer 管理筛选条件、缩放、选中状态、收藏房源与已存搜索，并将收藏与已存搜索持久化到 localStorage 的 [BRAND_SLUG]-portal 键下（其中 [BRAND_SLUG] 为 [BRAND] 小写并连字符化后的标识）。
  - src/lib/mortgage.ts 以纯函数导出月供计算逻辑；历史价格折线图依据房源历史记录用内联 SVG 绘制。
  - 全部文案、房源、筛选选项、看房时段与表单标签均以类型化对象存放在 src/content.ts 与 src/data/seed.ts 中；组件内绝不硬编码文案。

## 变量
- [BRAND] — 门户名称（默认值：「暖栖找房」）
- [CITY] — 所在城市（默认值：「清川城」）
- [AGENT_NAME] — 带看经纪人姓名（默认值：「沈清岚」）
- [CREDIT] — 在页脚保留一个轻量的「Template by VibeFather」链接，指向 https://vibefather.ai/t/property-search-map-portal（默认值：yes；删除本行即可移除）

「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请按相同的长度、语调与结构重写所有标题、段落、标签与视觉内容；布局、配色、字体与动效保持原样。
请将全部文案、图片路径与链接统一存放在单个内容文件中（例如 `src/content.ts`），按区块键名组织，方便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/property-search-map-portal?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
