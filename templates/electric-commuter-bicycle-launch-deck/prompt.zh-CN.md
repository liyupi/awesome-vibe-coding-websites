> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 电动通勤自行车发布演示文稿

请严格按照以下说明构建本网站。将文中的 [VARIABLES] 替换为你自己的值，其余内容保持不变。

## 简介
为 [BRAND] 打造一套 12 页 16:9 北欧风格城市电动通勤自行车发布与 A 轮融资路演演示文稿，重磅推出 [MODEL_NAME]（[CITY_HUB]）。采用建筑感北欧出行色板：现浇清水混凝土雾灰（#E8EAEB）、冷冽雪花白（#F6F7F8）、深邃沥青墨黑（#121518）、拉丝钛金灰（#8C959E）与琥珀点阵 LED（#F59E0B），并以从 https://media.vibefather.ai/assets/62cd2a0c-25d6-4795-9482-ab9ba6c68339/ 下载的 4 幅真实 Nano Banana 摄影作品作为视觉基石。全套 12 页富含北欧负空间留白的精炼 16:9 幻灯片包含：（01）影棚发布封面，采用 ebike-hero-profile-studio.webp（右侧清水混凝土墙前呈现哑光钛色整车侧影，左侧沉静灰面配大气纪念碑式 [BRAND] + [MODEL_NAME] 排版与键盘翻页提示）；（02）城市通勤方式跃迁（3 组易扫读欧美微出行统计数据 + SVG 出行方式占比图）；（03）零维护碳纤维皮带与直驱花鼓拆解，配 ebike-belt-drive-hub-macro.webp 与 30,000km 皮带寿命标定亮点；（04）齐平一体化把立座舱与点阵遥测屏，配 ebike-cockpit-integrated-led.webp 与防盗锁 / GPS / 力矩传感核心亮点；（05）交互式城市续航与助力遥测模拟器（**真实可交互**：实时切换节能/城市/澎湃助力档位、拖动平均坡度 0%-8% 与骑手+载重 65-115kg 滑块，动态计算真实城市续航里程 km、平均通勤车速、每周充电次数以及对比紧凑型燃油车的年度碳减排量，并驱动实时 SVG 续航曲线柱状图）；（06）场景建筑与日常实用美学，以全出血北欧晨曦海港大桥构图展示 ebike-dawn-bridge-architecture.webp 并突出 15.8kg 轻量化整备质量；（07）直面骑手（D2C）单位经济模型与毛利拆解（硬件 BoM、总装、物流与车联网订阅 LTV 的 SVG 瀑布图）；（08）出行品类竞争定位矩阵（以整车重量 kg 对比免维护续航的 SVG 散点图，使用通用市场原型品类）；（09）预订增速与试骑体验馆转化漏斗（候补名单与旗舰城市展厅试骑转化）；（10）量产爬坡与供应链就绪度（Phase 01-04 欧洲车架焊接与总装里程碑，零日历年份）；（11）A 轮资金分配与拓展枢纽（[RAISE_TARGET] 在模具开发、移动服务车队与北欧/德语区城市枢纽间的配置）；（12）收尾试骑预约与投资简报联络页（[CONTACT_EMAIL]）。完整演示控制体验：键盘翻页（Left/Right/Space/Home/End）、触屏滑动、纤细琥珀进度轨 + 01/12 计数、G 缩略图网格、N 演讲备注 + 实时计时器、F 全屏模式，以及专属 @media print 每页一屏 PDF 打印导出。

- 目标受众：电动出行品牌创始人、工业交通工具设计工作室、气候科技投资人以及消费级硬件直售发布团队。
- 目标：交付一套地道北欧风、达到投资人路演水准的 16:9 电助力自行车发布 Keynote，将利落的混凝土影棚摄影同实时城市续航模拟器及清爽 PDF 导出完美融合。
- 调性：建筑感、轻盈从容、气候前瞻、精密克制——哥本哈根式工业出行美学。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600）与 @fontsource/ibm-plex-mono（400、500）。
  - 将全部 4 幅出行摄影图从 https://media.vibefather.ai/assets/62cd2a0c-25d6-4795-9482-ab9ba6c68339/ 下载至 public/images/，并统一使用 ./images/*.webp 相对路径引用——严禁外部热链。
  - 在 src/index.css 中编写 `@media print` 样式，配置 `@page { size: 16in 9in; margin: 0; }`，打印时隐藏控件，精准输出每页一张干净的 16:9 幻灯片。
  - 将全部 12 页幻灯片文案、续航物理计算公式、单位经济模型与演讲者备注集中存放于 src/content.ts。

## 变量
- [BRAND] — 城市出行品牌名（默认：「风循出行」）。虚构北欧城市电助力自行车品牌
- [MODEL_NAME] — 通勤电助力车型名（默认：「Strata S1」）。虚构极简电助力单车型号名
- [CITY_HUB] — 旗舰设计总部城市（默认：「哥本哈根 · 北欧设计中心」）。出行品牌总部城市
- [RAISE_TARGET] — A 轮融资金额规模（默认：「€12M」）。融资目标金额
- [CONTACT_EMAIL] — 投资人与媒体联系邮箱（默认：「briefing@fengxun.example」）。虚构商务联系邮箱
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」链接至 https://vibefather.ai/t/electric-commuter-bicycle-launch-deck（默认：保留；删除本行即可移除）

「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请相应改写每一处标题、段落、标签与画面内容——保持相同的篇幅、语气与结构。布局、色彩、字体与动效则保持与说明一致。
将所有文案、图片路径与链接集中存放在同一个内容文件（例如 `src/content.ts`）中并按区块索引，方便后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/electric-commuter-bicycle-launch-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
