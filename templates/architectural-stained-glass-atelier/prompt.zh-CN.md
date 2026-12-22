> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 建筑彩绘玻璃工作室

严格按照以下规范构建此网站。请将 [VARIABLES] 替换为你自己的内容，其余设计与结构保持不变。

## 简介
专为位于 [STUDIO_CITY] 的虚构口吹古法彩绘玻璃与铅条光墙工作室 [BRAND] 打造的通透现代主义建筑玻璃专著官网。首屏置身于阳光充盈的白色石灰岩美术馆空间，以一座宏伟的几何琥珀、气泡透明与钴蓝铅条玻璃光墙为视觉核心，在浅色石材地面投射出澄澈棱镜光斑（./images/hero-architectural-stained-glass.webp），左侧保留宁静的灰泥墙负空间，承托 Instrument Serif 展示排印、自然光透射率参数以及直达「交互式日光立面工作室」与「委托方案档案抽屉」的主入口。整站自然衔接：标志性交互式「建筑日光与铅条立面工作室」（自由选择幕墙几何构造：竖向凹槽高窗 / 非对称竖梃网格 / 同心圆穹顶徽章，挑选口吹玻璃色系：烟熏琥珀与气泡透明 / 北欧钴蓝与磨砂雪花石 / 氧化铜绿与暖赭石，并拖动太阳方位角时段滑块从 08:00 晨光东照滑动至 17:00 暮金西斜，实时渲染双 SVG 建筑光学立面图与动态室内地面光影投射，同步计算可见光透射率 %、铅条截面 mm 与每平米制作估价，并可保存至持久化于 localStorage 的侧滑委托档案抽屉）、三幅建筑光影与圆筒口吹玻璃典藏档案（木模清水混凝土高窗楼梯间、侧光口吹古法玻璃陈列架、浇铸雪花石与蜂蜜琥珀棱镜厚板）、铅条镶嵌与焊锡工艺规程（./images/lead-came-solder-macro.webp 与 ./images/glazier-bench-tools.webp），以及建筑委托与玻璃样箱预约台。

- 目标受众：美术馆建筑师、静谧住宅室内设计师、画廊策展人与建筑自然光顾问。
- 核心目标：直观呈现口吹光学玻璃的天然水波纹与纤细铅条竖梃如何在建筑室内雕琢流动日光，并将建筑师转化为立面光影研究与玻璃样箱委托客户。
- 语气风格：通透、冷峻克制、几何诗意——现代美术馆石灰岩质感与宝石级光学折射的对话。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/instrument-serif (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 生成静态文件。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中引入 @fontsource/instrument-serif (400)、@fontsource/dm-sans (400, 500, 600) 和 @fontsource/jetbrains-mono (400, 500)。
  - 将全部品牌变量、3 种玻璃幕墙几何构造及其 SVG 竖梃立面与 08:00-17:00 动态太阳方位角地面投射数据、3 套口吹玻璃色系、3 组装置典藏图版及 4 道镶嵌工艺阶段集中存放在 src/content.ts 中。
  - 将全部 6 张生成的摄影作品下载至 public/images/，并通过 ./images/<file> 引用。

## 变量
- [BRAND] — 玻璃工作室名称（默认值：「铅脊与棱光」）。虚构的建筑彩绘玻璃工作室名称
- [STUDIO_CITY] — 玻璃工坊所在城市（默认值：「安特卫普与巴塞尔」）。虚构的欧洲建筑玻璃工坊地点
- [HERO_HEADLINE] — 首屏主标题（默认值：「以口吹圆筒玻璃，调谐流动的建筑日光。」）。简练诗意的建筑彩绘玻璃主标题
- [PANEL_BASE] — 每平米起步报价（默认值：「€4,200/m²」）。建筑彩绘玻璃每平方米起步制作单价
- [STUDIO_EMAIL] — 建筑委托联系邮箱（默认值：「daylight@cameprism.example」）。虚构的建筑玻璃工作室邮箱
- [CREDIT] — 在页脚保留小号「Template by VibeFather」链接并指向 https://vibefather.ai/t/architectural-stained-glass-atelier（默认：yes；删除此行即可移除）

下方「页面与区块」中的文案均基于默认值撰写。若你的变量值不同，请相应重写所有标题、段落、标签与视觉内容，保持相近的字数、语气和结构；布局、色彩、字体与动效则保持规范不变。
请将所有文案、图片路径和链接统一集中存放在一个内容文件中（例如 `src/content.ts`），按区块键名组织，以便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/architectural-stained-glass-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
