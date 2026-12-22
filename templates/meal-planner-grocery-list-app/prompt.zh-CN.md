> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 膳食计划与购物清单应用

请严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
一款阳光清新、移动优先的响应式每周膳食计划与超市货架分区购物清单 PWA（[BRAND]），专为 [HOUSEHOLD_NAME]（[DEFAULT_SERVINGS]）打造。移动端（<768px）采用 4 标签底部导航栏（计划、食谱、采购、储藏室）；桌面端展开为左侧导航栏 + 七日膳食日历与实时分区购物清单分屏视图。不使用任何伪造手机边框。

- 目标受众：居家料理爱好者、家庭主厨，以及习惯提前规划每周菜单与高效采买的备餐人群。
- 核心目标：一键打通每周膳食规划、按份量自动缩放的食谱详情以及按超市货架分区归类的采购清单。
- 视觉调性：温暖有机、令人垂涎、清爽从容的家庭厨房静谧质感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/fraunces (OFL)、@fontsource/plus-jakarta-sans (OFL)、@fontsource/jetbrains-mono (OFL)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地引入 @fontsource/fraunces（字重 600、700）、@fontsource/plus-jakarta-sans（字重 400、500、600、700）与 @fontsource/jetbrains-mono（字重 400、500、600）。
  - 将全部 6 张风格统一的家庭料理 WebP 摄影图下载至 public/images/，并通过 ./images/... 路径引用。
  - 在 src/data/mealSeed.ts 中预置 7 天早/午/晚餐计划、6 道带份量缩放与烹饪模式步骤的食谱、按超市货架分区（蔬果生鲜、乳品蛋类、干货调料、烘焙主食）的购物清单，以及储藏室库存状态切换；全部状态持久化保存至 localStorage。

## 变量
- [BRAND] — 膳食应用名称（默认值：「罗勒食记」）。虚构的膳食计划 PWA 品牌名
- [HOUSEHOLD_NAME] — 家庭厨房问候语（默认值：「林夏与阿成的厨房」）。展示于顶栏与侧边栏
- [DEFAULT_SERVINGS] — 默认份量（默认值：「2 人份」）。初始食谱份量倍率标签
- [WEEK_LABEL] — 计划表主标题（默认值：「每周餐桌计划」）。主日历视图标题
- [MARKET_NOTE] — 购物提示语（默认值：「按超市货架分区清晰归类」）。购物清单副标题
- [CREDIT] — 在页脚保留一个轻量的「Template by VibeFather」链接并指向 https://vibefather.ai/t/meal-planner-grocery-list-app（默认值：yes；删除此行即可移除）

下方「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请按相同篇幅、语气与结构重写每一处标题、段落、标签与视觉内容；布局、配色、字体与动效规范保持不变。
请将所有文案、图片路径与链接集中保存在单一内容文件中（例如 `src/content.ts`）并按区块键名组织，方便后续无需改动组件代码即可替换内容。

## 设计规范
### 配色
- 清新亚麻白 `#FBF9F4` — 温润厨房亚麻布背景底色
- 卡片纯白 `#FFFFFF` — 餐次卡片、食谱抽屉与分区清单表面
- 森林墨绿 `#1B2A22` — 主标题、食谱名称与高可读性正文
- 香草深绿 `#2D6A4F` — 主行动按钮、激活标签、勾选标记与蔬果分区徽章
- 番茄暖红 `#DC4A2D` — 快捷换菜强调、晚餐标识与储藏室余量提醒
- 暖燕麦米 `#EFEAE0` — 柔和边框、标签胶囊与星期选择器底色

### 字体排版
- 编辑感食谱标题与区块标题：Fraunces (OFL)，字重 600/700
- 餐次卡片、步骤说明与购物清单条目：Plus Jakarta Sans (OFL)，字重 400/500/600/700
- 缩放后食材克数、备菜分钟数与数量统计：JetBrains Mono (OFL)，字重 400/500/600

### 布局与动效
- 间距：移动端（<768px）为固定 64px 底部标签栏留出舒适安全间距。桌面端（>=1024px）呈现全高 236px 左侧导航栏、7 日膳食日历网格，以及右侧实时货架分区购物清单栏。
- 圆角：菜品卡片与食谱抽屉采用 16px 圆角，餐次槽位与货架分组采用 12px 圆角，星期胶囊与份量步进器采用 999px 全圆角。
- 动效：平滑上滑展开的「替换餐品」与「食谱烹饪模式」抽屉，搭配食材用量实时缩放过渡。
- 动效：勾选购物清单条目时呈现清脆的删除线划掉动效。
- 动效：遵循 prefers-reduced-motion 偏好设置，所有内容加载即刻可见。
- 视觉与图像：六张风格统一的阳光家庭料理摄影图，盛装于哑光斑点亚麻陶碗与温润橡木台面之上，画面零文字、零标志。

## 页面与区块
### [BRAND] — 每周膳食计划与购物清单 (`index.html`)
1. **自适应移动底部标签栏与桌面侧边栏** — 移动端（<768px）：紧凑的 [BRAND] 顶栏配一键「同步购物清单」胶囊按钮，底部固定 4 标签导航栏（计划、食谱、采购、储藏室）。桌面端（>=768px）：全高左侧边栏展示 [BRAND] 徽标、[HOUSEHOLD_NAME]、4 个主导航入口、本周已排餐次计数器，以及「将本周菜单导入采购清单」行动按钮。
   布局：全视口阳光厨房 PWA 界面；绝不套用伪造手机边框。
2. **计划视图 — 7 日膳食日历与实时分区购物分屏** — 星期切换器（周一至周日）与 7 日早餐 / 午餐 / 晚餐卡片，展示精致料理实拍图、备菜时长以及快捷「换菜」与「去烹饪」按钮。点击「换菜」弹出替换餐品抽屉，可从 6 道预置食谱中任选指派。点击「将本周菜单导入采购清单」自动汇总全部已排食材，并按蔬果生鲜、乳品蛋类、干货调料与烘焙主食整齐归类到桌面端右侧栏（及移动端采购标签页）。
   布局：桌面端双栏分屏（左栏 7 日计划 + 右栏实时分区购物清单）；移动端按天呈现餐次卡片流。
3. **食谱视图与带份量缩放器的烹饪模式抽屉** — 展示全部 6 道家庭料理食谱的摄影画廊（枫糖浆果烤燕麦、香草脆皮三文鱼碗、樱桃番茄罗勒通心粉、椰香鹰嘴豆咖喱、水波蛋牛油果吐司、烤番茄红扁豆浓汤）。点开任意食谱即可唤起内容丰富的食谱详情抽屉，内置 1x–6x 动态份量步进器实时按比例换算每项食材用量，并附带可逐条勾选的烹饪模式步骤清单。
   布局：2 列或 3 列食谱图卡网格 + 上滑抽屉/弹窗式食谱详情页。
4. **采购清单与储藏室视图** — 采购标签页展示按超市货架分组的清单（蔬果生鲜、乳品蛋类、干货调料、烘焙主食），支持删除线勾选、待买数量统计、「清除已购」操作以及带货架分类选择器的自定义添项栏。储藏室标签页管理家庭常备食材（橄榄油、海盐、意大利米、燕麦、芝麻酱、大蒜），支持「库存充足 / 余量偏低」一键切换。
   布局：桌面端 2 列货架分组网格；移动端纵向堆叠分组卡片。

## 素材
- image：下载 https://media.vibefather.ai/assets/a225b482-061c-4bbe-ba0d-4d7080e9a018/meal-oats.webp 至 public/images/meal-oats.webp。Alt：「斑点粗陶碗中盛装的暖热枫糖浆果烤燕麦，点缀烤杏仁与新鲜无花果」。用于枫糖浆果烤燕麦。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- image：下载 https://media.vibefather.ai/assets/a225b482-061c-4bbe-ba0d-4d7080e9a018/meal-salmon.webp 至 public/images/meal-salmon.webp。Alt：「粗陶盘中香草脆皮煎三文鱼配烤芦笋、焦糖柠檬与藜麦」。用于香草脆皮三文鱼碗。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- image：下载 https://media.vibefather.ai/assets/a225b482-061c-4bbe-ba0d-4d7080e9a018/meal-pasta.webp 至 public/images/meal-pasta.webp。Alt：「斑点陶碗中淋上橄榄油的乡村风樱桃番茄新鲜罗勒管状意面」。用于樱桃番茄罗勒通心粉。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- image：下载 https://media.vibefather.ai/assets/a225b482-061c-4bbe-ba0d-4d7080e9a018/meal-curry.webp 至 public/images/meal-curry.webp。Alt：「金黄椰香鹰嘴豆菠菜咖喱，点缀新鲜香菜并配热烤薄饼」。用于椰香鹰嘴豆咖喱。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- image：下载 https://media.vibefather.ai/assets/a225b482-061c-4bbe-ba0d-4d7080e9a018/meal-toast.webp 至 public/images/meal-toast.webp。Alt：「粗陶盘中酸种面包牛油果吐司配水波蛋、樱桃萝卜片与嫩芽苗」。用于水波蛋牛油果吐司。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- image：下载 https://media.vibefather.ai/assets/a225b482-061c-4bbe-ba0d-4d7080e9a018/meal-soup.webp 至 public/images/meal-soup.webp。Alt：「丝滑烤传家宝番茄红扁豆浓汤，淋香草油并配酥脆面包丁」。用于烤番茄红扁豆浓汤。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- icon：安装 lucide-react (ISC) 提供日历、餐具、购物篮、厨师帽、勾选与换菜图标。
- font：通过 @fontsource 包本地自托管 Fraunces、Plus Jakarta Sans 与 JetBrains Mono (OFL)。

## 禁忌事项
- 严禁在桌面端屏幕中使用伪造手机边框或固定窄幅移动端容器。
- 严禁盗链远程图片地址；必须将全部 6 张菜品 WebP 图像下载至 public/images/ 并通过 ./images/... 引用。
- 严禁出现真实连锁超市名称、预包装商品品牌或具体日历日期。
- 严禁使用外部 CDN 脚本、Google Fonts 或输出 source map；始终设置 base: './'。
- 严禁在 390x844 移动端或 1440x900 桌面端出现横向溢出。
- 除可选的 [CREDIT] 外，严禁提及 VibeFather 或任何竞品。

---
— Prompt by VibeFather · https://vibefather.ai/t/meal-planner-grocery-list-app · CC BY-NC 4.0（非商业用途；商业使用需获取 VibeFather Pro 授权）· 撤下申请：https://vibefather.ai/takedown
