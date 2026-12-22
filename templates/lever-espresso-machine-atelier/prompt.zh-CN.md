> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 拉杆意式浓缩咖啡机工坊

严格按照以下说明构建本网站。将 `[VARIABLES]` 替换为你自己的内容；其余设计、布局与规范保持不变。

## 简介
为位于 [ATELIER_CITY] 的虚构机械拉杆意式浓缩咖啡机制造工坊 [BRAND] 打造的米兰工业奢华旗舰网站。首屏落于一块极具戏剧张力的哑光玄武岩台面，一台镜面拉丝不锈钢弹簧拉杆意式浓缩咖啡机静立其上，配以油润胡桃木手柄与双联黄铜压力表（./images/hero-lever-espresso-basalt.webp），左侧深邃黑曜石负空间托起 Fraunces 展示字体、锅炉热工遥测数据，以及直通「交互式萃取压力曲线实验室」与「配额档案抽屉」的核心入口。整站顺畅流转于：标志性的「交互式拉杆萃取曲线模拟器与工坊饰面配置器」（选择拉杆结构——双弹簧 9-Bar 经典型 / 全手动可变压力型 / 双头工作室型，选择烘焙度曲线——北欧浅烘 / 米兰中烘 / 传统精萃，选择机身金属饰面——拉丝 316L 不锈钢 / 哑光黑曜石 / 原色紫铜，选择木质手柄饰面——意大利胡桃木 / 烟熏橡木 / 乌木；实时观看动态 SVG 压力-时间萃取曲线重绘预浸泡爬升、9.2-bar 峰值平台与弹簧自然衰减斜率，同步更新热锅炉质量 kg、整机干重、排产周期周数与定制报价，并一键保存至持久化于 localStorage 的滑入式配额档案抽屉）、三组「精密工程与萃取画廊」（无底手柄虎斑金黄油脂、双联指针黄铜压力表、CNC 海军黄铜热虹吸内部构件）、胡桃木手柄工具组与米兰品鉴沙龙跨页（./images/walnut-portafilter-kit.webp 与 ./images/milanese-tasting-bar.webp）配四阶段「工坊台架校准规程」，以及「私密品鉴预约与配额咨询区」。

- 目标受众：高端意式咖啡机硬件品牌、定制工业设计制造商、精品咖啡工程厂商与建筑级酒店餐饮空间选型师。
- 核心目标：传递米兰精密机加工的严谨权威、弹簧拉杆萃取的触觉仪式感与历久弥新的材质永恒感，将藏家与精品咖啡馆转化为定制配额订单。
- 语气风格：建筑感、精密机加工、感官丰沛、克制内敛——米兰工业工程专志与仪式感咖啡吧台的融合。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态文件输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中引入 @fontsource/fraunces (400, 500, 600)、@fontsource/dm-sans (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 将全部品牌变量、3 种拉杆结构及其精确 SVG 萃取压力曲线坐标（0–36s，0–10 bar）、3 种烘焙度预设、3 种机身金属饰面、3 种木质饰面、3 款编号机型以及 4 个台架校准阶段统一存放在 src/content.ts 中。
  - 将全部 6 张生成的摄影图下载至 public/images/，并通过 ./images/<file> 引用。

## 变量
- [BRAND] — 咖啡机工坊名称（默认：「拉杆精机坊」）。虚构的米兰拉杆意式咖啡机工程工坊名称
- [ATELIER_CITY] — 工程所在城市（默认：「米兰与都灵」）。虚构的意大利工坊城市
- [HERO_HEADLINE] — 首屏标题（默认：「九巴静谧压力，整块黄铜与精钢铣削而成。」）。7-11 字工业奢华风格标题
- [MACHINE_BASE] — 咖啡机起步价（默认：「€5,400」）。单头编号拉杆咖啡机起步价格
- [ATELIER_EMAIL] — 工坊咨询邮箱（默认：「officina@levaofficina.example」）。虚构的工程工坊联络邮箱
- [CREDIT] — 在页脚保留一处小号「Template by VibeFather」链接并指向 https://vibefather.ai/t/lever-espresso-machine-atelier（默认：保留；删除本行即可移除）

「页面与区块」中的文案均基于默认值编写。若你使用了不同的变量值，请同步重写所有标题、段落、标签与配图描述，并保持同等篇幅、语气与结构；布局、配色、字体与动效须严格遵循下文规范。
将全部文案、图片路径和链接统一存放在单个内容文件（例如 `src/content.ts`）并按区块键值组织，以便后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/lever-espresso-machine-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
