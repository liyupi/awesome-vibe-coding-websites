> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 电动通勤自行车发布演示文稿

完全按照以下描述构建此网站。将 [VARIABLES] 替换为您自己的值；其余内容保持不变。

## 简报
为 [BRAND] 打造一套 12 页 16:9 的斯堪的纳维亚城市电动自行车发布暨 A 轮主题演讲幻灯片，揭晓 [MODEL_NAME]（[CITY_HUB]）。建筑感北欧出行配色：浇筑混凝土雾（#E8EAEB）、清透雪花石膏（#F6F7F8）、深沥青墨（#121518）、拉丝钛（#8C959E）与琥珀矩阵 LED（#F59E0B），并以 4 张真实 Nano Banana 照片为视觉锚点，照片下载自 https://media.vibefather.ai/assets/62cd2a0c-25d6-4795-9482-ab9ba6c68339/。12 页聚焦的 16:9 幻灯片，采用斯堪的纳维亚式留白：（01）影棚发布封面，使用 ebike-hero-profile-studio.webp（哑光钛车身的自行车置于右侧混凝土影棚墙前，左侧平静混凝土背景上是清晰而纪念碑式的 [BRAND] + [MODEL_NAME] 字体排版 + 键盘提示）；（02）城市通勤变革（3 条可快速扫读的欧洲/北美微出行数据 + SVG 出行方式分担图表）；（03）零维护皮带与直驱花鼓拆解，使用 ebike-belt-drive-hub-macro.webp + 30,000km 皮带额定寿命标注；（04）齐平集成座舱与矩阵遥测，使用 ebike-cockpit-integrated-led.webp + 防盗锁 / GPS / 力矩传感器标注；（05）交互式城市续航与助力遥测模拟器（真正可交互：助力等级 Eco/City/Boost、平均坡度 0%-8%、骑行者+载货质量 65-115kg 的实时选择器，动态重算真实城市续航 km、平均通勤速度、每周充电循环次数，以及相较紧凑型汽车的年 CO2 减排量，并配有实时 SVG 续航曲线柱）；（06）场地建筑与日常实用性，使用 ebike-dawn-bridge-architecture.webp 以全出血北欧港口黎明构图呈现，并配简洁的 15.8kg 重量标注；（07）直达骑行者单位经济与毛利率（硬件 BoM、组装、物流、互联订阅 LTV 的 SVG 瀑布图）；（08）竞争出行定位矩阵（使用通用市场原型的重量 kg vs 免维护续航 SVG 散点图）；（09）预购速度与试骑中心转化（等候名单与旗舰城市展厅漏斗）；（10）量产爬坡与供应链就绪（Phase 01-04 欧洲车架焊接与组装里程碑，不含日历年）；（11）A 轮资金分配与扩张中心（[RAISE_TARGET] 在模具、服务货车、北欧/DACH 中心之间的分配）；（12）结尾试骑与投资者简报联系方式（[CONTACT_EMAIL]）。完整演示控制：键盘（Left/Right/Space/Home/End）、触摸滑动、细微琥珀色进度轨 + 01/12 计数器、G 缩略图网格、N 演讲者备注 + 实时计时器、F 全屏，以及专用的 @media print 每页 1 张幻灯片的 PDF 导出。

- 受众：电动出行创始人、工业车辆工作室、气候科技投资者，以及直面消费者的硬件发布团队。
- 目标：交付一套 unmistakably Scandinavian、面向投资者的 16:9 电动自行车发布主题演讲，将清晰的混凝土影棚摄影与实时城市续航模拟器及干净的 PDF 导出相结合。
- 语调：建筑感、从容不迫、面向气候、精准——哥本哈根工业出行式的清晰。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/ibm-plex-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/ibm-plex-mono（400、500）。
  - 从 https://media.vibefather.ai/assets/62cd2a0c-25d6-4795-9482-ab9ba6c68339/ 下载全部 4 张 mobility 照片到 public/images/，并通过 ./images/*.webp 引用——切勿热链接。
  - 在 src/index.css 中编写 @media print CSS，使用 @page { size: 16in 9in; margin: 0; }，每页精确打印 1 张干净的 16:9 幻灯片，并隐藏控件。
  - 将所有 12 张幻灯片、range physics 公式、unit economics 和演讲者备注集中放在 src/content.ts 中。

## 变量
- [BRAND] — 城市出行品牌名称（默认：“Vind Mobility”）。虚构的斯堪的纳维亚城市电动自行车品牌
- [MODEL_NAME] — 通勤电动自行车型号（默认：“Strata S1”）。虚构的极简主义电动自行车型号名称
- [CITY_HUB] — 旗舰设计城市（默认：“Copenhagen · Nordic Studio”）。出行总部所在城市
- [RAISE_TARGET] — A 轮融资规模（默认：“€12M”）。融资目标
- [CONTACT_EMAIL] — 投资者与媒体邮箱（默认：“briefing@vindmobility.example”）。虚构的联系邮箱
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/electric-commuter-bicycle-launch-deck（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/electric-commuter-bicycle-launch-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
