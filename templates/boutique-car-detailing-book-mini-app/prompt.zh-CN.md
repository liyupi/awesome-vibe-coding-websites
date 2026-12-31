> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 精品汽车精洗与镀晶预约小程序

请严格按照下方说明构建本网站。将 [VARIABLES] 替换为你自己的内容值，其余设计、交互与工程规范全部保持不变。

## 简介
为位于 [CITY] 的高端汽车精洗、漆面矫正与陶瓷镀晶工坊 [BRAND] 打造一款暗黑奢华、极简建筑美学的移动优先预约与施工追踪 Web 应用。车主可在应用内按车身轮廓（轿跑、轿车、SUV、性能跑车）交互式选配防护方案（主打旗舰镀晶 [SIGNATURE_COAT]），实时测算工位耗时与报价、预约相对进店时段、追踪 [BAY_LABEL] 恒温洁净工位的实时施工与红外固化进度，并持有带程序化 SVG 二维码的电子车辆养护护照与 24 小时自助交车凭证，全部状态持久化至 `localStorage`。

- 目标受众：通过手机预约高端漆面矫正、陶瓷镀晶与隐形车衣服务的车主，以及在平板或桌面端核对报价与工位排期的工坊管家。
- 核心目标：将高客单价的漆面保护与纳米镀晶工程转化为通透、克制、极具精密触感的数字工坊体验，打通从方案选配、实时工位遥测到无接触二维码交车的全链路。
- 整体调性：建筑感与精密工程驱动的暗黑极简奢华——冷静的光学质感、瑞士腕表般的克制细节与专业技术自信，彻底摒弃嘈杂的洗车促销风。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 初始化与工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`，确保静态资源在任意子路径下都能稳定加载。
  - 在 `src/main.tsx` 中本地引入 `@fontsource/space-grotesk`（字重 500、600、700）、`@fontsource/inter`（字重 400、500、600）与 `@fontsource/jetbrains-mono`（字重 400、500、600）。
  - 在 `tailwind.config.ts` 与 `src/index.css` 中注册自定义暗黑奢华设计令牌（obsidian、slate、carbon、titanium、alabaster、pewter、bronze、quartz、emerald）与精准悬停/按压过渡，完整遵循 `@media (prefers-reduced-motion: reduce)`。
  - 将全部品牌文案、车型轮廓级别、模块化服务项目、套餐组合、相对工位预约时段、初始在场工位遥测数据、漆膜微米数面板读数、技师施工日志与车辆养护护照数据统一收敛在单一清晰的 `src/content.ts` 文件中，并由模板变量驱动。
  - 在 `src/components/VehicleSilhouette.tsx` 中构建原创程序化 SVG 矢量库，纯代码绘制 Coupe、Sedan、SUV 与 Performance 四种原创几何车身轮廓（支持侧面展厅视图与俯视防护分区图双模式切换）、可点击高亮分区以及光学镜面反射对比滑块；在 `src/components/QrMatrix.tsx` 中纯代码渲染锐利的确定性 SVG 二维码矩阵。
  - 在 `src/lib/audio.ts` 中实现轻量 Web Audio API 声学反馈模块：仅在首次用户手势后惰性初始化，合成克制的机械微动滴答声与柔和预约确认音，并在顶栏提供无障碍纯图标静音开关。
  - 以品牌 slug 派生的键名，在 `localStorage` 中持久化当前车型、已选服务模块、镀晶等级、车辆档案、预约时段、工位施工进度、技师留言记录及静音状态，并提供「重置演示工坊」入口。

## 变量
- [BRAND] — 精洗工坊品牌名称（默认：「黑曜光泽实验室」）。用于几何徽标、顶部栏与养护护照的虚构精品汽车精洗与镀晶工坊名。
- [CITY] — 工坊所在城市（默认：「上海」）。展示于导航栏、进店接待与电子交车凭证中。
- [BAY_LABEL] — 活跃洁净工位编号（默认：「02号 · 恒温洁净工位」）。展示于实时进度追踪页与遥测状态条。
- [SIGNATURE_COAT] — 镇店旗舰镀晶项目名称（默认：「9H 石英陶瓷矩阵镀晶」）。旗舰镀晶模块及电子护照认证徽章所展示的名称。
- [CURRENCY_SYMBOL] — 货币符号（默认：「¥」）。所有套餐报价、车型系数报价、拖车服务费与总计金额前缀。
- [CREDIT] — 在页脚保留一枚精巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/boutique-car-detailing-book-mini-app（默认：开启；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值撰写。若你的变量值不同，请按相同长度、调性与结构改写全部标题、段落、标签与图示说明；布局、配色、字体与动效规范保持不变。
请将所有文案、资源路径与链接集中维护在单一内容文件（例如 `src/content.ts`）中并按区块索引，确保后续替换内容时无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/boutique-car-detailing-book-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
